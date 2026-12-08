---
title: "一个 folio 被选中之后，为什么还不一定能释放？"
date: 2026-12-08T22:20:00+08:00
description: "沿 Linux v6.6 的 shrink_folio_list()，比较干净文件页、脏文件页和匿名页的回收路径，解释隔离、解映射、写回与最后一次引用。"
categories: ["OS"]
tags: ["Linux", "内存管理", "内存回收", "folio", "Page Cache"]
cover: /img/covers/linux-memory-reclaim-folio-lifecycle.svg
---

<link rel="stylesheet" href="/css/reclaim-article.css">

<section class="rc-feature rc-design" aria-label="回收时，同样冷的三种 folio 有不同结果">
  <div class="rc-feature-copy">
    <span class="rc-kicker">Linux 内存回收 · 03</span>
    <p class="rc-feature-title">页已经够冷，<br>为什么内存还没回来？</p>
    <p>内核挑出了三张暂时不用的页。一张是干净的文件缓存，一张是刚写脏的文件页，另一张装着进程的堆数据。访问热度差不多，能否释放却取决于各自的数据和引用还在哪里。</p>
  </div>
  <div class="rc-meters">
    <div class="rc-meter"><div class="rc-meter-row"><span>干净文件页</span><strong>可重读</strong></div><span>源文件仍有一份</span></div>
    <div class="rc-meter"><div class="rc-meter-row"><span>脏文件页 / 匿名页</span><strong>先留数据</strong></div><span>等写回，或找到另一个保存位置</span></div>
    <span class="rc-meter-note">冷是入选条件，不是释放承诺</span>
  </div>
</section>

[上一篇](/posts/linux-memory-reclaim-lru-workingset/)回答了内核怎么挑回收对象。这一篇假设经典 LRU 已经把一个候选 folio 从 inactive 列表隔离出来，沿上游 Linux `v6.6` 的 `shrink_folio_list()` 往下看。最重要的区别是：**从 LRU 摘下来、从进程页表解除映射、从缓存删除、把物理内存还给分配器，是四件不同的事。**

## 1. 先区分三个“还在用”

<div class="rc-scales rc-design" aria-label="folio 仍可能被三类关系持有">
  <div class="rc-scale"><span class="rc-kicker">01 / 页表</span><p class="rc-card-title">进程还能从虚拟地址找到它吗？</p><p>有映射时，回收可能需要用反向映射找到相关页表项并解除映射。</p><p class="rc-card-route"><code>folio_mapped()</code> · <code>try_to_unmap()</code></p></div>
  <div class="rc-scale"><span class="rc-kicker">02 / 数据</span><p class="rc-card-title">丢了 RAM 里的这份，还能恢复吗？</p><p>常规干净文件缓存可重读。脏数据或普通匿名数据要走不同的保存路径。</p><p class="rc-card-route"><code>folio_test_dirty()</code> · <code>pageout()</code></p></div>
  <div class="rc-scale"><span class="rc-kicker">03 / 引用</span><p class="rc-card-title">还有谁在持有这份内存？</p><p>即使没有页表映射，额外引用或设备 pin 也可能让物理内存不能释放。</p><p class="rc-card-route"><code>folio_ref_freeze()</code></p></div>
</div>

从 LRU 上隔离只是把候选交给当前回收者处理。回收者还得尝试拿 folio 锁，检查它是不是可淘汰、这次扫描能否解映射，并处理访问和写回状态。拿不到 folio 锁、发现近期的访问证据，或者发现页被 `mlock()` 锁在内存里，都可能在触碰 I/O 之前就停止释放尝试，而不是原地等到它能释放。

## 2. 同样很冷，三种 folio 的数据去哪了？

<figure class="rc-figure rc-design">
  <span class="rc-kicker">图 01 / 不考虑内存分层时的三条典型路径</span>
  <div class="rc-lanes">
    <div class="rc-lane"><div><strong>干净文件页</strong><small>文件已保存同样的数据</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>解除映射并移出缓存</strong><small>需要通过引用检查</small></div><span aria-hidden="true">→</span><div><strong>可释放</strong><small>回收本身不必写数据</small></div></div>
    <div class="rc-lane rc-lane-direct"><div><strong>脏文件页</strong><small>文件还没更新到这份内容</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>交给或等待写回</strong><small>写回发出不等于完成</small></div><span aria-hidden="true">→</span><div><strong>之后再检查</strong><small>确认干净且没有额外引用</small></div></div>
    <div class="rc-lane"><div><strong>普通匿名页</strong><small>没有原文件可供重读</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>建立或复用 swap 后备</strong><small>必要时换出并更新页表</small></div><span aria-hidden="true">→</span><div><strong>可释放驻留副本</strong><small>数据仍可从 swap 恢复</small></div></div>
  </div>
  <figcaption>这不是无条件必经的流程。未映射的页跳过解映射。还有额外引用、暂时不能进入 I/O 或无法取得 swap 槽位，都可能让这一轮回收停下。</figcaption>
</figure>

### 干净文件页：不用写数据，不代表可以直接 free

普通干净文件缓存通常能从文件重读。如果它被 `mmap`，回收需要先处理仍指向它的页表项。就算没有映射，缓存本身还持有 folio，另一个读者也可能刚拿到临时引用。`__remove_mapping()` 会以期望的引用计数尝试冻结引用，再检查是否重新变脏。只要仍有额外引用，或者检查时发现数据已变脏，就不能当成一张干净的空闲页。

这里强调“先检查并冻结引用，再看脏标记”是因为持有引用的使用者可能刚改过数据。单独观察一次“没映射”或者“看着是干净的”，不足以证明后面就能安全移出缓存。符合条件的回收才可能在 XArray 留下[上一篇讲的 shadow](/posts/linux-memory-reclaim-lru-workingset/)，供之后的 refault 识别。

### 脏文件页：清理请求不是写回完成

`v6.6` 的回收路径不会看到所有脏文件页就直接发写 I/O。正常文件写回可以由 flusher 批量处理。直接回收通常把这类页标记后跳过，而 `kswapd` 在特定条件下才可能尝试走 `pageout()`。还要检查当前上下文能否进入文件系统、是否允许写页，以及 mapping 有没有合适的回调。已经在写回的页同样有不同处理，不能笼统理解为“总会等”或“永不等待”。

即使 `pageout()` 返回 `PAGE_SUCCESS`，也只够让回收者继续判断。异步写回还在跑、folio 被重新写脏，或者回收者重新拿锁失败，都不会在此刻把它变成空闲内存。这里说的“干净”是回收看到的内核状态，也**不等价于应用拿到了持久化保证**。

### 匿名页：先解决以后去哪读，再释放现在这份

普通堆页是匿名私有数据。对需要保留且尚未进入 swap cache 的页，`v6.6` 的常见路径是先取得 swap 槽位并加入 swap cache，之后再尝试解除页表映射。这个顺序有意义，匿名映射需要保留能够把数据找回来的位置。分配槽位本身不等于写到后端，加入 swap cache 也不等于 RAM 里的副本已释放。如果 swap 额度用尽、当前不允许所需 I/O 或解映射失败，候选就可能被保留。

有两个重要例外。应用用 `MADV_FREE` 标记且状态仍允许丢弃的匿名页，不必照普通匿名页的方式保存旧内容。启用了内存分层时，回收还可能先尝试把候选迁到较慢节点。迁移为**源节点**腾了位置，但内容仍在另一片 RAM，不等于全机少占了同样多的内存。[v6.6 的 vmscan.c](https://github.com/torvalds/linux/blob/v6.6/mm/vmscan.c) · [v6.6 的反向映射实现](https://github.com/torvalds/linux/blob/v6.6/mm/rmap.c)

## 3. 扫得多、回收少，下一步该查哪里？

看同一时间窗口的变化，先确认是后台还是直接回收，以及压力是不是来自某个 cgroup。不要把开机以来的累计值直接当作卡顿发生时的比率。下面只是只读快照，重复取样再做差。

```bash
date -Is
awk '$1 ~ /^(pgscan_(direct|kswapd|anon|file)|pgsteal_(direct|kswapd|anon|file)|pgdemote_(direct|kswapd)|nr_(dirty|writeback)|pswp(in|out))$/' /proc/vmstat
cat /proc/pressure/memory
```

| 同一时间窗里的现象 | 下一步看什么 |
| --- | --- |
| `pgscan_file` 高，`pgsteal_file` 偏低，脏页或写回量上涨 | 核对服务的 `memory.stat` 中 `file_dirty`、`file_writeback`，以及文件写入和设备 I/O 延迟。系统级脏页变多本身不能证明就是这个服务。 |
| `pgscan_anon` 高，回收进展小，`pswpout` 不明显 | 查 swap 是否可用、组内 swap 限额、回收上下文以及是否在尝试 demotion。不要把“没有 swap 写入”直接翻译成“回收器没碰匿名页”。 |
| 已回收不少但业务还是慢 | 看 refault、PSI 和业务延迟。可能正不断淘汰业务刚好需要的页，也可能回收本就不是这次卡顿的主因。 |

想把原因再缩小一层，可以看本机支持的 `vmscan:mm_vmscan_lru_shrink_inactive`。在上游 `v6.6` 的传统路径，该事件报告批次的 `nr_scanned`、`nr_reclaimed`、`nr_dirty`、`nr_writeback`、`nr_ref_keep` 和 `nr_unmap_fail` 等。这样能把“保留是因为看到了引用”和“遇到解映射失败”分开看。字段不是能简单相加的漏斗，有些计数可能重叠。发行版和不同回收算法也可能更换事件字段或调用点，先看本机 tracefs 对应事件的 `format`。[v6.6 的 tracepoint 定义](https://github.com/torvalds/linux/blob/v6.6/include/trace/events/vmscan.h) · [v6.6 的 cgroup v2 指标说明](https://docs.kernel.org/6.6/admin-guide/cgroup-v2.html#memory)

<details class="rc-disclosure rc-design">
  <summary>源码阅读顺序：从独立的几个阶段入手</summary>
  <ul>
    <li><code>shrink_inactive_list()</code>：看候选从哪里来，以及扫描和回收读数从哪里记。</li>
    <li><code>shrink_folio_list()</code>：把“访问证据”“保存数据”“撤映射”“移出缓存”分开读，不用先背所有分支。</li>
    <li><code>__remove_mapping()</code>：对照文件缓存和 swap cache 的删除过程，留意撤了映射为什么还要检查引用和脏状态。</li>
    <li><code>try_to_unmap()</code>：若想了解页表项是在何时清除或转换的，再跳到 <code>mm/rmap.c</code> 看。</li>
  </ul>
</details>

## 4. 哪些细节不该跨版本照搬？

- **上游 v6.6。** 本文走的是普通 folio 的路径。大 folio 可能分裂后再走后续步骤，内存分层允许迁移时也有专门分支。
- **6.6.y 稳定分支。** `v6.6.62` 回移了 THP 延迟分裂队列的修正。涉及 memcg 的大页换出时，先正确处理延迟分裂队列，再清除原来的记账关联。检查大 folio 的回收尾部时，别只看初版的调用顺序。[稳定分支提交 fc4951c3e335](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=fc4951c3e3358dd82ea508e893695b916c813f17)
- **openEuler OLK-6.6。** 在核对的 `9c770f673dd4` 上，大 folio 解映射已包含从后续主线回移的 `TTU_SYNC` 相关调整（OLK 提交 `ae28b905e21d`）。追踪 THP 时对照目标分支的 `try_to_unmap()` 参数，本文并不把 OLK 的大页回收当作未经改动的上游 `v6.6`。[所回移的上游提交](https://github.com/torvalds/linux/commit/e5a119c4a6835a53f93fcfba6c177daef58467e3)
- **后续上游。** 到 `v6.18`，`pageout()` 不再负责写回普通文件系统 folio，普通文件写回交给独立路径。swap 和 shmem 调用各自的 writeout，不能照搬 `v6.6` 的 `a_ops->writepage()` 路径。[v6.18 的 vmscan.c](https://github.com/torvalds/linux/blob/v6.18/mm/vmscan.c)

## 小结

被 LRU 选中只说明值得**尝试**回收。能不能腾出 RAM，要同时回答三件事：旧数据还有没有可靠的去处，页表能不能撤掉，最后的使用者有没有放手。[下一篇进入 Swap](/posts/linux-swap-anonymous-folio/)，跟着匿名页从建立槽位走到 PTE 里的 swap entry，再看下次缺页如何找回数据。[内存管理知识地图](/os/memory/)
