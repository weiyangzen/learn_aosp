# AOSP Source Repository List

Generated from a 3-agent, 3-round review on 2026-05-22.

## Boundary

AOSP is not one repository. The complete source study set is manifest-driven:

1. `platform/manifest` for the buildable Android platform source tree.
2. `mirror/manifest` for the full set of projects hosted on `android.googlesource.com`.
3. `kernel/manifest` for Android kernel source and kernel build tooling.

Hand-written lists are navigation aids only. For reproducible research, freeze the manifest branch and revision.

## Authoritative Manifests

| Area | URL / Command | Notes |
|---|---|---|
| Platform AOSP | https://android.googlesource.com/platform/manifest/ | Buildable platform source manifest. |
| Current official init | `repo init -u https://android.googlesource.com/platform/manifest -b android-latest-release` | `android-latest-release` is the recommended init branch. As of 2026-05-22, it resolves to `android16-qpr2-release`. |
| All hosted repo discovery mirror | https://android.googlesource.com/mirror/manifest/ | Broad mirror of projects hosted on AOSP servers; useful for discovery, not one build target. |
| Superproject | https://android.googlesource.com/platform/superproject/ | Superproject mapping for platform checkouts. |
| Kernel manifests | https://android.googlesource.com/kernel/manifest/ | Android kernel source checkouts. |

Example platform checkout:

```bash
repo init --partial-clone --no-use-superproject \
  -u https://android.googlesource.com/platform/manifest \
  -b android-latest-release
repo sync -c -j8
```

Example mirror checkout:

```bash
repo init --mirror -u https://android.googlesource.com/mirror/manifest -b main
repo sync
```

Example kernel checkout:

```bash
repo init -u https://android.googlesource.com/kernel/manifest -b common-android-mainline
repo sync
```

## Core Platform Repository Families

Use the selected `platform/manifest` revision as the source of truth for the exhaustive project set.

| Family | Key URLs | Notes |
|---|---|---|
| Runtime/libc/core Java | https://android.googlesource.com/platform/art/ , https://android.googlesource.com/platform/libcore/ , https://android.googlesource.com/platform/bionic/ , https://android.googlesource.com/platform/dalvik/ | ART, Java core libraries, libc, legacy Dalvik history. |
| Frameworks | https://android.googlesource.com/platform/frameworks/base/ , https://android.googlesource.com/platform/frameworks/native/ , https://android.googlesource.com/platform/frameworks/av/ , https://android.googlesource.com/platform/frameworks/minikin/ | Java framework, native framework, media/audio/video, text. |
| System | https://android.googlesource.com/platform/system/core/ , https://android.googlesource.com/platform/system/sepolicy/ , https://android.googlesource.com/platform/system/apex/ , https://android.googlesource.com/platform/system/netd/ , https://android.googlesource.com/platform/system/vold/ , https://android.googlesource.com/platform/system/update_engine/ | init, adb, fs/tools, SELinux policy, APEX, networking, storage, updates. |
| System tools/interfaces | https://android.googlesource.com/platform/system/tools/aidl/ , https://android.googlesource.com/platform/system/tools/hidl/ , https://android.googlesource.com/platform/system/libhidl/ , https://android.googlesource.com/platform/system/libvintf/ | Interface tooling and VINTF/HIDL support. |
| Build | https://android.googlesource.com/platform/build/ , https://android.googlesource.com/platform/build/soong/ , https://android.googlesource.com/platform/build/blueprint/ , https://android.googlesource.com/platform/build/kati/ , https://android.googlesource.com/platform/build/bazel/ | Android build system, Soong, Blueprint, Kati, Bazel integration. |
| HAL / hardware | https://android.googlesource.com/platform/hardware/interfaces/ , https://android.googlesource.com/platform/hardware/libhardware/ , https://android.googlesource.com/platform/hardware/libhardware_legacy/ , https://android.googlesource.com/platform/hardware/ril/ | HAL interfaces and hardware abstraction support. |
| Apps/providers/services | https://android.googlesource.com/platform/packages/apps/ , https://android.googlesource.com/platform/packages/providers/ , https://android.googlesource.com/platform/packages/services/ , https://android.googlesource.com/platform/packages/inputmethods/ | AOSP apps, providers, system services, input methods. |
| External dependencies | https://android.googlesource.com/platform/external/ | Vendored open-source dependencies. Include the whole manifest-selected `external/*` family, not only famous libraries. |

Important `external/*` anchors include BoringSSL, Conscrypt, ICU, protobuf, Rust crates, LLVM-adjacent repos, cronet/chromium-webview where present, crosvm, avb, selinux, toybox, zlib, sqlite, mesa, and angle. Exact inclusion is manifest-specific.

## Mainline Modules

Source root:

- https://android.googlesource.com/platform/packages/modules/

Track all `packages/modules/*` projects in the selected platform manifest. Key modules include:

- `AdServices`
- `adb`
- `AppSearch`
- `Bluetooth`
- `CellBroadcastService`
- `ConfigInfrastructure`
- `Connectivity`
- `DnsResolver`
- `HealthFitness`
- `IPsec`
- `Media`
- `MediaProvider`
- `NetworkStack`
- `NeuralNetworks`
- `Nfc`
- `OnDevicePersonalization`
- `Permission`
- `RemoteKeyProvisioning`
- `Scheduling`
- `SdkExtensions`
- `StatsD`
- `Uwb`
- `Virtualization`
- `Wifi`

Related support:

| Area | URL | Notes |
|---|---|---|
| ART source | https://android.googlesource.com/platform/art/ | ART is a Mainline module but source lives at `platform/art`. |
| Conscrypt source | https://android.googlesource.com/platform/external/conscrypt/ | Conscrypt source lives under `external`. |
| APEX support | https://android.googlesource.com/platform/system/apex/ | APEX tooling/runtime support. |
| Module SDK artifacts | https://android.googlesource.com/platform/prebuilts/module_sdk/ | Interface/artifact snapshots, not primary source. |

## Kernel Source

The platform tree contains kernel prebuilts and integration hooks, not the authoritative kernel source.

| Area | URL | Notes |
|---|---|---|
| Kernel manifest | https://android.googlesource.com/kernel/manifest/ | Authoritative Android kernel checkout root. |
| Common kernel | https://android.googlesource.com/kernel/common/ | Android common/GKI kernels. |
| Kernel build | https://android.googlesource.com/kernel/build/ | Kernel build tooling. |
| Kernel configs/tests | https://android.googlesource.com/kernel/configs/ , https://android.googlesource.com/kernel/tests/ | Config and test projects when present in manifest. |

Use branch-specific manifests such as `common-android-mainline`, `common-android16-6.12`, `common-android15-6.6`, `common-android14-6.1`, monthly common branches, device branches, or pinned `manifest_$BID.xml` for exact GKI builds.

## Toolchain / Prebuilt Source Equivalents

`prebuilts/*` projects are artifacts or interface snapshots. Pair them with source equivalents where possible.

| Prebuilt area | Source-equivalent repositories | Source manifest status |
|---|---|---|
| LLVM/Clang prebuilts | https://android.googlesource.com/toolchain/llvm_android/ , https://android.googlesource.com/toolchain/llvm-project/ | Source-equivalent repos included. |
| Rust prebuilts | https://android.googlesource.com/toolchain/android_rust/ , https://android.googlesource.com/toolchain/rustc/ | Source-equivalent repos included. |
| JDK prebuilts | `platform/prebuilts/jdk/*` | Binary dependency only; excluded from the source fetch manifest. |
| Go prebuilts | https://android.googlesource.com/toolchain/go/ | Source-equivalent repo included. |
| GCC/binutils legacy prebuilts | https://android.googlesource.com/toolchain/gcc/ , https://android.googlesource.com/toolchain/binutils/ | Source-equivalent repos included. |
| NDK prebuilts | https://android.googlesource.com/platform/ndk/ plus bionic/libc headers, LLVM toolchain, sysroot/platform sources. | Source repos included; binary prebuilts excluded. |
| Kernel prebuilts | `kernel/manifest`, especially `kernel/common`, `kernel/build`, and selected device/common branches. | Source/manifest repos included; binary prebuilts excluded. |
| Android emulator prebuilts | `platform/external/qemu`, virtual device repositories, and emulator-adjacent platform repos below. | Source repos included; binary prebuilts excluded. |

When a prebuilt has no public source-equivalent repository, record it as a binary/input dependency, not source.

## SDK / NDK / Tools / Tests

| Area | URL | Notes |
|---|---|---|
| SDK | https://android.googlesource.com/platform/sdk/ | SDK source. |
| NDK | https://android.googlesource.com/platform/ndk/ | NDK source. |
| Development | https://android.googlesource.com/platform/development/ | Development tools and samples. |
| tools/base | https://android.googlesource.com/platform/tools/base/ | Android Studio / AGP shared source. |
| Metalava | https://android.googlesource.com/platform/tools/metalava/ | API tooling. |
| apksig | https://android.googlesource.com/platform/tools/apksig/ | APK signing tooling. |
| asuite | https://android.googlesource.com/platform/tools/asuite/ | Test suite tooling. |
| CTS | https://android.googlesource.com/platform/cts/ | Compatibility Test Suite. |
| VTS | https://android.googlesource.com/platform/test/vts/ | Vendor Test Suite. |
| platform_testing | https://android.googlesource.com/platform/platform_testing/ | Platform tests. |
| Tradefed | https://android.googlesource.com/platform/tools/tradefederation/ | Test harness. |

## Emulator and Virtual Device Source

| Area | URL | Notes |
|---|---|---|
| Android emulator / QEMU | https://android.googlesource.com/platform/external/qemu/ | Use emulator branches such as `emu-master-dev` where relevant. |
| legacy qemu-android | https://android.googlesource.com/platform/external/qemu-android/ | Historical/legacy split. |
| Goldfish device | https://android.googlesource.com/device/generic/goldfish/ | Emulator device configuration. |
| Cuttlefish device | https://android.googlesource.com/device/google/cuttlefish/ | Virtual Android device. |
| gfxstream | https://android.googlesource.com/platform/hardware/google/gfxstream/ | Graphics virtualization. |
| crosvm | https://android.googlesource.com/platform/external/crosvm/ | Virtualization component when manifest-selected. |
| netsim | https://android.googlesource.com/platform/tools/netsim/ | Network simulation. |
| rootcanal | https://android.googlesource.com/platform/tools/rootcanal/ | Bluetooth controller simulation. |

`prebuilts/android-emulator` and `prebuilts/qemu-kernel` are artifacts, not source substitutes.

## Explicit Exclusions

- Proprietary `vendor/` blobs.
- Pixel factory images and OTA images.
- GMS, Google Play Store, Google Play Services, and signed Google-delivered production payloads.
- Partner-private HAL/device repositories.
- Modem, GPU, camera, audio, and other firmware binaries.
- OEM closed source services and proprietary driver packages.
- `prebuilts/*` as source substitutes; include only for interface/artifact comparison unless paired with source-equivalent repositories above.

## Practical Study Order

1. Initialize `platform/manifest` at `android-latest-release` and freeze the resolved manifest.
2. Study `art`, `bionic`, `libcore`, `frameworks/base`, `frameworks/native`, `system/core`, `system/sepolicy`, and `build/soong`.
3. Study `hardware/interfaces`, `system/libhidl`, `system/libvintf`, and HAL/service boundaries.
4. Study `packages/modules/*` and APEX/module SDK boundaries.
5. Add `kernel/manifest` for kernel/GKI source.
6. Add toolchain source equivalents for prebuilts.
7. Use `mirror/manifest` to discover AOSP-hosted repositories outside the current platform checkout.
