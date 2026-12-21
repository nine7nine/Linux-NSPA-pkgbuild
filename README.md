# Linux-NSPA:

![My Image](/images/linux-nspa-banner.png)

### Linux-NSPA Archlinux Packages

This repo contains customized PREEMPT_RT kernel packages that have additional
patchwork and out-of-tree features added. Patchwork taken from CachyOS, Intel,
Google, KernelToast, Mainline/Upstream and various other sources.

Current package: Linux-7.4.0-1-nspa (Arch package 7.4-1).

### Features/Patchwork:

* PREEMPT_RT_FULL : Realtime Linux Patchset
* Scheduler backports, optimizations, modifications, etc.
* Locking backports, hacks && modifications
* PW locks and per-CPU queued flush work for swap, SLUB and memcg
* RT-mutex priority-inheritance fixes and tests
* Bounded stack buffers for small futex waits and VFS xattr requests
* Userfaultfd/mprotect page-table allocation-error fixes
* RT push-IPI accounting and preemptible kernel TLB waits
* GCC 16 LTO support with strict objtool and section checks
* Multigenerational LRU and memory-management correctness fixes
* Subset of Intel Clear Linux Kernel patches
* Subset of KernelToast's kernel patchwork
* Various Performance / interactivity related changes
* NTsync priority inheritance, aggregate waits and boost channels for Wine-NSPA
* Linux-Surface Patchwork (Microsoft Surface Devices)
* Scheduler, workqueue, MM/TLB, allocator and i915 fixes from mainline
* Subsystem backports from mainline & -tip
* Misc fixups, hacks and tweaks

Non-exhaustive feature list, because it tends to shift and change over time.
Generally, I follow stable kernel releases and the published RT patchsets, but
also try to follow mainline. It's not uncommon that I rebase an RT patch (when
trivial) and/or jump to using mainline Linux -RC kernels. However, it depends on
how significant kernel changes are VS. my patchwork...

SPECIAL NOTE:

The PKGBUILD by default will use a kernel config for my Microsoft Surface Pro 7.
This can be overridden and the generic kernel config can be used instead. The
generic config includes broad storage, filesystem, network, graphics, audio,
USB and virtualization support for Intel, AMD and other x86-64 systems. It
builds substantially more modules, increasing compile time significantly.

Both configs include PREEMPT_RT, PW locks, compile-time scheduler features,
NTsync, 1000 Hz ticks and multigenerational LRU. GCC LTO and PW-based memcg
drains are enabled by default in the PKGBUILD. The build requires GCC 16 or
newer; leave `_gcc_lto=` empty for a non-LTO build or `_memcg_pw=` empty for stock
memcg drains. The NTsync extensions are intended for Wine-NSPA.
Android Binder/Waydroid support is disabled in both configurations.

A generic config can be used by leaving this option empty (in PKGBUILD):

_config_Surface7=

Generic builds use portable x86-64 code generation. Automatic native-CPU
optimization applies to Surface/current-config builds. The personal VMX BIOS
workaround defaults to Surface builds only.

Ideally though, you will want to use your own localmodconfig via modprobed-db
and enable `_localmodcfg=y` in the PKGBUILD:

https://wiki.archlinux.org/title/Modprobed-db
