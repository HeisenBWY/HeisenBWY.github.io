---
title: "内存还有剩余，为什么分配线程已经开始回收？"
date: 2026-12-08T22:00:00+08:00
description: "从服务延迟上升、整机 MemAvailable 却仍有余量的现象出发，沿 Linux v6.6 区分 Zone 水位、kswapd、直接回收和 cgroup 内存限额，并给出可复用的只读排查方法。"
categories: ["OS"]
tags: ["Linux", "内存管理", "内存回收", "cgroup", "openEuler"]
cover: /img/covers/linux-memory-reclaim-triggers.svg
---

<link rel="stylesheet" href="/css/reclaim-article.css">

<section class="rc-feature rc-design" aria-label="场景示意：整机还有余量，服务的 cgroup 已经过了 high">
  <div class="rc-feature-copy">
    <span class="rc-kicker">Linux 内存回收 · 01</span>
    <p class="rc-feature-title">整机有余量，<br>服务怎么还是卡了？</p>
    <p>值班同学看见整机还有 8 GiB，差点把内存压力从嫌疑名单上划掉。再看服务所在的 cgroup，它记了 400 MiB，已经过了 384 MiB 的 <code>memory.high</code>。</p>
  </div>
  <div class="rc-meters">
    <div class="rc-meter rc-host-meter"><div><span>整机</span><code>MemAvailable</code></div><strong>8 <small>GiB</small></strong></div>
    <div class="rc-meter">
      <div class="rc-meter-row"><span>服务的 cgroup</span><strong>400 <small>MiB 已记账</small></strong></div>
      <div class="rc-gauge" aria-hidden="true"><span class="rc-gauge-fill"></span><span class="rc-gauge-high"></span><span class="rc-gauge-current"></span></div>
      <div class="rc-gauge-labels"><span>0</span><span>384 high</span><span>512 max</span></div>
    </div>
    <span class="rc-meter-note">示意读数，不是生产采样</span>
  </div>
</section>

这两个读数都可以是对的。即使这次申请找得到物理页，组里的任务仍可能因为超出 high 而回收或被限速。**先分清整机余量、这次请求能用的页，以及这个组能否继续记账，再谈是谁把请求拖慢了。**

## 1. 先问哪个范围缺内存

<div class="rc-scales rc-design" aria-label="三个观察尺度">
  <div class="rc-scale"><span class="rc-kicker">01 / 整机</span><p class="rc-card-title">还有多少 RAM 可用？</p><p>全局空闲页、保留页和部分可回收缓存。</p><p class="rc-card-route">先读 <code>/proc/meminfo</code> 的 <code>MemAvailable</code>。</p></div>
  <div class="rc-scale"><span class="rc-kicker">02 / 这次申请</span><p class="rc-card-title">能不能拿到合适的页？</p><p>候选 Node / Zone、水位、保留页、order 和 GFP。</p><p class="rc-card-route">先读 <code>/proc/zoneinfo</code> 和 <code>/proc/buddyinfo</code>。</p></div>
  <div class="rc-scale"><span class="rc-kicker">03 / 服务所在组</span><p class="rc-card-title">还能不能再记一笔账？</p><p>目标 memcg 及祖先的限额和保护。</p><p class="rc-card-route">先读 <code>memory.current</code>、<code>memory.high</code>、<code>memory.max</code> 和 <code>memory.events</code>。</p></div>
</div>

`MemAvailable` 是估算，不是分配器的一次试分配。上游 `v6.6` 的 `si_mem_available()` 在 `mm/show_mem.c` 里，从全局空闲页里扣除保留页，再计入一部分文件缓存和可回收内核内存。它不会替某个请求判断 NUMA 放置、物理连续性或 cgroup 限额。**缓存有机会被回收，不代表这次申请能无等待地拿到它。** 若还分不清这个值和 RSS，可以先看[内存统计的三个视角](/posts/linux-virtual-resident-physical-memory/)。

## 2. Zone 水位决定这次申请能不能拿页

一次页分配不会拿 `MemAvailable` 去和请求大小比较。它先按 GFP、NUMA 策略和 cpuset 等约束决定能用哪些 Zone，再逐个看这些候选区。对普通请求，即便 Zone 里有空闲页，也要扣掉当前请求不能动用的页，并考虑 `lowmem_reserve[]` 等保留量。高阶请求还得能找到满足 order 和类型约束的空闲块。对应的检查在 `mm/page_alloc.c` 的 `get_page_from_freelist()`、`zone_watermark_fast()` 和 `__zone_watermark_ok()`。

<figure class="rc-figure rc-design">
  <span class="rc-kicker">图 01 / 全机的空闲页，不一定属于本次请求</span>
  <div class="rc-zones" role="img" aria-label="本次允许的 Node 0 中，一个候选 Zone 的余量介于 min 与 low。Node 1 虽有更多空闲页，却不在本次候选范围。">
    <div class="rc-zone-row"><div><strong>Node 0</strong><small>本次允许</small></div><div class="rc-zone-bar"><span class="rc-zone-fill rc-zone-low"></span><span class="rc-zone-tick rc-zone-tick-min"><b>min</b></span><span class="rc-zone-tick rc-zone-tick-low"><b>low</b></span><span class="rc-zone-tick rc-zone-tick-high"><b>high</b></span></div></div>
    <div class="rc-zone-row"><div><strong>Node 1</strong><small>不在候选范围</small></div><div class="rc-zone-bar"><span class="rc-zone-fill rc-zone-plenty"></span></div></div>
  </div>
  <figcaption>这里假设请求只允许从 Node 0 取页。上条只示意其中一个候选 Zone 的水位，条长不代表实测页数或整机利用率。</figcaption>
</figure>

三个水位可以先这样记。它们是按 **Zone** 维护的页数，不是整机内存利用率的三个百分比。

| 水位 | 在普通分配和回收中的角色 |
| --- | --- |
| `low` | 普通页分配快速路径常用的检查线。候选区无法满足当前检查时，慢路径有机会请求后台平衡。 |
| `min` | 分配器进一步判断余量和保留空间时会用到的低水位。直接回收是否发生还要看分配重试、GFP 和调用上下文。 |
| `high` | `kswapd` 判定节点是否达到普通平衡目标时使用的水位之一。内存分层模式还可能使用 `promo`。 |

**不要背成「低于 low 必唤醒、低于 min 必直接回收、高于 high 立刻停止」**。真实路径还区分普通和紧急分配、可用 Zone、是否存在合适块、水位提升以及节点是否已平衡。比如在 `v6.6`，`pgdat_balanced()` 会在允许范围内检查受管理的 Zone，不要求节点的所有 Zone 都越过同一条线。[Linux 6.6 的物理内存与 Zone 文档](https://docs.kernel.org/6.6/mm/physical_memory.html)

这里也能分清两个问题。**回收**想让已占用的页重新可用，**规整**试图通过迁移形成更大的连续空闲块。以 4 KiB 基页为例，整机有 512 个散开的空页，不代表某个候选区能拿出一个 order 9 的连续块。某些高阶请求会先尝试规整，所以不要把所有分配慢路径都看成回收。

## 3. kswapd 和直接回收的差别，是谁付出等待时间

<figure class="rc-figure rc-design">
  <span class="rc-kicker">图 02 / 两种开销归属</span>
  <div class="rc-lanes">
    <div class="rc-lane"><div><strong>后台回收</strong><small>慢路径可能发出唤醒</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>节点的 kswapd 去扫描</strong><small>申请者可以另行重试</small></div><span aria-hidden="true">→</span><div><strong>尝试恢复节点余量</strong><small>不说明哪个请求被拖慢</small></div></div>
    <div class="rc-lane rc-lane-direct"><div><strong>直接回收</strong><small>没拿到页且允许阻塞</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>当前申请者扫描或等待</strong><small>开销可能落在请求路径上</small></div><span aria-hidden="true">→</span><div><strong>有进展也只能再试</strong><small>回收不保证满足原申请</small></div></div>
  </div>
  <figcaption>两行是为了对比执行者，不表示时间长短，也不是同一笔请求必须依次走过的流程。</figcaption>
</figure>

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

<div class="rc-group rc-design" aria-label="cgroup v2 的四类接口">
  <div><span class="rc-kicker">限速线</span><p class="rc-card-title"><code>memory.high</code></p><p>超过后，任务可能做回收或被限速。超过这条线本身不触发 OOM。</p></div>
  <div><span class="rc-kicker">记账上限</span><p class="rc-card-title"><code>memory.max</code></p><p>允许时先尝试回收，仍无法满足记账才可能组内 OOM。<code>max</code> 事件不是杀进程数。</p></div>
  <div><span class="rc-kicker">回收保护</span><p class="rc-card-title"><code>memory.min</code> / <code>memory.low</code></p><p>分别提供较强和尽力而为的保护，受祖先约束，不是预先分配 RAM。</p></div>
  <div><span class="rc-kicker">主动回收</span><p class="rc-card-title"><code>memory.reclaim</code></p><p>管理方显式请求一次组内回收。不能据此认定该组已超限。</p></div>
</div>

`v6.6` 的 `try_charge_memcg()` 有两处值得对照。**max 路径**中，如果本次记账失败且允许阻塞，会对命中限额的 cgroup 调用 `try_to_free_mem_cgroup_pages()`，再看能否重试。**high 路径**中，典型任务上下文会累计 `memcg_nr_pages_over_high`，通过返回用户态前的处理机会进入 `mem_cgroup_handle_over_high()`。也有提前同步处理和非任务上下文交给 workqueue 等分支，因此不能说超过 high 的那条指令总会立刻同步回收。若回收追不上超额量的增长，分配者还可能承担限速等待。[Linux 6.6 cgroup v2 内存控制文档](https://docs.kernel.org/6.6/admin-guide/cgroup-v2.html#memory)

<details class="rc-disclosure rc-design">
  <summary>展开三条入口的完整交互图</summary>
  <figure class="kernel-diagram">
    <div class="kernel-diagram-frame">
      <iframe src="/diagrams/linux-memory-reclaim-triggers/reclaim-triggers.html?embed=1&amp;theme=light" title="Linux v6.6 的 kswapd、分配路径直接回收和 memcg 回收入口" loading="lazy"></iframe>
    </div>
    <figcaption>页分配和 memcg 记账都可以触发回收。箭头表示满足条件时的路径，不是必经步骤。 <a href="/diagrams/linux-memory-reclaim-triggers/reclaim-triggers.html" target="_blank" rel="noopener">单独打开交互图 ↗</a></figcaption>
  </figure>
</details>

## 5. 哪些版本差异值得追

主线用上游 Linux `v6.6`。如果实际机器的行为和上面的路径有差异，先确认是否涉及这些变化。

<details class="rc-disclosure rc-design">
  <summary>展开源码基线、稳定修复和发行版差异</summary>
  <p>源码基线为 <a href="https://github.com/torvalds/linux/tree/v6.6">上游 Linux v6.6</a>（<code>ffc253263a1375a65fa6c9f62a893e9767fbebfa</code>），对照 openEuler <code>OLK-6.6</code>（<code>9c770f673dd43016572429acaf1ac6a89e42a310</code>）。没有运行内存压力基准，正文案例只作示意。</p>
  <ul>
    <li><strong>6.6.y 修复了直接回收等待的一个边界。</strong> 上游修复 <code>6aaced5abd32</code> 首次进入 <code>v6.13-rc6</code>，回合到 <code>6.6.70</code> 的 <code>1ff2302e8aea</code>，openEuler 对应 <code>3b1967c2604a</code>。当某个 Zone 没有计入可回收的文件页或匿名页时，<code>zone_reclaimable_pages()</code> 用该区的空闲页兜底，避免它在相关判断中被跳过，造成直接回收一直等待。这不是把空闲页当成需要回收的对象。<a href="https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.6.70">6.6.70 变更记录</a></li>
    <li><strong>openEuler 扩展了 high 的处理方式。</strong> 该 <code>OLK-6.6</code> 基线包含 <code>93862cd7ff25</code> 引入的 cgroup v2 异步回收。启用 <code>CONFIG_MEMCG_QOS</code> 且配置对应阈值后，<code>memory.high_async_ratio</code> 能在组还没超过 high 时提前调度回收。它不是节点级 <code>kswapd</code>，也不是上游 <code>v6.6</code> 的默认行为。可在 <code>mm/memcontrol.c</code> 对照 <code>is_high_async_reclaim()</code> 和 <code>high_work_func()</code>。</li>
    <li><strong>后续主线让显式回收更可控。</strong> <code>v6.11</code> 的 <code>68cd9050d871</code> 让每次写 <code>memory.reclaim</code> 时可以指定 <code>swappiness</code>。它改变的是主动回收接口，不是 <code>memory.high</code> 的触发线。不要假定原版 <code>v6.6</code> 支持这个参数。<a href="https://github.com/torvalds/linux/blob/v7.3/Documentation/admin-guide/cgroup-v2.rst">Linux v7.3 cgroup v2 接口文档</a></li>
  </ul>
</details>

## 6. 怎么判断一次卡顿是不是回收

同样是「分配变慢」，线索可以指向不同地方。先试着判读三组假设读数，再下到真实机器取样。

<fieldset class="rc-lab rc-design">
  <legend>读数练习 · 三种不同的现场</legend>
  <input class="rc-choice" type="radio" name="rc-scenario" id="rc-case-memcg" aria-controls="rc-panel-memcg" checked>
  <input class="rc-choice" type="radio" name="rc-scenario" id="rc-case-direct" aria-controls="rc-panel-direct">
  <input class="rc-choice" type="radio" name="rc-scenario" id="rc-case-background" aria-controls="rc-panel-background">
  <div class="rc-options"><label for="rc-case-memcg">服务组越线</label><label for="rc-case-direct">申请线程变慢</label><label for="rc-case-background">只看到后台扫描</label></div>
  <div class="rc-cases">
    <div id="rc-panel-memcg"><p class="rc-card-title">整机余量平稳，只有这组在报 high</p><div class="rc-readings"><div>组内 high 事件<strong>+37</strong></div><div>组内 oom_kill<strong>+0</strong></div><div>组内内存 PSI<strong>同期上升</strong></div></div><p>先核对这个组和祖先的 high，再把事件和延迟对齐。这支持「组内回收或限速」的判断，但不等于 37 个请求失败。</p></div>
    <div id="rc-panel-direct"><p class="rc-card-title">有同步扫描，慢请求线程也进了直接回收</p><div class="rc-readings"><div>整机 pgscan_direct<strong>+2048</strong></div><div>组内 high 事件<strong>+0</strong></div><div>请求线程跟踪<strong>与慢段重合</strong></div></div><p>先追这笔申请的候选范围、Zone 和 order。整机计数只能说明系统有活动，跟踪事件才把它和这个请求联系起来。</p></div>
    <div id="rc-panel-background"><p class="rc-card-title">后台在扫描，但没看到请求被同步回收拖住</p><div class="rc-readings"><div>整机 pgscan_kswapd<strong>+2048</strong></div><div>整机 pgscan_direct<strong>+0</strong></div><div>请求延迟<strong>无明显变化</strong></div></div><p>能确认的是后台扫描。先对照 <code>pgsteal_kswapd</code> 看回收有没有进展，别直接把它判成应用卡顿的原因。</p></div>
  </div>
  <p class="rc-lab-note">所有读数用于示意，不是实际采样、性能对比或告警阈值。</p>
</fieldset>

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

假设已经知道哪个节点或组在扫描，[下一篇从 LRU 到 refault](/posts/linux-memory-reclaim-lru-workingset/)，看 Linux 怎么判断一个 folio 值得保留，以及为什么刚淘汰就再次访问会影响下一轮选择。后面的 Swap、zram、MGLRU 和 DAMON 都会接回这个问题。系列安排见[内存管理知识地图](/os/memory/)。
