Lilu
====

[![Build Status](https://github.com/acidanthera/Lilu/actions/workflows/main.yml/badge.svg?branch=master)](https://github.com/acidanthera/Lilu/actions) [![Scan Status](https://scan.coverity.com/projects/16137/badge.svg?flat=1)](https://scan.coverity.com/projects/16137)

An open source kernel extension bringing a platform for arbitrary kext, library, and program patching throughout the system for macOS.

## HP Elite x2 user-patcher fork

Updated 2026-10-08. This fork is maintained at [yjmd2222/Lilu](https://github.com/yjmd2222/Lilu), with HP changes on `x2g2-userpatch`. It is a custom rotation workaround tested on the HP Elite x2 1012 G2, macOS Ventura 13.7.8 (22H730). The local checkout directory may be named `LiluPatched`; the product remains `Lilu.kext`.

### Attribution

- **[vit9696 and Acidanthera](https://github.com/acidanthera/Lilu)** created and maintain upstream Lilu. Their license, copyright notices, credits and Git history are preserved.
- **[joevt](https://github.com/joevt/Lilu)** supplied the user-patcher/shared-cache work this fork builds on, including patching validated shared-cache pages without reading a standalone target library from disk and associated startup activation changes. These mechanisms are joevt's work, not an original implementation by this HP fork.
- **The HP fork** merged upstream updates, accepted PrivateFrameworks paths for cache-page patches, added diagnostic markers, fixed Release compilation issues and restored the upstream public `KernelPatcher::LookupPatch` ABI after the initial combined fork broke existing plugins.

The existing upstream credits below remain applicable. This fork retains Lilu's [BSD 3-clause license](LICENSE.txt); HP-specific changes do not replace the original attribution.

### Why this fork exists

The standard user patcher in the upstream source used here is disabled on macOS 11+. Its normal lookup path expects a library executable on disk. Ventura's SkyLight executable is instead in the dyld shared cache, so that path cannot supply the rotation guard needed on this machine.

This fork enables the user patcher and carries joevt's shared-cache page mechanism. The separate **FBReannounce 0.2.0** plugin registers a 56-byte null-display guard for SkyLight's `rebuild_one_menu_bar` and reannounces the internal framebuffer after rotation. The actual SkyLight patch and framebuffer policy live in FBReannounce, not in Lilu. Standalone WSNullGuard was merged into that plugin.

Working code baseline: `0ed8decd8be0c875ed4a8102647e06dd5562de60`, runtime version 1.7.3. The corrected build boots with AppleALC and WhateverGreen, and the shared-cache patch has been verified in boot logs. This is not an upstream-supported rotation solution or a recommendation to replace stock Lilu on unrelated machines.

### Compatibility and recovery

An earlier version added fields to the public `KernelPatcher::LookupPatch` structure. Existing plugins used the upstream structure layout, causing a kernel panic in AppleALC's patch request. The working revision restores `kern_patcher.hpp/.cpp` to upstream. Preserve that ABI; do not reintroduce the extra fields. The remaining `UserPatcher::LookupStorage` layout difference is internal.

The fork also carries startup-hook changes and activates other registered user patches, including WhateverGreen's Shiki. Those differences are part of the tested local setup and should be considered when updating the fork. Use the system's single `Lilu.kext`; do not install this alongside another Lilu.

`-liluuseroff` disables user-space patching, including the SkyLight guard. `-wsngoff` disables the guard in FBReannounce, and `-fbreannounceoff` disables that combined plugin. Turn automatic rotation off before disabling its guard; unguarded internal rotation can crash WindowServer. Keep a known-good Lilu/config backup for recovery. The ordinary upstream release links below provide stock Lilu, not this modified build.

Remotes in the development checkout: `origin` = yjmd2222, `upstream` = Acidanthera, `joevt` = the user-patcher reference fork. Upstream and reference remotes are for fetching and comparison.

---

#### Features
- Generic kext patcher
- Generic process patcher (64-bit with basic 32-bit functionality)
- Generic framework/library patcher (64-bit with basic 32-bit functionality)
- Provides a unified plugin API

#### Installation
You should install this kext along with the plugin kexts depending on it.  
The prebuilt binaries are available on [releases](https://github.com/vit9696/Lilu/releases) page.  
Several existing plugins possibly with code samples are available on [known plugins](https://github.com/vit9696/Lilu/blob/master/KnownPlugins.md) page.
To compile a plugin copy the debug version of Lilu.kext into its directory.

#### Configuration
- Add `-liludbg` to enable debug printing (available in DEBUG binaries).
- Add `-liludbgall` to enable debug printing in Lilu and all loaded plugins (available in DEBUG binaries).
- Add `-liluoff` to disable Lilu.
- Add `-liluuseroff` to disable Lilu user patcher (for e.g. dyld_shared_cache manipulations).
- Add `-liluslow` to enable legacy user patcher.
- Add `-lilulowmem` to disable kernel unpack (disables Lilu in recovery mode).
- Add `-lilubeta` to enable Lilu on unsupported OS versions (macOS 26 and below are enabled by default).
- Add `-lilubetaall` to enable Lilu and all loaded plugins on unsupported os versions (use _very_ carefully).
- Add `-liluforce` to enable Lilu regardless of the mode, OS, installer, or recovery.
- Add `liludelay=1000` to enable 1 second delay after each print for troubleshooting.
- Add `lilucpu=N` to let Lilu and plugins assume Nth CPUInfo::CpuGeneration.
- Add `liludump=N` to let Lilu DEBUG version dump log to `/var/log/Lilu_VERSION_KERN_MAJOR.KERN_MINOR.txt` after N seconds

#### Peculiarities
Most of the plugins cease to function in safe (`-x`) mode.  
By default Lilu itself does not function in single-user (`-s`) mode, unless `-liluforce` is present.

#### Discussion
[InsanelyMac topic](http://www.insanelymac.com/forum/topic/321371-lilu-—-kext-and-process-patcher/) in English  
[AppleLife topic](https://applelife.ru/threads/lilu-patcher-kekstov-i-processov.1964133/) in Russian

#### Contribution
For the contributors with programming skills the headers are filled with AppleDOC comments.  
Earlier code changes could be tracked in [AppleALC](https://github.com/vit9696/AppleALC) project.  
Writing and supporting code is fun but it takes time. Please provide most descriptive bugreports or pull requests.

#### Credits
- [Apple](https://www.apple.com) for macOS  and [lzvn](https://github.com/lzfse/lzfse) decompression
- [Brad Conte](https://github.com/B-Con) for [SHA-256 implementation](https://github.com/B-Con/crypto-algorithms)
- [fG!](https://github.com/gdbinit) for [Onyx The Black Cat](https://github.com/gdbinit/onyx-the-black-cat) used as a base of the kernel patcher
- [Nguyen Anh Quynh](https://github.com/aquynh) for [capstone](https://github.com/aquynh/capstone) disassembler module
- [Pike R. Alpha](https://github.com/Piker-Alpha) for original [lzvn](https://github.com/Piker-Alpha/LZVN) decompression
- [Ralph Hempel](https://github.com/rhempel) for [umm_malloc](https://github.com/rhempel/umm_malloc) static pool allocator
- Vyacheslav Patkov for [hde64](https://github.com/mumble-voip/minhook/tree/7d80cff1de5c87b404e7ac451757bfa77e5e82da/src/hde) simple disassembler module
- [07151129](https://github.com/07151129) for some code parts and suggestions
- [vit9696](https://github.com/vit9696) for writing the software and maintaining it
