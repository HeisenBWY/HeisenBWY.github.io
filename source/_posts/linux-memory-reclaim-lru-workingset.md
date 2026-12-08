---
title: "Linux 怎么选出该回收的页？"
date: 2026-12-08T22:10:00+08:00
description: "以 Linux v6.6 的传统 LRU 为基线，用顺序读和重复读的对比解释 anon/file 扫描分配、引用探测、shadow entry 与 workingset 反馈。"
categories: ["OS"]
tags: ["Linux", "内存管理", "内存回收", "LRU", "workingset"]
cover: /img/covers/linux-memory-reclaim-lru-workingset.svg
---

<link rel="stylesheet" href="/css/reclaim-article.css">

<section class="rc-feature rc-design" aria-label="同样是文件缓存，顺序扫一遍与反复读取的区别">
  <div class="rc-feature-copy">
    <span class="rc-kicker">Linux 内存回收 · 02</span>
    <p class="rc-feature-title">都读过一次，<br>为什么有的页该留下？</p>
    <p>一边在顺序扫大文件，另一边反复读一小批索引。它们都进了文件缓存。关键区别是：前者被淘汰往往没损失，后者刚出内存就可能被重新读入。</p>
  </div>
  <div class="rc-meters">
    <div class="rc-meter"><div class="rc-meter-row"><span>一次性顺序读</span><strong>一次</strong></div><span>大多数偏移读过就不再用</span></div>
    <div class="rc-meter"><div class="rc-meter-row"><span>重复读取索引</span><strong>反复</strong></div><span>同一批偏移反复进出缓存</span></div>
    <span class="rc-meter-note">两个访问模式，均为示意</span>
  </div>
</section>

[上一篇](/posts/linux-memory-reclaim-triggers/)回答了谁发起回收、谁付出等待。现在假设回收已经开始。内核既要决定**先查哪类页**，还要判断**某个 folio 值不值得留下**。仅靠当前在内存里的访问痕迹做不到万无一失，所以它还会记录一部分淘汰历史，用 refault 纠正判断。

本文跟上游 Linux `v6.6` 的 **active/inactive LRU**，也就是 MGLRU 没有启用时的主路径。两套算法都可能出现在同一内核版本里，不能只看 `uname -r` 就断定机器走的是哪一套。

## 1. 回收不是在一张全局 LRU 上找最旧的一页

先把范围缩到一个 `lruvec`。有 memcg 时，可以把它理解为一个 **内存 cgroup × NUMA 节点**的回收视角。经典路径区分 `active_anon`、`inactive_anon`、`active_file` 和 `inactive_file` 四条主要链表。active 偏向保护，inactive 提供通常的淘汰候选。不可回收状态另行管理，不是第五条冷页队列。

<div class="rc-scales rc-design" aria-label="传统 LRU 做决定的三个层次">
  <div class="rc-scale"><span class="rc-kicker">01 / 扫描分配</span><p class="rc-card-title">先扫哪类？</p><p>在 anon 和 file 之间分配扫描量，同时考虑可用区域、回收目标与 memcg 保护。</p><p class="rc-card-route"><code>get_scan_count()</code></p></div>
  <div class="rc-scale"><span class="rc-kicker">02 / 页级判断</span><p class="rc-card-title">这一页先留吗？</p><p>扫描 inactive 时读访问证据，决定留在原队列、重新激活，还是继续回收。</p><p class="rc-card-route"><code>folio_check_references()</code></p></div>
  <div class="rc-scale"><span class="rc-kicker">03 / 淘汰反馈</span><p class="rc-card-title">刚才淘汰对了吗？</p><p>如果同一偏移再次装入，拿残留的淘汰记录估计它是否值得更积极地保护。</p><p class="rc-card-route"><code>workingset_refault()</code></p></div>
</div>

这里的 anon/file 是 **LRU 分类**，不要直接用接口名来猜。普通匿名堆页通常在 anon，常规文件的 page cache 在 file。tmpfs 虽然以文件形式访问，其 folio 通常是 swap-backed，走 anon LRU，丢掉它不能像丢干净磁盘文件缓存那样直接重读原文件。反过来，合适的 `MADV_FREE` 匿名页可按 file LRU 管理。

## 2. 扫描比例由什么决定？

传统路径里，`shrink_node()` 先为这次扫描准备目标和状态，`shrink_lruvec()` 再调用 `get_scan_count()`，按列表算出要扫描的**基页数**。列表长度只是起点，回收优先级、可用 Zone 和 memcg 的 `memory.min` / `memory.low` 都会影响实际配额。后续扫描也可能随着回收目标达成而提前结束。

| 观察到的条件 | 上游 v6.6 的典型效果 |
| --- | --- |
| 当前回收不允许换出，或判断没有可回收匿名页的路径 | 扫描计划偏到 file-only。这里不仅看 swap，允许内存分层时也会考虑匿名页能否向较慢节点迁移。 |
| 传统路径下，目标 reclaim 是 memcg 回收，且取到的 swappiness 为 0 | 走 file-only 分支。不能把这个边界原样套到全局回收。 |
| file 缓存已经非常小，继续压它容易反复重读 | 全局回收可判定 `file_is_tiny`，在满足前面条件时偏向 anon。 |
| inactive file 充足，且没有要求对其 active 列表降级 | `cache_trim_mode` 可以先处理 file，避免不必要的匿名页换出。 |
| 没有命中上面的特殊情形，也不是高压下的均衡扫描分支 | 按 anon/file 估算成本和 swappiness 分配相对扫描压力。 |

**swappiness 是相对代价的偏好，不是“内存用到多少才交换”，也不是每轮固定淘汰比例。** 比如设为 100，只表示公式里两边的名义 I/O 权重相同。不代表两类页恰好各扫描一半，更不代表最终释放的一半来自 swap。即使两边扫描量一样，一边是干净文件页、另一边是难以解除映射的匿名页，结果也会明显不同。[v6.6 的 VM sysctl 文档](https://docs.kernel.org/6.6/admin-guide/sysctl/vm.html#swappiness) · [v6.6 的 vmscan.c](https://github.com/torvalds/linux/blob/v6.6/mm/vmscan.c)

## 3. 页被扫到时，什么算作「最近用过」？

常规读路径可显式调用 `folio_mark_accessed()`。在传统 LRU 模式，第一次通常先留下 `referenced` 标记，后续又被访问时，符合条件的 inactive folio 可被激活。映射访问不同。用户态直接碰虚拟地址时，不会每次都回到文件读函数。扫描器通过反向映射，在适用的页表映射里检查并清除访问迹象，再结合 folio 标记做决定。

<figure class="rc-figure rc-design">
  <span class="rc-kicker">图 01 / 以一张普通映射页为例</span>
  <div class="rc-lanes">
    <div class="rc-lane"><div><strong>第一次扫描</strong><small>采到单次页表引用</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>标为 referenced</strong><small>给它再走一轮的机会</small></div><span aria-hidden="true">→</span><div><strong>暂留 inactive</strong><small>不是一碰就激活</small></div></div>
    <div class="rc-lane rc-lane-direct"><div><strong>后续扫描</strong><small>又采到页表引用</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>已有标记，证据变强</strong><small>符合重新激活条件</small></div><span aria-hidden="true">→</span><div><strong>移到 active</strong><small>少和一次性流量竞争</small></div></div>
  </div>
  <figcaption>这是普通映射页的典型路径，不是对每次读写精确计数。文件可执行页、多处有效引用和反向映射锁竞争有单独分支。</figcaption>
</figure>

active 也不是永久豁免。inactive 不足，或者 `prepare_scan_count()` 看到近期因 refault 获得激活的计数在变，经典 LRU 可以允许从 active 补充候选。这样当应用换了一批热点，旧热点有机会降到 inactive，而新热点不必一直和刚读进来的冷页挤在一起。对应的函数是 `shrink_active_list()`、`shrink_inactive_list()` 和 `folio_check_references()`。[v6.6 的访问标记路径](https://github.com/torvalds/linux/blob/v6.6/mm/swap.c) · [v6.6 的 LRU 扫描器](https://github.com/torvalds/linux/blob/v6.6/mm/vmscan.c)

## 4. 页已经不在内存里了，内核怎么知道它回来过？

拿普通文件页做例子。符合条件的回收会把文件缓存 XArray 里的 folio 替换为一个 **shadow entry**。它是很小的淘汰记录，包含判断所需的节点、memcg、逻辑年龄以及历史 workingset 标记，不保存页内容。再次读取并装入同一偏移时，若遇到这个 shadow，`filemap_add_folio()` 可以调用 `workingset_refault()`。覆盖写入是这里的例外，shadow 本身也能被回收，所以统计看不到所有重复加载。

<figure class="rc-figure rc-design">
  <span class="rc-kicker">图 02 / 同一文件偏移在 XArray 中的三个状态</span>
  <div class="rc-lanes">
    <div class="rc-lane"><div><strong>folio A</strong><small>内容在 RAM</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>shadow(A)</strong><small>内容不在，留下淘汰记录</small></div><span aria-hidden="true">→</span><div><strong>新的 folio A′</strong><small>装入内容，并评估 refault</small></div></div>
  </div>
  <figcaption>判断发生在被淘汰的那个回收视角。统计则记到接收新 folio 的 lruvec，同一个共享文件偏移再次装入时，两者不必恰好属于同一 cgroup。</figcaption>
</figure>

传统 LRU 的判断尺子是 `nonresident_age`。可以把它想成**页竞争的逻辑里程表**。淘汰和某些激活会推进它，按基页计，不是毫秒、字节，也不是逐次访问的计数器。回来的时候，内核用当前年龄与 shadow 记下的淘汰年龄估算 **refault distance**。距离能放进当时那个回收视角下的竞争容量，就**试探性地**激活新 folio。

<details class="rc-disclosure rc-design">
  <summary>算个数字例子：24 页和 120 页有什么区别？</summary>
  <p>假设讲的是普通文件页，淘汰所在的 memcg 没有可用 swap，那个 lruvec 此时有 64 个 active file 基页。为便于理解，忽略 shadow 年龄打包带来的粒度。若逻辑年龄从 1,000 到 1,024，距离 24 不超过 64，可以试探性激活。若走到 1,120 才回来，距离 120 大于 64，不会由这次 refault 直接激活。</p>
  <p>实际公式取决于 refault 的类型和可用 swap。比如有可用 swap 时，文件页还会与 active/inactive anon 竞争。上面的 64 不是总 RAM、页缓存总量或固定阈值。</p>
</details>

这也是 `refault`、`activate`、`restore` 不该混为一谈的原因。识别到一个 shadow 后可以记一次 refault，但只有距离判断通过才会激活。若 shadow 还表明它此前属于被保护的 workingset，经典路径会记到 restore，并把这次重新装回的代价反馈给扫描策略。**有 refault 不一定是错杀，有大量短距离 refault 才更值得找同一批页是否被反复挤出。**[v6.6 的 workingset.c](https://github.com/torvalds/linux/blob/v6.6/mm/workingset.c) · [v6.6 的 filemap.c](https://github.com/torvalds/linux/blob/v6.6/mm/filemap.c)

## 5. 线上怎么分辨一次性清理和反复重读？

先用服务所在的 cgroup，取相邻两个时间点的差值。下面只读不修改系统，参数传实际 cgroup v2 目录。

```bash
snapshot_lru() {
    local cg=${1:?请传入服务的 cgroup v2 目录}
    date -Is
    if [ -r /sys/kernel/mm/lru_gen/enabled ]; then
        printf 'lru_gen='
        cat /sys/kernel/mm/lru_gen/enabled
    fi
    awk '$1 ~ /^(active_(anon|file)|inactive_(anon|file)|workingset_(refault|activate|restore)_(anon|file)|pgscan|pgsteal)$/' "$cg/memory.stat"
    cat "$cg/memory.pressure"
}
```

- **扫得多、释放也多，并且 file refault 增量小。** 可能只是在丢一次性文件缓存。仅凭缓存总量降了，不能判断服务退化。
- **file refault 和 activate 在同一个时间窗内一起涨。** 有相当一部分重新装入的页被判断值得保护。再看文件读、memory PSI 和请求延迟是否同步上升。相关性比只看 `Cached` 有用，但不替代应用侧证据。
- **扫得多而释放少，refault 不明显。** 优先查候选页为什么没释放，而不是先调 swappiness。可能是引用仍在、写回未完成，或者本轮不能走需要的 I/O 路径。

`memory.stat` 的 active/inactive 是字节量，workingset 计数按基页累加。不要直接拿两者相除。MGLRU 的 enabled 接口是位掩码，最低位表示主开关是否打开。只看到这个文件存在，不等于算法正在生效。[v6.6 的 cgroup v2 指标说明](https://docs.kernel.org/6.6/admin-guide/cgroup-v2.html#memory) · [v6.6 的 MGLRU 开关说明](https://docs.kernel.org/6.6/admin-guide/mm/multigen_lru.html#kill-switch)

## 6. 把不同版本放回各自的路径

- **上游 v6.6。** 上面关于四条队列、逻辑距离和激活条件的描述针对传统 LRU。开启 MGLRU 后，选择对象和解释 shadow 的方式都不同，不用这个距离公式反推代际回收。
- **6.6.y 稳定分支。** `v6.6.8` 补过 MGLRU 对文件缓存保护不足的问题，改变部分没有页表映射的文件 folio 的代际放置与保护。它只影响 MGLRU 的这部分行为，不是本文经典 LRU 的改版。[稳定分支提交 b2ce691b452f](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=b2ce691b452f2731bd7d30c5b05333bf2ae97a0d)
- **openEuler OLK-6.6。** 核对的提交 `9c770f673dd4` 包含额外的压缩 Swap 记账和回收策略 `47a1590064b8`。在对应配置、平台和 memcg 策略有效，且经典 LRU 正在运行时，它可在 `cache_trim_mode` 前改变 anon/file 扫描决策。不能推断每台 OLK-6.6 机器都启用。[openEuler 功能追踪](https://atomgit.com/openeuler/kernel/issues/9800)
- **后续上游。** `v7.3-rc1` 已包含用 vmstat 增量推导扫描平衡代价的改动，减少记录代价时对 LRU 锁的争用。这是代价输入的实现演进，不是 `v6.6` 的源码行为。[上游提交 7b9f4e5f8101](https://github.com/torvalds/linux/commit/7b9f4e5f8101)

## 小结

传统 LRU 先分配哪类页的扫描量，再检查单个 folio 的访问证据，最后用 refault 回看先前的淘汰。**决定尝试回收，不等于已经拿回物理页。** [下一篇](/posts/linux-memory-reclaim-folio-lifecycle/)跟着一个被选中的 folio，看为什么干净页、脏页和匿名页会在不同位置停下来。[内存管理知识地图](/os/memory/)
