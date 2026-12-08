---
title: "匿名页换出后，再访问时怎么找回来？"
date: 2026-12-08T23:30:00+08:00
description: "跟着上游 Linux v6.6 的一个匿名页走完 Swap。区分 swap entry、swap cache 和交换后端，再解释换入缺页、zram、zswap 与常见读数。"
categories: ["OS"]
tags: ["Linux", "内存管理", "内存回收", "Swap", "zram"]
cover: /img/covers/linux-swap-anonymous-folio.svg
---

<link rel="stylesheet" href="/css/reclaim-article.css">

<section class="rc-feature rc-design" aria-label="一个堆地址换出前后不变，页表项的含义发生了变化">
  <div class="rc-feature-copy">
    <span class="rc-kicker">Linux 内存回收 · 04</span>
    <p class="rc-feature-title">地址没变，<br>原来的页去哪了？</p>
    <p>程序再次解引用同一个堆指针，读到的仍是原来的值。但这次访问之前，原来的物理页已经可以给别人用了。内核靠什么认出这份数据，又从哪里取回？</p>
  </div>
  <div class="rc-meters">
    <div class="rc-meter"><div class="rc-meter-row"><span>驻留时的页表项</span><strong>物理页</strong></div><span>CPU 可以通过页表继续访存</span></div>
    <div class="rc-meter"><div class="rc-meter-row"><span>换出后的页表项</span><strong>交换条目</strong></div><span>触发缺页，内核按条目找回数据</span></div>
    <span class="rc-meter-note">进程看到的是同一个虚拟地址</span>
  </div>
</section>

[上一篇](/posts/linux-memory-reclaim-folio-lifecycle/)讲到，普通匿名页不像干净文件缓存，没法丢掉以后再从原文件重读。这里选一个普通的匿名基页，沿上游 Linux `v6.6` 走完换出和换入。不把 tmpfs、KSM、显式丢弃或大 folio 的特殊路径混进这个例子，版本差异放在最后单讲。

## 1. 先把三个容易混淆的名字分开

<div class="rc-scales rc-design" aria-label="Swap 的条目、内存缓存与后端">
  <div class="rc-scale"><span class="rc-kicker">01 / 定位</span><p class="rc-card-title">swap entry 是地址凭据</p><p>由交换区类型和区内槽位偏移组成。进程页表里可以保存这样的条目，条目里没有用户数据。</p><p class="rc-card-route"><code>swp_type()</code> · <code>swp_offset()</code></p></div>
  <div class="rc-scale"><span class="rc-kicker">02 / 驻留副本</span><p class="rc-card-title">swap cache 仍在 RAM</p><p>内核可按交换条目找到关联的 folio。它用于协调换入、换出及共享同一数据的访问。</p><p class="rc-card-route"><code>swap_cache_get_folio()</code></p></div>
  <div class="rc-scale"><span class="rc-kicker">03 / 存放数据</span><p class="rc-card-title">交换后端保存内容</p><p>槽位可以来自交换分区、交换文件或配置为交换设备的 zram。zswap 则可在前面缓存压缩内容。</p><p class="rc-card-route"><code>/proc/swaps</code></p></div>
</div>

比如 `type=1, offset=2048` 可以理解为「第 1 号交换区的第 2048 个槽位」。这里只是示意。这个偏移不是进程虚拟地址，也不直接等于磁盘扇区号。它如何对应后端位置由实现决定。一个值得记住的边界是：**PTE 已经换成 swap entry，不等于对应 folio 一定离开了 RAM。**[v6.6 的 swap entry 编解码](https://github.com/torvalds/linux/blob/v6.6/include/linux/swapops.h)

## 2. 换出不是一个动作，而是交接三种状态

<figure class="rc-figure rc-design">
  <span class="rc-kicker">图 01 / 保存旧内容，并把进程页表切换到可恢复的位置</span>
  <div class="rc-lanes">
    <div class="rc-lane"><div><strong>分配槽位</strong><small>在后端地址空间里预留位置</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>加入 swap cache</strong><small>此时原 folio 仍在 RAM</small></div><span aria-hidden="true">→</span><div><strong>替换匿名 PTE</strong><small>虚拟地址不变，改记交换条目</small></div></div>
    <div class="rc-lane rc-lane-direct"><div><strong>需要保存时写出</strong><small>可能由 zswap 接住</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>确认可回收</strong><small>写回、引用等条件满足</small></div><span aria-hidden="true">→</span><div><strong>释放驻留副本</strong><small>槽位仍可能被 PTE 引用</small></div></div>
  </div>
  <figcaption>这里画的是需要新槽位、且最终成功换出的普通匿名页。已有可复用的 swap 后备、没有写回权限或发生并发访问时，路径会不同。</figcaption>
</figure>

`shrink_folio_list()` 处理尚未进入 swap cache 的普通匿名候选时，会调用 `add_to_swap()`。后者分配条目并把现有 folio 加进 swap cache，还没有把内容写出去。随后 `try_to_unmap()` 遍历映射，在适用的匿名 PTE 中建立交换引用，并按需把原来的 present PTE 换成 swap entry。对应用来说，VMA 仍然存在，原地址也仍然有效。

写出是另一件事。在 `v6.6`，swap cache 的写回会到 `swap_writepage()`。它可以尝试让 zswap 保存压缩数据，否则进入实际交换后端的写出路径。交换分区或普通交换文件最终涉及其存储路径。若后端是 zram，写请求进入的是内存块设备，并不因此要求物理磁盘有一笔写入。等数据处理和引用检查允许以后，回收器才可能移除 swap cache 中的驻留副本，并释放原来的物理页。[v6.6 的 swap cache](https://github.com/torvalds/linux/blob/v6.6/mm/swap_state.c) · [v6.6 的反向映射](https://github.com/torvalds/linux/blob/v6.6/mm/rmap.c) · [v6.6 的交换 I/O](https://github.com/torvalds/linux/blob/v6.6/mm/page_io.c)

## 3. 换入时，缺页也不一定要去磁盘

CPU 不能直接用这个非 present PTE 访存。触发缺页后，`do_swap_page()` 从原 PTE 解出交换条目。这里还有迁移条目等特殊编码，内核会先区分，**不是看到非 present 就读 Swap**。

<figure class="rc-figure rc-design">
  <span class="rc-kicker">图 02 / 同一个条目，两种找回内容的方式</span>
  <div class="rc-lanes">
    <div class="rc-lane"><div><strong>swap cache 命中</strong><small>关联 folio 还在 RAM</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>复用已有 folio</strong><small>可能还要拿锁或等它就绪</small></div><span aria-hidden="true">→</span><div><strong>重建映射</strong><small>这次不需要新发起后端读取</small></div></div>
    <div class="rc-lane rc-lane-direct"><div><strong>swap cache 未命中</strong><small>需要新的驻留副本</small></div><span aria-hidden="true">→</span><div class="rc-lane-actor"><strong>预读或同步换入</strong><small>zswap 解压，或调用交换后端</small></div><span aria-hidden="true">→</span><div><strong>重建映射</strong><small>核对页表未变、数据有效</small></div></div>
  </div>
  <figcaption>普通换入路径可预读相邻数据。同步交换设备满足条件时有一条可跳过 swap cache 的快路径。设备是否同步与数据是否来自物理磁盘是两回事。</figcaption>
</figure>

未命中时，普通分支通过 `swapin_readahead()` 找回数据，可顺便预读相邻页。在初版 `v6.6`，同步交换设备且条目引用数为 1 时，还有直接分配一个基页并调用 `swap_readpage()`、不插入 swap cache 的路径。读函数先尝试 zswap。未从那里返回数据，再按交换区类型选择文件系统或块设备路径。

最后内核重新检查 PTE 是否还是原来的条目，确认 folio 已就绪，再建立 present PTE 和反向映射。这次映射需要的 swap 引用会被放掉，但**不保证整个槽位马上释放**，其他 PTE 或 swap cache 还可能持有它。是否能把页直接映射为可写，也要遵守匿名页独占和写时复制的条件。[v6.6 的缺页处理](https://github.com/torvalds/linux/blob/v6.6/mm/memory.c) · [v6.6 的 swap 引用管理](https://github.com/torvalds/linux/blob/v6.6/mm/swapfile.c)

## 4. zram 和 zswap 在哪一层？

| 名称 | 在交换路径的位置 | 看它时最容易弄反的事 |
| --- | --- | --- |
| 交换分区、普通交换文件 | 交换区的存储后端 | 承担读写的是实际配置的交换区，不是某个固定磁盘。 |
| zram | 一种压缩 RAM 块设备，可作为交换区 | `/proc/swaps` 的占用是逻辑槽位占用，不等于 zram 实际用了多少物理 RAM。 |
| zswap | 已配置交换区前面的压缩缓存 | 它不是额外的交换区，不会作为独立设备列在 `/proc/swaps`。压缩缓存里的数据也可能再写往后端。 |

例如，使能 zswap 且换入时命中其压缩缓存，可能既有一次主要缺页，也没有新的磁盘读请求。原因不是缺页统计有误，而是「发生了主要缺页」与「存储设备读了一笔」在这个路径上不是同一件事。zram 的读写也可能增加 Swap 页计数，但代价主要来自内存访问、压缩与解压，不应按磁盘 I/O 解读。[Linux 6.6 的 zswap 文档](https://docs.kernel.org/6.6/admin-guide/mm/zswap.html) · [Linux 6.6 的 zram 文档](https://docs.kernel.org/6.6/admin-guide/blockdev/zram.html)

## 5. Swap 用了多少，和现在换得有多忙，要分开读

以下是一次只读快照。在同一机器上取两个时间点并做差，必要时把目标服务的实际 cgroup v2 目录作为参数传入。

```bash
snapshot_swap() {
    local cg=${1:-}
    local f
    date -Is
    getconf PAGESIZE
    cat /proc/swaps
    awk '/^(SwapTotal|SwapFree|SwapCached):/' /proc/meminfo
    awk '$1 ~ /^(pswpin|pswpout|zswpin|zswpout|pgmajfault)$/' /proc/vmstat
    if [ -n "$cg" ]; then
        for f in memory.swap.current memory.swap.max memory.swap.events \
            memory.zswap.current memory.pressure; do
            if [ -r "$cg/$f" ]; then
                printf '\n[%s]\n' "$f"
                cat "$cg/$f"
            fi
        done
    fi
}
```

- **已用 Swap 高，但缺页和换入换出增量低。** 可能是之前换出的冷页仍没被使用。单看存量，不足以判断现在发生了抖动。
- **活跃窗口里换入、换出和 major fault 同时上涨。** 值得看是否在反复搬运热数据，再对照目标服务的延迟、内存 PSI 和后端指标。major fault 还包括文件缺页，不能全归为 Swap。
- **整机还有 SwapFree，但这个服务换不出去。** 看目标组及祖先的 `memory.swap.max` 和 `memory.swap.events`。组级限制和整机交换区容量是两层约束。
- **想量化压缩。** 先确认是 zram 还是 zswap，区分逻辑交换占用、驻留的 swap cache、压缩数据占用和真实后端 I/O。不要对这些不同口径的数字直接求和。

`pswpin` / `pswpout` 是全机累计页计数，不是毫秒，也不是块设备 I/O 次数。支持 zswap 的内核还可提供 `zswpin` / `zswpout`，需要分开看。cgroup 的 `memory.swap.current` 与 `memory.zswap.current` 则分别反映逻辑交换用量和 zswap 压缩内存用量。[Linux 6.6 的 cgroup v2 内存接口](https://docs.kernel.org/6.6/admin-guide/cgroup-v2.html#memory-interface-files)

## 6. 对照代码时，把这几个版本分开

- **上游 v6.6。** 本文的普通匿名基页路径、`swap_readpage()` 命名，以及同步设备的单页判断以初版源码为准。
- **6.6.y 稳定分支。** `v6.6.19` 回移了同步换入绕过 swap cache 的并发正确性修复。修复后的快路径会先保护槽位，再在缺页处理完后放开，不能继续拿初版的细节解释维护版。[稳定分支提交 305152314df8](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=305152314df82b22cf9b181f3dc5fc411002079a)
- **openEuler OLK-6.6。** 核对的 `9c770f673dd4` 包含稳定版修复，也回移了同步设备大 folio 换入（`682e86f73edb`）和槽位竞争等待的改动。分析 zram 换入延迟时，应对照实际分支的 `do_swap_page()`。[openEuler 槽位等待改动](https://mailweb.openeuler.org/archives/list/kernel%40openeuler.org/message/GK5XZSVIJZVYOV4DXX4OGSAV3FUXI6MB/)
- **后续上游。** `v6.12` 已支持在同步设备上按条件换入大 folio。它不是无条件的大页换入，不能把多个相邻 PTE 指向交换区直接等同于“必然会按大 folio 恢复”。[上游提交 242d12c98174](https://github.com/torvalds/linux/commit/242d12c98174584a18965cfab95778893872d650)

## 小结

Swap 保住的是匿名数据和原虚拟地址的对应关系，不要求同一个物理页一直驻留。页表中的条目负责定位，swap cache 负责协调 RAM 里的副本，交换后端负责保存内容。下一篇沿这条路径进入 zram，算清它明明占 RAM，为什么仍能腾出内存，以及什么时候几乎省不下空间。[内存管理知识地图](/os/memory/)
