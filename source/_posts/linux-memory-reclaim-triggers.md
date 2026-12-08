---
title: "内存还有剩余，为什么分配线程已经开始回收？"
date: 2026-12-08T22:00:00+08:00
description: "从服务延迟上升、整机 MemAvailable 却仍有余量的现象出发，沿 Linux v6.6 区分 Zone 水位、kswapd、直接回收和 cgroup 内存限额，并给出可复用的只读排查方法。"
categories: ["OS"]
tags: ["Linux", "内存管理", "内存回收", "cgroup", "openEuler"]
cover: /img/covers/linux-memory-reclaim-triggers.svg
---

服务的请求突然变慢，监控里却显示整机 `MemAvailable` 还有好几个 GiB。是监控算错了吗？先别调 `swappiness`，也别急着下结论说是内存泄漏。**整机还有可用内存、这次申请找得到满足约束的物理页、该服务的 cgroup 还有记账余量，是三个不同的问题。**

例如，一台机器还报告 8 GiB 的 `MemAvailable`，某个服务所在组的 `memory.current` 却已到 400 MiB，而 `memory.high` 是 384 MiB。在地址空间和物理页都还可以申请的情况下，这个组仍可能做回收，申请内存的线程也可能被限速。8 GiB 与 384 MiB 不是同一层的数字，两者并不矛盾。这组数字是示意，不是实测。

{% note info no-icon %}
**阅读范围**

这是「内存回收与 Swap」系列第 01 篇，只讲回收的入口、执行者和压力范围。主线以 [上游 Linux `v6.6`](https://github.com/torvalds/linux/tree/v6.6)（`ffc253263a1375a65fa6c9f62a893e9767fbebfa`）为准，对照 openEuler `OLK-6.6`（`9c770f673dd43016572429acaf1ac6a89e42a310`）。6.6.y 部分只核对与本文相关的 `6.6.70` 修复。后续主线选取 `v6.11` 的接口变化，并与 `v7.3` 文档核对。没有运行内存压力基准。
{% endnote %}

## 1. 先问哪个范围缺内存

| 看的是哪件事 | 内核在意的条件 | 先到哪里看 |
| --- | --- | --- |
| 整机还能供新应用使用多少 RAM | 全局空闲页、保留页和部分可回收缓存 | `/proc/meminfo` 的 `MemAvailable` |
| 这次物理页申请能不能成功 | 候选 Node / Zone、水位、可用保留页、order 和 GFP 标志 | `/proc/zoneinfo`、`/proc/buddyinfo`，必要时跟踪分配 |
| 这个服务所在组还能不能增加内存记账 | 目标 memcg 及祖先的限额和保护 | `memory.current`、`memory.high`、`memory.max`、`memory.events` |

`MemAvailable` 是估算，不是分配器的一次试分配。上游 `v6.6` 的 `si_mem_available()` 在 `mm/show_mem.c` 里，从全局空闲页里扣除保留页，再计入一部分文件缓存和可回收内核内存。它不会替某个请求判断 NUMA 放置、物理连续性或 cgroup 限额。**缓存有机会被回收，不代表这次申请能无等待地拿到它。** 若还分不清这个值和 RSS，可以先看[内存统计的三个视角](/posts/linux-virtual-resident-physical-memory/)。

接下来分开看三条入口。图中连线表示满足条件时可走的路径，不是一个请求必须依次经过的步骤。

<figure class="kernel-diagram">
  <div class="kernel-diagram-frame">
    <iframe src="/diagrams/linux-memory-reclaim-triggers/reclaim-triggers.html?embed=1&amp;theme=light" title="Linux v6.6 的 kswapd、分配路径直接回收和 memcg 回收入口" loading="lazy"></iframe>
  </div>
  <figcaption>页分配和 memcg 记账可以分别触发回收。它们复用 vmscan 的机制，但扫描范围、调用上下文和代价不一定相同。 <a href="/diagrams/linux-memory-reclaim-triggers/reclaim-triggers.html" target="_blank" rel="noopener">打开完整交互图 ↗</a></figcaption>
</figure>

## 2. Zone 水位决定这次申请能不能拿页

一次页分配不会拿 `MemAvailable` 去和请求大小比较。它先按 GFP、NUMA 策略和 cpuset 等约束决定能用哪些 Zone，再逐个看这些候选区。对普通请求，即便 Zone 里有空闲页，也要扣掉当前请求不能动用的页，并考虑 `lowmem_reserve[]` 等保留量。高阶请求还得能找到满足 order 和类型约束的空闲块。对应的检查在 `mm/page_alloc.c` 的 `get_page_from_freelist()`、`zone_watermark_fast()` 和 `__zone_watermark_ok()`。

三个水位可以先这样记。它们是按 **Zone** 维护的页数，不是整机内存利用率的三个百分比。

| 水位 | 在普通分配和回收中的角色 |
| --- | --- |
| `low` | 普通页分配快速路径常用的检查线。候选区无法满足当前检查时，慢路径有机会请求后台平衡。 |
| `min` | 分配器进一步判断余量和保留空间时会用到的低水位。直接回收是否发生还要看分配重试、GFP 和调用上下文。 |
| `high` | `kswapd` 判定节点是否达到普通平衡目标时使用的水位之一。内存分层模式还可能使用 `promo`。 |

**不要背成「低于 low 必唤醒、低于 min 必直接回收、高于 high 立刻停止」**。真实路径还区分普通和紧急分配、可用 Zone、是否存在合适块、水位提升以及节点是否已平衡。比如在 `v6.6`，`pgdat_balanced()` 会在允许范围内检查受管理的 Zone，不要求节点的所有 Zone 都越过同一条线。[Linux 6.6 的物理内存与 Zone 文档](https://docs.kernel.org/6.6/mm/physical_memory.html)

这里也能分清两个问题。**回收**想让已占用的页重新可用，**规整**试图通过迁移形成更大的连续空闲块。以 4 KiB 基页为例，整机有 512 个散开的空页，不代表某个候选区能拿出一个 order 9 的连续块。某些高阶请求会先尝试规整，所以不要把所有分配慢路径都看成回收。

## 3. kswapd 和直接回收的差别，是谁付出等待时间

### 后台回收让节点提前补库存

当慢路径允许唤醒后台回收时，`wake_all_kswapds()` 会在候选范围内调用 `wakeup_kswapd()`。该函数还会检查 Zone 是否受管理、cpuset 是否允许、节点是否已平衡等条件，才决定是否真的唤醒。**`kswapd` 按 NUMA 节点运行，不是每个 Zone 起一个线程。** 它进入 `balance_pgdat()`，尝试恢复与此次请求的 order 和 Zone 范围相匹配的可用空间。

调用者唤醒后台线程，不等于随后必须等待它完成。慢路径会用调整后的条件重试分配，也可能回到其他可用 Zone。后台已有活动，也不排斥某个申请者自己进入直接回收。

### 直接回收让申请者在自己的路径上做工作

如果重试后仍拿不到页，而且 `__GFP_DIRECT_RECLAIM` 等条件允许，当前申请者可进入同步回收。上游 `v6.6` 中这个路径的骨架是：

```text
mm/page_alloc.c
  __alloc_pages_slowpath()
    └─ __alloc_pages_direct_reclaim()
        ├─ __perform_reclaim() → try_to_free_pages()  [mm/vmscan.c]
        └─ 有回收进展时，再尝试 get_page_from_freelist()
```

这就是延迟可能直接记到一次请求上的原因。比如应用第一次写入匿名映射，缺页处理需要申请新的物理页，申请线程可能先去做回收，之后才有机会完成缺页。这个过程不要求已有 Swap I/O。扫描、回收等待和其他代价就可能让请求变慢。反过来，`malloc()` 若仅复用分配器已经持有的空间，或者尚未访问新建立的地址范围，不能只凭看见一次 `malloc()` 就认定发生了内核回收。[从 mmap 到首次写缺页](/posts/linux-mmap-munmap-lifecycle/)

在这个路径上，回收得到一些页也不等于原申请一定成功。页可能不在合适的 Zone，也未必形成需要的连续块。接下来走重试、规整、返回失败还是考虑 OOM，要看 order、GFP 和是否还能取得进展，而不是固定跑完三道工序。

## 4. 整机有余量，memcg 仍可以独立触发回收

cgroup v2 约束的是一个组及其层级中的内存使用。一个服务可用的物理内存没有耗尽，但这次记账可能让组或祖先触及边界。遇到开头的 8 GiB 对 384 MiB 场景，首先查看该组和祖先的 `memory.high`、`memory.max`，不要把组内限额换算成整个机器的余量。

| cgroup v2 接口 | 作用 | 看到变化时不要误读成 |
| --- | --- | --- |
| `memory.high` | 高压线。超过后，组里的任务可被推入回收并受限速。超过它本身不触发 OOM。 | 像 `memory.max` 一样的硬上限 |
| `memory.max` | 硬上限。内核先尝试回收，无法满足记账且条件允许时，才可能进入组内 OOM。 | `max` 事件增加一次就杀了一个进程 |
| `memory.min` / `memory.low` | 分别提供较强和尽力而为的回收保护，有效额度还受祖先约束。 | 内核必须给该组预先分配同等大小的 RAM |
| `memory.reclaim` | 管理方显式请求对目标组做一次主动回收。 | 该组一定已经因为超限或整机压力而回收 |

`v6.6` 的 `try_charge_memcg()` 有两处值得对照。**max 路径**中，如果本次记账失败且允许阻塞，会对命中限额的 cgroup 调用 `try_to_free_mem_cgroup_pages()`，再看能否重试。**high 路径**中，典型任务上下文会累计 `memcg_nr_pages_over_high`，通过返回用户态前的处理机会进入 `mem_cgroup_handle_over_high()`。也有提前同步处理和非任务上下文交给 workqueue 等分支，因此不能说超过 high 的那条指令总会立刻同步回收。若回收追不上超额量的增长，分配者还可能承担限速等待。[Linux 6.6 cgroup v2 内存控制文档](https://docs.kernel.org/6.6/admin-guide/cgroup-v2.html#memory)

## 5. 哪些版本差异值得追

这里不展开所有改动，只选会影响读代码或排查现象的三例：

- **6.6.y 修复了直接回收等待的一个边界。** 上游修复 `6aaced5abd32` 首次进入 `v6.13-rc6`，回合到 `6.6.70` 的 `1ff2302e8aea`，openEuler 对应 `3b1967c2604a`。核心变化是当某个 Zone 没有计入可回收的文件页或匿名页时，`zone_reclaimable_pages()` 用该区的空闲页兜底，避免它在相关判断中被跳过，造成直接回收一直等待。它改的是边界与前进性，不是把空闲页当成需要回收的对象。[6.6.70 稳定版变更记录](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.6.70)
- **openEuler 扩展了 high 的处理方式。** 本文对照的 `OLK-6.6` 包含 `93862cd7ff25` 引入的 cgroup v2 异步回收。启用 `CONFIG_MEMCG_QOS` 且配置对应阈值后，`memory.high_async_ratio` 能让组在还没超过 `memory.high` 时提前调度回收工作。这和节点级 `kswapd` 不同，也不是上游 `v6.6` 的默认语义。可沿 openEuler `mm/memcontrol.c` 的 `is_high_async_reclaim()` → `high_work_func()` 复核，运行环境是否有此接口要以实际内核为准。
- **后续主线让显式回收更可控。** `v6.11` 的 `68cd9050d871` 给 `memory.reclaim` 增加了每次请求可指定的 `swappiness` 参数。它改变的是主动回收接口，不是 `memory.high` 的触发线。做跨版本实验时，用该版本的文档确认参数支持情况和回收范围，不要在原版 `v6.6` 的实验里默认这个参数存在。[Linux v7.3 的 cgroup v2 接口文档](https://github.com/torvalds/linux/blob/v7.3/Documentation/admin-guide/cgroup-v2.rst)

## 6. 怎么判断一次卡顿是不是回收

在同一台机器取两次快照，分别覆盖一次平稳窗口和卡顿窗口。累计计数要看**窗口内的增量**，不能把开机以来的总数当成这一次请求的成本。先读取整机数据，不修改任何设置：

```bash
date -Is
uname -r
getconf PAGESIZE
grep -E '^(MemFree|MemAvailable|SwapFree):' /proc/meminfo
grep -E '^(pg(scan|steal)_(direct|kswapd)|allocstall_[[:alnum:]_]+|pswp(in|out)) ' /proc/vmstat
if [ -r /proc/pressure/memory ]; then
    cat /proc/pressure/memory
fi
```

若问题集中在一个服务，确认目标进程的 cgroup v2 目录，并在那一层读数据。下面的参数要替换为已经确认的实际路径，必要时对祖先重复采集。cgroup 相关接口是否可读，取决于内存控制器、内核配置和权限。

```bash
# 在 Bash 中定义函数。调用时传入服务所在的实际 cgroup v2 目录。
snapshot_memcg() {
    local cg=${1:?请传入目标 cgroup 目录}
    local f
    date -Is
    for f in memory.current memory.high memory.max memory.events \
        memory.events.local memory.pressure memory.swap.current; do
        if [ -r "$cg/$f" ]; then
            printf '\n[%s]\n' "$f"
            cat "$cg/$f"
        fi
    done
}
```

怎么读这两组数据：

- **`pgscan_kswapd` 增长**说明后台线程扫描了页，不等于卡顿请求自己进入了回收。对照 `pgsteal_kswapd` 看回收进展。
- **`pgscan_direct` 增长**说明有同步扫描活动，但整机计数不能指出是哪个线程。若要归到一次请求，可在支持相应 tracepoint 的环境中对照 `mm_vmscan_direct_reclaim_begin/end` 与任务、时间窗口。单次扫描较多、释放较少是继续调查的线索，不是固定的告警比率。
- **组内 `high` 事件增加且内存 PSI 同期上升**，值得先核对该组和祖先限额。若看的是 `memory.events`，子组的事件也可能被计入。用 `memory.events.local` 区分事件来源，但不要把某个计数直接当作延迟或 OOM 次数。要跟踪组内回收调用，可以看 `mm_vmscan_memcg_reclaim_begin/end`。它与分配器的 direct reclaim 事件不是同一组，也不单独覆盖 high 限速造成的睡眠时间。
- **PSI 反映任务因资源压力停顿的时间，不是占用了多少 RAM。** Swap I/O 为零也不能排除文件页或其他回收。要判断请求受到多大影响，把压力窗口和服务自身的延迟并排看。[Linux 6.6 PSI 文档](https://docs.kernel.org/6.6/accounting/psi.html)

如果下一步需要验证因果，建议在隔离虚拟机里先固定负载和可用 RAM，只改变一个实验 cgroup 的 `memory.high`，比较事件增量和延迟。不要在同一轮里同时更换 Swap 后端、修改回收算法或改变并发。本文的源码结论不依赖这项实验，后续诊断篇再给出完整对照设计。

## 小结

开头那个服务，即使在整机还有 8 GiB 可用内存时，仍可能因为组内超出 high 而做回收。另一个外观相同的卡顿，也可能是这次页分配的候选 Zone 余量、连续性或执行上下文不满足。区分它们时，先问**谁触发了回收、谁在执行、回收的范围在哪**，再决定去看 `zoneinfo`、分配线程的活动还是 cgroup 的事件。

下一篇再进入页的选择。假设已经知道哪个节点或组在扫描，Linux 怎么判断一个 folio 值得保留，为什么刚淘汰就再次访问会影响下一轮选择？后面的 Swap、zram、MGLRU 和 DAMON 都会接回这个问题。系列安排见[内存管理知识地图](/os/memory/)。
