# Experimental Mesa #4676 backport for Aurora Beta 4

**Candidate source patch only, not an official release, built ARM64 package, or M6 hardware result.** Upstream [Mesa #4676](https://github.com/aurora-silicon/mesa/pull/4676) is already merged into `aurora-wip` (merge `8af8b85c110b1e927a0c9af9a4ec4add76f60da6`, reviewed head `c02caa09b716357913e942d91b1734373fce811b`). The optional backport targets users of the older Aurora Beta 4 Mesa pin **`6e98bc6c8765cdc25fcf0a51d140827123203449`**, as found in [ALARM's package recipe](https://github.com/aurora-silicon/alarm-aurora/blob/main/packages/mesa-aurora/PKGBUILD). Do not apply if your Mesa already includes the fix or differs from this base.

The patch preserves the upstream G18G HAL300 VDM Stream Link compaction, CDM batch rollover including nested draw guard, U8 index widening, and upstream Gallium regression-test additions. Two hunks needed adaptation because Beta 4 predated the shared CDM helper and factored IA-query predicate. The backport intentionally preserves the original Beta 4 IA-query predicate rather than introducing the newer, unrelated query changes. No kernel, firmware, or device-tree changes are included.

## Verification on pristine Beta 4 source (cloud Debian x86_64)

- Source archive SHA-256 matched ALARM `sources.json`: `ec9a2bc0710804da536c70943a8fe9f2ae51141d8f02acce2f97473a0aae4601`.
- `git diff --check`, clean `git apply --check` and actual application, bytewise comparison of all three patched files, reverse application check: PASS.
- Upstream VDM Index List Core: 15,830 checks passed; upstream VDM Decode Core: 87,696 checks passed (compiled directly from the respective Meson target's C sources).
- Extracted backport decision-helper/address harness: 2,076 checks passed. Beta 4 IA predicate was verified unchanged after whitespace normalization. Isolated host checks are **not** full Gallium or hardware validation.
- **Not run:** full Mesa build, new Gallium DRM-shim regression suite, ALARM ARM64 packaging or M6 hardware repro. Please run those before considering this for distribution.

Patch SHA-256: `f19159446cf1d95b41eea0919d16c68fb00276bab683d3a2a0a8fe1dc9f7d238`.

Use the clean pinned source in a disposable checkout. Do not overwrite an active desktop driver; keep known-good packages and an independent recovery path before any testing. If `0x1000000040` recurs on a verified fixed build, follow the [maintainer's guidance in #4671](https://github.com/aurora-silicon/mesa/issues/4671#issuecomment-8088824408) and capture `AURORA_MESA_DEBUG=faulttrace,botrace` plus kernel logs. Keep #4671 open until actual M6 reproduction/validation establishes the outcome. This patch is shared for independent testing, not as a request to reopen or duplicate #4676. Upstream Mesa code and changes retain their original license and attribution.
