## UNRELEASED

BREAKING CHANGES:
 * fingerprint: Report the `power` fingerprint and both `Power usage` values in milliwatts (`mW`), preserving sub-watt precision. Consumers expecting watts must convert units. [[GH-118](https://github.com/hashicorp/nomad-device-nvidia/pull/118)]

SECURITY:
 * deps: Update Nomad to drop `go-jose/v3` (CVE-2026-116585, CVE-2026-116586), update `go-jose/v4` to v4.1.9 (CVE-2026-116585) and `golang.org/x/net` to v0.62.0 (CVE-2026-97045, CVE-2026-78661) [[GH-127](https://github.com/hashicorp/nomad-device-nvidia/pull/127)]

IMPROVEMENTS:
 * build: Build for arm64 architectures [[GH-86](https://github.com/hashicorp/nomad-device-nvidia/pull/86)]
 * build: Updated Nomad to 2.0.7 [[GH-122](https://github.com/hashicorp/nomad-device-nvidia/pull/122)]
 * build: Updated to Go 1.27.0 [[GH-112](https://github.com/hashicorp/nomad-device-nvidia/pull/112)]
 * driver: Added support for GPUs with unified memory/no dedicated BAR1 memory (such as GH200s, GB10s, etc) [[GH-87](https://github.com/hashicorp/nomad-device-nvidia/pull/87)], [[GH-90](https://github.com/hashicorp/nomad-device-nvidia/pull/90)]

## 1.1.0 (August 22, 2024)

IMPROVEMENTS:
 * driver: Added support for MIG instances.
 * build: Updated to Go 1.21.6
 * deps: Upgrade protobuf library to 1.33.0 to address CVE-2024-24786
 * deps: Upgrade Nomad to 1.8.3
 * deps: Upgrade go-nvml to v0.12.4-0

## 1.0.0 (October 14, 2021)

* Initial realse of standalone Nomad Nvidia device plugin.
