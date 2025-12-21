# Stable integration branches

I curate the following stable integration branches, primarily for my own needs.  They are stable in the sense that I consider them strictly more stable than `dev` or a release branch for use with AArch64 (ARM64) and possibly AArch32 (ARM), i.e. they fix known bugs and do not introduce new bugs.  They are integration branches in that they integrate changes that are queued for integration upstream.

Contrary to upstream, I use a rebase-centric model (no squashing, no merging), and will edit git history when needed.  Commit hashes beyond the branch point can change at any time, for instance when I replace an older version of a change with a newer version of a change.

### `droe/2.1.4+fixes` (last updated 2025-12-20)

`dev` after the 2.1.4 release, the rust split and the arm32 insn hooking ([260e551](https://github.com/unicorn-engine/unicorn/commit/260e551)), plus the following:

-   [unicorn-engine/unicorn#2262](https://github.com/unicorn-engine/unicorn/pull/2262) arm64: Add PAuth helpers for signing, stripping and authentication of pointers
-   [unicorn-engine/unicorn#2275](https://github.com/unicorn-engine/unicorn/issues/2275) AArch64: ldraa/ldrab use wrong pointer authentication diversifier
-   [unicorn-engine/unicorn#2276](https://github.com/unicorn-engine/unicorn/pull/2276) Avoid memory corruption in arm context save/restore code

### `droe/2.1.1+fixes` (last updated 2025-01-06)

`master` at 2.1.1 release plus the following:

-   [unicorn-engine/unicorn#2023](https://github.com/unicorn-engine/unicorn/pull/2023) Python: Fix assertion failure on ctl_flush_tb()
-   [unicorn-engine/unicorn#2028](https://github.com/unicorn-engine/unicorn/pull/2028) qemu/tcg: fix UC_HOOK_MEM_READ on aarch64
-   [fbf34af](https://github.com/unicorn-engine/unicorn/commit/fbf34af81ca959b16f4b744667742842e41be56a) Fix off-by-one bug [in page size handling] and add a unit test
-   [unicorn-engine/unicorn#2084](https://github.com/unicorn-engine/unicorn/pull/2084) Allow uc_ctl_set_page_size() for arm64
