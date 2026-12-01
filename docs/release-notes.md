# Release Notes

!!! note "Note From the Team"

    Hello, DMT community!

    November Release (v2.41) delivers the first stable release of RPC-Go v3, structured failure reporting across RPS and RPC-Go, certificate chain checks before activation, discovered-device adoption in Console and Sample Web UI, and a Google Cloud Secret Manager provider for RPS. Console also adds a configurable secret backend for standalone authentication.

    This release also includes a breaking change for RPC-Go users moving to v3 detailed below.

    We're working on several features for upcoming DMT releases including, enabling supported deployment architectures where customers can run Console and RPS together (a key v3 capability), bulk power state pull in MPS etc.

    As always, thanks to everyone providing feedback, testing new functionality, and contributing to the toolkit. Follow our [Sprint Board](https://github.com/orgs/device-management-toolkit/projects/10/views/2) for updates on work in progress.

    Cheers,<br>
    **The Device Management Toolkit Team**

## 🚀 What's New?

### RPC Go v3: First Stable rpc-go v3 Release

rpc-go v3.0.0 is the first stable release of the v3 track. It is a breaking change: see the [RPC-Go v3 migration guide](Reference/RPC/v3/about-v3.md#migration-guide-v2x-v3x) for the command and flag syntax, the profile/config realignment, and the new restful profile activation flow.

!!! warning "Breaking change"

    Review the guide before moving from rpc-go v2 or v3 beta builds to v3.0.0.

### RPC Go v3: TLS Tunnel Enabled by Default

The CLI now enables the TLS tunnel by default. A new `status` command runs pre and post activation checks, and `amtinfo` shows the Intel TEP status and the OEM serial number.

### RPS: Structured Failure Reporting

Activation, deactivation and maintenance tasks now report a structured failure. The state machine records the failure code and step on component results, and AMT return values are named using the wsman-messages tables. RPC Go v2 renders the structured provisioning error and maps it to an exit code.

### RPS: Certificate Chain Checks Before Activation

We have introduced stronger certificate and crypto checks before activation. RPS verifies AMT 22 DICE chains against the DCP DICE root, rejects an incompatible provisioning certificate chain before activation, and checks that the root certificate of a provisioning certificate is self-signed and has the CA flag and uses the firmware-reported crypto capability to choose settings and an ECC-384 device certificate via Node crypto. RPC-Go reports the AMT crypto capability to RPS. Activation uses `weakAlgorithmsRemoved` crypto settings.

### Console and Sample Web UI: Discovered Devices

Sample Web UI shows discovered devices in a read-only side pane, flags stale discovered pane data and shows the AMT DNS suffix. Discovered devices can be adopted through the edit dialog, backed by the new Console manage dialog and adopt eligibility for discovered devices.

### RPS: Google Cloud Secret Manager Provider

RPS adds a Google Cloud Secret Manager provider for secrets, with optional metadata on secret writes.

### Console: Configurable Secret Backend for Standalone Authentication

Console gains a configurable secret backend for standalone authentication, so administrator credentials can live in the OS keyring. It adds a CLI setup flow, validation of the setup, and first-run password rules, and it tells the UI when authentication is disabled. Console also hardens Vault address and key handling.

## 🧩 Enhancements & Improvements

### RPC Go: Device Identity Reporting

rpc-go reports the host OS, serial number and UPID to RPS, and `amtinfo` reports the OEM serial number and Intel UPID. RPS stores host OS, serial number and UPID in `deviceInfo`, and Console accepts `serialNumber` in `deviceInfo`.

### RPC Go: AMT Crypto Capabilities

rpc-go reports the AMT crypto capabilities to RPS.

### UI Toolkit Angular, UI Toolkit React and Sample Web UI: SOL Terminal Type and Character Encoding

The SOL component of UI Toolkit Angular exposes a terminal type input, UI Toolkit React supports a configurable terminal type, and Sample Web UI adds a selectable SOL character encoding.

### Sample Web UI: Hide RPE When Not Supported

The RPE (Remote Platform Erase) tab and checkbox are hidden when the device does not support it.

### MPS: CIRA Server Certificate Key Size

MPS reissues the CIRA server certificate at the configured key size, keeping the root.

### Console: Wireless Profile Limit

Console returns a 409 error when a device reaches the maximum of 8 wireless profiles.

### Go WSMAN Messages and WSMAN Messages: New Messages and Return Values

go-wsman-messages adds `UpdateUserAclEntryEx` to `AuthorizationService`. wsman-messages adds return value descriptions for AMT, IPS and CIM method codes.

### RPS and RPC Go: AMT Provisioning Improvements

Provisioning is much faster. Activation time is down about 63% and reconfiguration time is down about 94%. Fewer repeated AMT reads and reuse of verified TLS certificates (Activation: ~2% shorter, Reconfiguration: ~33% shorter). Immediate TLS streaming and no unnecessary TLS reconnects (Activation: ~60% shorter, Reconfiguration: ~61% shorter).

## 🔧 Fixes & Maintenance

- RPS recovers digest challenges across provisioning steps, and enables the redirection listener for KVM-only profiles
- RPC Go isolates TLS stream sessions and forwards ordered closure events, retains buffered TLS forwarding for older RPS versions, closes replacement tunnels and blocks failed session records, and recovers TLS writes while preserving closed session boundaries
- RPC Go v3:
    - Reports AMT certificate errors instead of falling back to HECI, keeps `amtinfo` output free of log lines, unifies `amtinfo` warning styling, and reports an unset UPID OEM ID as Not Set
    - Detects WiFi hardware on wireless-only devices and skips wired configuration on devices without a wired NIC
    - Closes idle WSMAN connections on client Close, verifies the server reply before reporting a device sync, and rotates the AMT password when a profile step gets a 401
    - Rejects requests from retired TLS sessions, returns an error when CIRA finds fewer than two policies, and sends the required settings in `configure synchostname`
- Sample Web UI fixes device status synchronization, hides edit on discovered rows, and asks to log in again when a session expires
- UI Toolkit supports selectable UTF-8 and PC-ANSI/CP437 decoding for SOL
- Console enforces the config-mode password rules in the keyring first-run prompt
- Go WSMAN Messages sends false booleans in `GeneralSettings` Put, checks the matching `_OUTPUT` return value, and skips malformed event and audit log records
- Minor dependency updates and general maintenance across toolkit components

## :material-update:{ .icon-log } Changelog

### RPS

#### [2.52.1](https://github.com/device-management-toolkit/rps/compare/v2.52.0...v2.52.1) (2026-11-30)

#### [2.52.0](https://github.com/device-management-toolkit/rps/compare/v2.51.0...v2.52.0) (2026-11-30)

Features

* **utils:** name AMT return values using wsman-messages tables ([#3038](https://github.com/device-management-toolkit/rps/issues/3038)) ([2a3f4e7](https://github.com/device-management-toolkit/rps/commit/2a3f4e770f0387b17cee80fb6af18b42ea19115d)), closes [#2999](https://github.com/device-management-toolkit/rps/issues/2999)

#### [2.51.0](https://github.com/device-management-toolkit/rps/compare/v2.50.0...v2.51.0) (2026-11-30)

Features

* **maintenance:** report structured failure for maintenance tasks ([#3032](https://github.com/device-management-toolkit/rps/issues/3032)) ([29ebcf8](https://github.com/device-management-toolkit/rps/commit/29ebcf8c0ae3717b618128e1985b57f74d3c4de2)), closes [#2999](https://github.com/device-management-toolkit/rps/issues/2999)

#### [2.50.0](https://github.com/device-management-toolkit/rps/compare/v2.49.0...v2.50.0) (2026-11-30)

Features

* **state-machine:** record failure code and step on component results ([#3031](https://github.com/device-management-toolkit/rps/issues/3031)) ([8f05c54](https://github.com/device-management-toolkit/rps/commit/8f05c54c1797a9397a434ace912e7f2c98474541)), closes [#2999](https://github.com/device-management-toolkit/rps/issues/2999)

#### [2.49.0](https://github.com/device-management-toolkit/rps/compare/v2.48.3...v2.49.0) (2026-11-28)

Features

* **activation:** report structured failure for activation and deactivation ([#3030](https://github.com/device-management-toolkit/rps/issues/3030)) ([df668c8](https://github.com/device-management-toolkit/rps/commit/df668c803743e7d42b8aa54da24f08e5ca7cdea5)), closes [#2999](https://github.com/device-management-toolkit/rps/issues/2999)

#### [2.48.3](https://github.com/device-management-toolkit/rps/compare/v2.48.2...v2.48.3) (2026-11-26)

Bug Fixes

* **activation:** recover digest challenges across provisioning steps ([#3040](https://github.com/device-management-toolkit/rps/issues/3040)) ([c2f5193](https://github.com/device-management-toolkit/rps/commit/c2f5193c05901de2ba41a73faeb01dbf012c0a2f))

#### [2.48.2](https://github.com/device-management-toolkit/rps/compare/v2.48.1...v2.48.2) (2026-11-23)

Performance Improvements

* **activation:** reuse verified TLS identity and provisioning inventory ([#3008](https://github.com/device-management-toolkit/rps/issues/3008)) ([85d857a](https://github.com/device-management-toolkit/rps/commit/85d857a20366f833d20f0d1e0004ca1cea40c06b))

#### [2.48.1](https://github.com/device-management-toolkit/rps/compare/v2.48.0...v2.48.1) (2026-11-23)

Performance Improvements

* **activation:** handle streamed TLS records and session closure ([#3039](https://github.com/device-management-toolkit/rps/issues/3039)) ([640aad5](https://github.com/device-management-toolkit/rps/commit/640aad55256a8025cb8ebae2036cd52348fec376))

#### [2.48.0](https://github.com/device-management-toolkit/rps/compare/v2.47.0...v2.48.0) (2026-11-16)

Features

* provision cert validation checks for root certificate self-signed and CA flags ([#2953](https://github.com/device-management-toolkit/rps/issues/2953)) ([fe57455](https://github.com/device-management-toolkit/rps/commit/fe5745543e369c9d36ba0b10770301b030c77bd6))

#### [2.47.0](https://github.com/device-management-toolkit/rps/compare/v2.46.0...v2.47.0) (2026-11-16)

Features

* **activation:** store host OS, serial number, and UPID in deviceInfo ([#3011](https://github.com/device-management-toolkit/rps/issues/3011)) ([173903f](https://github.com/device-management-toolkit/rps/commit/173903f65145db3858f7f3155154b6b8d052cbf2)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)

#### [2.46.0](https://github.com/device-management-toolkit/rps/compare/v2.45.0...v2.46.0) (2026-11-16)

Features

* **activation:** verify AMT 22 DICE chains against the DCP DICE root ([#3009](https://github.com/device-management-toolkit/rps/issues/3009)) ([dda5f60](https://github.com/device-management-toolkit/rps/commit/dda5f60c992ef4b9b55d8356076c90288fdef94e))

#### [2.45.0](https://github.com/device-management-toolkit/rps/compare/v2.44.0...v2.45.0) (2026-11-16)

Features

* **activation:** reject an incompatible provisioning certificate chain before activation ([#3014](https://github.com/device-management-toolkit/rps/issues/3014)) ([484266d](https://github.com/device-management-toolkit/rps/commit/484266d741b8f174c0dc13fc8d563ae7f6692efa))

#### [2.44.0](https://github.com/device-management-toolkit/rps/compare/v2.43.1...v2.44.0) (2026-11-16)

Features

* **activation:** use weakAlgorithmsRemoved crypto settings and an ECC-384 leaf via Node crypto ([#2987](https://github.com/device-management-toolkit/rps/issues/2987)) ([335f7a0](https://github.com/device-management-toolkit/rps/commit/335f7a0cf367f095a605c5a5675138512de0c602))

#### [2.43.1](https://github.com/device-management-toolkit/rps/compare/v2.43.0...v2.43.1) (2026-11-03)

Bug Fixes

* **activation:** enable redirection listener for KVM-only profiles ([#2994](https://github.com/device-management-toolkit/rps/issues/2994)) ([c65c2ae](https://github.com/device-management-toolkit/rps/commit/c65c2ae533319c55347d0354b58f295a6c1c58f6))

#### [2.43.0](https://github.com/device-management-toolkit/rps/compare/v2.42.0...v2.43.0) (2026-10-29)

Features

* **secrets:** optional metadata on secret writes ([#2992](https://github.com/device-management-toolkit/rps/issues/2992)) ([7ecbf43](https://github.com/device-management-toolkit/rps/commit/7ecbf4336a3a697196e821ed4d6f77393b183c4f)), closes [#2945](https://github.com/device-management-toolkit/rps/issues/2945)

#### [2.42.0](https://github.com/device-management-toolkit/rps/compare/v2.41.1...v2.42.0) (2026-10-27)

Features

* **secrets:** add Google Cloud Secret Manager provider ([#2947](https://github.com/device-management-toolkit/rps/issues/2947)) ([5f18f66](https://github.com/device-management-toolkit/rps/commit/5f18f66714f0cdbcd4c8c4cbb231ccb1c3f79fa0)), closes [#2945](https://github.com/device-management-toolkit/rps/issues/2945)

### MPS

#### [2.37.1](https://github.com/device-management-toolkit/mps/compare/v2.37.0...v2.37.1) (2026-11-30)

#### [2.37.0](https://github.com/device-management-toolkit/mps/compare/v2.36.1...v2.37.0) (2026-11-16)

Features

* **cira:** reissue the CIRA server certificate at the configured key size, keeping the root ([#2734](https://github.com/device-management-toolkit/mps/issues/2734)) ([6f51a29](https://github.com/device-management-toolkit/mps/commit/6f51a298778e91ede9f31072f5d06de6d5bfc4c5))

### RPC Go

#### [2.56.1](https://github.com/device-management-toolkit/rpc-go/compare/v2.56.0...v2.56.1) (2026-11-30)

#### [2.56.0](https://github.com/device-management-toolkit/rpc-go/compare/v2.55.1...v2.56.0) (2026-11-30)

Features

* **rps:** render structured provisioning error and map exit code ([#1716](https://github.com/device-management-toolkit/rpc-go/issues/1716)) ([05b7ebc](https://github.com/device-management-toolkit/rpc-go/commit/05b7ebc6854a1fcab71d00751d49c0bdb9479cb4))

#### [2.55.1](https://github.com/device-management-toolkit/rpc-go/compare/v2.55.0...v2.55.1) (2026-11-23)

Bug Fixes

* **deps:** resolve TLS stream branch check failures ([3da0823](https://github.com/device-management-toolkit/rpc-go/commit/3da0823873ba443bcd80ca23f2285e820dd6acab))
* **lms:** isolate TLS stream sessions and forward ordered closure events ([#2935](https://github.com/device-management-toolkit/rpc-go/issues/2935)) ([566d8d0](https://github.com/device-management-toolkit/rpc-go/commit/566d8d0926a475433f2704deba60718b8292924e))
* **lms:** retain buffered TLS forwarding for older RPS versions ([#2935](https://github.com/device-management-toolkit/rpc-go/issues/2935)) ([9aec874](https://github.com/device-management-toolkit/rpc-go/commit/9aec874cc6aa4302f3c7797cbc856804c82c166c))
* **rps:** close replacement tunnels and block failed session records ([#2935](https://github.com/device-management-toolkit/rpc-go/issues/2935)) ([947d5c2](https://github.com/device-management-toolkit/rpc-go/commit/947d5c2a04df0dffe51e0c1c55ec49b63ffcaed2))
* **rps:** recover TLS writes and preserve closed session boundaries ([#2935](https://github.com/device-management-toolkit/rpc-go/issues/2935)) ([e3e9cb8](https://github.com/device-management-toolkit/rpc-go/commit/e3e9cb848b8543734b71d588384fc3aa00e83efc))
* **rps:** retain closed tunnel identity for untagged TLS records ([70c2781](https://github.com/device-management-toolkit/rpc-go/commit/70c2781b2ecbe9a94fcdc00cee45989a229e73ba))

Performance Improvements

* **lms:** stream TLS tunnel bytes to RPS instead of waiting for silence ([#2935](https://github.com/device-management-toolkit/rpc-go/issues/2935)) ([2c58f5f](https://github.com/device-management-toolkit/rpc-go/commit/2c58f5f0f418edd8ff720c28c9ae452ae79491dc))

#### [2.55.0](https://github.com/device-management-toolkit/rpc-go/compare/v2.54.0...v2.55.0) (2026-11-16)

Features

* **cli:** report OEM serial number and Intel UPID in amtinfo ([#1710](https://github.com/device-management-toolkit/rpc-go/issues/1710)) ([f867361](https://github.com/device-management-toolkit/rpc-go/commit/f8673612e2b972d9d02179f23243dec6d92b9264)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)

#### [2.54.0](https://github.com/device-management-toolkit/rpc-go/compare/v2.53.0...v2.54.0) (2026-11-16)

Features

* report host OS, serial number, and UPID to RPS ([#1679](https://github.com/device-management-toolkit/rpc-go/issues/1679)) ([5e715f9](https://github.com/device-management-toolkit/rpc-go/commit/5e715f9dc276dba9f6555df0d520aee2fadd0ed9)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)

#### [2.53.0](https://github.com/device-management-toolkit/rpc-go/compare/v2.52.8...v2.53.0) (2026-11-13)

Features

* **rps:** report AMT crypto capabilities to RPS ([#1623](https://github.com/device-management-toolkit/rpc-go/issues/1623)) ([fd214c9](https://github.com/device-management-toolkit/rpc-go/commit/fd214c94a42c73fbb6e8a60c050184af10602f4f)), closes [#1615](https://github.com/device-management-toolkit/rpc-go/issues/1615)

### RPC Go v3 (Beta)

#### [3.0.0](https://github.com/device-management-toolkit/rpc-go/compare/v2.48.2...v3.0.0) (2026-11-30)

* feat!: begin 3.0 beta series ([a888af2](https://github.com/device-management-toolkit/rpc-go/commit/a888af26c2a1f98c8fa815172a34cb77fe472f8c))

Bug Fixes

* Add the support on the connection to /dev/mei1 to /dev/mei0 ([3b77c9c](https://github.com/device-management-toolkit/rpc-go/commit/3b77c9c3cc8f4df95a77b395efeebe29ffe36a6a))
* **cli:** let environment variables override config.yaml values ([#1574](https://github.com/device-management-toolkit/rpc-go/issues/1574)) ([eb4276e](https://github.com/device-management-toolkit/rpc-go/commit/eb4276e5e52f2f9afde1315fb6c341ab9697d5ad))
* close idle WSMAN connections on client Close ([#1670](https://github.com/device-management-toolkit/rpc-go/issues/1670)) ([5200bbf](https://github.com/device-management-toolkit/rpc-go/commit/5200bbf414b22855cef4dead78abbf2a81208b6c)), closes [#1581](https://github.com/device-management-toolkit/rpc-go/issues/1581)
* collect UPID and cert hashes during post-activation sync ([#1555](https://github.com/device-management-toolkit/rpc-go/issues/1555)) ([0ea20c5](https://github.com/device-management-toolkit/rpc-go/commit/0ea20c569e1e96300479d263ab05bc04c8b700af)), closes [#1549](https://github.com/device-management-toolkit/rpc-go/issues/1549)
* copilot fix ([2d4fa93](https://github.com/device-management-toolkit/rpc-go/commit/2d4fa938c8f855bf1c199e1948fdabb6dce3ce8c))
* correct handshake and channel lifecycle in local transport ([8412639](https://github.com/device-management-toolkit/rpc-go/commit/84126399f9221e423f3a317b521df3c00faf387f))
* detect WiFi hardware on wireless-only devices ([#1669](https://github.com/device-management-toolkit/rpc-go/issues/1669)) ([77dae52](https://github.com/device-management-toolkit/rpc-go/commit/77dae52530a78644fe5d032ea928956f1d09a2ad))
* dynamic activation server dns, profile, dnssuffix ([6703303](https://github.com/device-management-toolkit/rpc-go/commit/6703303b82e8298bc838274a5ea89bfeb23903a3))
* ensure bounds correctly checked for box output ([#1631](https://github.com/device-management-toolkit/rpc-go/issues/1631)) ([a000b8a](https://github.com/device-management-toolkit/rpc-go/commit/a000b8a3d6309ddf833076d754e36878ceefd75e))
* ensure no password prompt for profile activation ([e7eb579](https://github.com/device-management-toolkit/rpc-go/commit/e7eb579d2d79fb7427cfdf3937e720e45da3be07))
* ensure rps flow works with LME ([846e8d2](https://github.com/device-management-toolkit/rpc-go/commit/846e8d29fff0dc25c5acb6bcab0f5ee1e401dfa1))
* fix review comments ([20ff868](https://github.com/device-management-toolkit/rpc-go/commit/20ff868268196e26fb821b9ae8e9144a0158d038))
* fixed copilot review comments ([1356c48](https://github.com/device-management-toolkit/rpc-go/commit/1356c485c65fd45eccfa26244d62a0751143f9df))
* get change enabled no longer prevents activation ([1b66b58](https://github.com/device-management-toolkit/rpc-go/commit/1b66b588db81a48c5b9d449fea553707b87815bc))
* Instead of hardcode to /dev/mei0 update to support /dev/mei1 to /dev/mei3 ([9f85db7](https://github.com/device-management-toolkit/rpc-go/commit/9f85db7d48a05b295fcdcf279568b2367240e7e4))
* **internal:** correct orchestrator CIRA flag names for configure subprocess ([#1486](https://github.com/device-management-toolkit/rpc-go/issues/1486)) ([ec3b1af](https://github.com/device-management-toolkit/rpc-go/commit/ec3b1afa1d3365fb8151a722c67fb974ab91cacd))
* **internal:** honor firmware status on deactivate and stop-config ([#1462](https://github.com/device-management-toolkit/rpc-go/issues/1462)) ([fd064c3](https://github.com/device-management-toolkit/rpc-go/commit/fd064c3225ba71499c5500a46570e137c610e239))
* **internal:** keep amtinfo output free of log lines ([#1657](https://github.com/device-management-toolkit/rpc-go/issues/1657)) ([4a82ac8](https://github.com/device-management-toolkit/rpc-go/commit/4a82ac8ddb729268ba973c8af2f4d27a9e58a944))
* **internal:** profile orchestration robustness (subprocess model) ([#1464](https://github.com/device-management-toolkit/rpc-go/issues/1464)) ([1f8ddd2](https://github.com/device-management-toolkit/rpc-go/commit/1f8ddd29afde42b0c65b3227b9d6cb5794cd4303))
* **internal:** report an unset UPID OEM ID as Not Set ([#1718](https://github.com/device-management-toolkit/rpc-go/issues/1718)) ([1cb73f3](https://github.com/device-management-toolkit/rpc-go/commit/1cb73f373d71ab6a2da3a6eaa92f245162bb0e66)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)
* **internal:** send required settings in configure synchostname ([#1715](https://github.com/device-management-toolkit/rpc-go/issues/1715)) ([42e42be](https://github.com/device-management-toolkit/rpc-go/commit/42e42be4e4b93f3aca713b50425bb57817081989))
* **lme:** add to WaitGroup before sending CHANNEL_OPEN ([#1437](https://github.com/device-management-toolkit/rpc-go/issues/1437)) ([1fab4c8](https://github.com/device-management-toolkit/rpc-go/commit/1fab4c8e4b1ef2c596ce9101193c66560050eea5))
* **lme:** fall back to LME on TLS-enforced AMT when LMS is unavailable ([f1a87e3](https://github.com/device-management-toolkit/rpc-go/commit/f1a87e365fbfd6a0bfabb0d08fa0944ebe6a62cb))
* **lme:** make AMT 18.x LME activation reliable through TLS port switch ([7a279b9](https://github.com/device-management-toolkit/rpc-go/commit/7a279b940ec1eea00c62a8e77bdbb29de71d8c26))
* **lme:** stabilize persistent APF TLS tunnel and channel-close recovery ([379298e](https://github.com/device-management-toolkit/rpc-go/commit/379298ea722f57cf9b083c08fedd98826f062114))
* local activation/deactivation reports the correct outcome ([#1463](https://github.com/device-management-toolkit/rpc-go/issues/1463)) ([d8afbf0](https://github.com/device-management-toolkit/rpc-go/commit/d8afbf0a99ba8ba1f3802a09087e5e0a0e22ea15))
* **local:** local LMS/LME transport reliability and log noise ([#1466](https://github.com/device-management-toolkit/rpc-go/issues/1466)) ([07aa0f4](https://github.com/device-management-toolkit/rpc-go/commit/07aa0f4ee2a153dca1181e28fc78a2385aac5414))
* **local:** report AMT cert errors instead of falling back to HECI ([#1654](https://github.com/device-management-toolkit/rpc-go/issues/1654)) ([364ff4c](https://github.com/device-management-toolkit/rpc-go/commit/364ff4c7343728fdec1dc7654be1ffd0f4855eac))
* pass all passwords via environment variables ([#1474](https://github.com/device-management-toolkit/rpc-go/issues/1474)) ([da05083](https://github.com/device-management-toolkit/rpc-go/commit/da050833f25a495152ac5c0a26395e6374d5abba))
* prevent crash when MEI driver on fresh Windows 11 install is not updated ([4c92093](https://github.com/device-management-toolkit/rpc-go/commit/4c92093b1176de379bf6e0e2ebfeb0df6aafb51d))
* register device with TLS whenever AMT Remote TLS is on ([#1330](https://github.com/device-management-toolkit/rpc-go/issues/1330)) ([7771e1a](https://github.com/device-management-toolkit/rpc-go/commit/7771e1a1f4362bd8290457d7d4d3ce9155c3cde4))
* remove cleartext HTTP from localTransport.go and engine.go ([19cdbf6](https://github.com/device-management-toolkit/rpc-go/commit/19cdbf6e333068de3048b58f75fed301321fd4fd))
* remove outdated AMT password required text from userCert help ([#1207](https://github.com/device-management-toolkit/rpc-go/issues/1207)) ([dc5e25c](https://github.com/device-management-toolkit/rpc-go/commit/dc5e25c63ac0da75117d4543cbe7f8e82ba186d0)), closes [#1140](https://github.com/device-management-toolkit/rpc-go/issues/1140)
* report sync success and failure clearly ([#1622](https://github.com/device-management-toolkit/rpc-go/issues/1622)) ([3e36039](https://github.com/device-management-toolkit/rpc-go/commit/3e360396c004ab2712f3181aef29f695a60933b8)), closes [#1621](https://github.com/device-management-toolkit/rpc-go/issues/1621)
* retry AMT initialize with backoff ([#1192](https://github.com/device-management-toolkit/rpc-go/issues/1192)) ([2f535c9](https://github.com/device-management-toolkit/rpc-go/commit/2f535c938477794f3e2a4f0db1e2a0f21dadbe39))
* retry Host-Based Configuration on transient AMT firmware errors ([#1278](https://github.com/device-management-toolkit/rpc-go/issues/1278)) ([e2ff23d](https://github.com/device-management-toolkit/rpc-go/commit/e2ff23d5caba1a3688b66132f827ae3e7793456b))
* return an error when CIRA finds fewer than two policies ([#1717](https://github.com/device-management-toolkit/rpc-go/issues/1717)) ([2e3afdd](https://github.com/device-management-toolkit/rpc-go/commit/2e3afdd0031996bce5c9ee7cf2680be3adeb06e4)), closes [#1581](https://github.com/device-management-toolkit/rpc-go/issues/1581)
* rotate the AMT password when a profile step gets a 401 ([#1709](https://github.com/device-management-toolkit/rpc-go/issues/1709)) ([8a81217](https://github.com/device-management-toolkit/rpc-go/commit/8a81217cffc03fd60da65308008bbe9e7d226199)), closes [#1581](https://github.com/device-management-toolkit/rpc-go/issues/1581)
* **rps:** copilot fix, avoid immediate reset after payload+channel-close ([fbcf8e0](https://github.com/device-management-toolkit/rpc-go/commit/fbcf8e0c5417936e7e610f532499122d4a5a5773))
* **rps:** copilot fix, send APF close sentinel with bounded wait ([c369418](https://github.com/device-management-toolkit/rpc-go/commit/c36941812be795e206e1d673a9ae1366b1987a41))
* **rps:** keep LME HECI handle open between requests ([b127efe](https://github.com/device-management-toolkit/rpc-go/commit/b127efe3252c7983723ab7c69f1e7a307a3b4d5c))
* **rps:** reject requests from retired TLS sessions ([2efe5da](https://github.com/device-management-toolkit/rpc-go/commit/2efe5da9bed4bd7a94a534d1bf70d80adc8b5b24))
* shorten CLI credential warning to a single line ([#1649](https://github.com/device-management-toolkit/rpc-go/issues/1649)) ([92b2b76](https://github.com/device-management-toolkit/rpc-go/commit/92b2b7658237fefe99de3a5f7cdde7a5c846cee1))
* show concise sync results instead of full device details ([#1635](https://github.com/device-management-toolkit/rpc-go/issues/1635)) ([820666d](https://github.com/device-management-toolkit/rpc-go/commit/820666d6f8ca28e3db6c7364a323c48b8c242ce9)), closes [#1633](https://github.com/device-management-toolkit/rpc-go/issues/1633)
* show info and offer sudo when sync lacks root access ([#1601](https://github.com/device-management-toolkit/rpc-go/issues/1601)) ([a894759](https://github.com/device-management-toolkit/rpc-go/commit/a8947593c6a9b108067e2830b1aa5c2327896625))
* skip AMT password prompt for local CCM deactivation ([#1345](https://github.com/device-management-toolkit/rpc-go/issues/1345)) ([5c44be5](https://github.com/device-management-toolkit/rpc-go/commit/5c44be5ad97834583a528502db35390e2e6cac89))
* skip WiFi configuration on devices without WiFi hardware ([#1277](https://github.com/device-management-toolkit/rpc-go/issues/1277)) ([c5e7caa](https://github.com/device-management-toolkit/rpc-go/commit/c5e7caa0608e6c826d9174db1e9e8e5c2165076a))
* skip wired configuration on devices without a wired NIC ([#1675](https://github.com/device-management-toolkit/rpc-go/issues/1675)) ([3324817](https://github.com/device-management-toolkit/rpc-go/commit/3324817b7ddd6c0ebc09c5552505cf9de8f947d7))
* unify amtinfo warning styling ([#1643](https://github.com/device-management-toolkit/rpc-go/issues/1643)) ([b8d2371](https://github.com/device-management-toolkit/rpc-go/commit/b8d2371520b204d8524bc4687fef43b7ad855a47)), closes [#1638](https://github.com/device-management-toolkit/rpc-go/issues/1638)
* Update fuzz tests to avoid panic supress with recoverPanic ([32b91da](https://github.com/device-management-toolkit/rpc-go/commit/32b91da5760aeb1e531f92c9c614ad22b16e2137))
* validate rpc-go v3 C# sample shared-library workflow ([#1467](https://github.com/device-management-toolkit/rpc-go/issues/1467)) ([b3ab924](https://github.com/device-management-toolkit/rpc-go/commit/b3ab92470af1ef84e4fbd17740a912b13f2c5860))
* verify the server reply before reporting a device sync ([#1678](https://github.com/device-management-toolkit/rpc-go/issues/1678)) ([6efc968](https://github.com/device-management-toolkit/rpc-go/commit/6efc9689fc8998c344a24fa8cdb3d6b4c1c241b1)), closes [device-management-toolkit/console#1299](https://github.com/device-management-toolkit/console/issues/1299)

Features

* add cira to orchestrator ([b796a54](https://github.com/device-management-toolkit/rpc-go/commit/b796a54b585739407586935d5d09265d468c891a))
* add console device registration for local profile activation ([#1231](https://github.com/device-management-toolkit/rpc-go/issues/1231)) ([1ea6567](https://github.com/device-management-toolkit/rpc-go/commit/1ea656748a6e2bcb4232b6365d80e5426232409e))
* add device registration during activate and cleanup during deactivate ([#1204](https://github.com/device-management-toolkit/rpc-go/issues/1204)) ([d6fa414](https://github.com/device-management-toolkit/rpc-go/commit/d6fa41459748b07da409df7002cc11a52895e021))
* add discovery timestamps to deviceInfo ([#1441](https://github.com/device-management-toolkit/rpc-go/issues/1441)) ([777c380](https://github.com/device-management-toolkit/rpc-go/commit/777c3806faddc4160c61e8b75fd37ba5e7145174)), closes [#1394](https://github.com/device-management-toolkit/rpc-go/issues/1394)
* add public pkg/deactivate API ([#1583](https://github.com/device-management-toolkit/rpc-go/issues/1583)) ([ad078b9](https://github.com/device-management-toolkit/rpc-go/commit/ad078b9f2ac4fa37e7aacc80f80d7a967fa0861d))
* add public pkg/version API for version info ([d8d9667](https://github.com/device-management-toolkit/rpc-go/commit/d8d96679ea36737070b25f8af8fee8ce65e227b9))
* Add remote RPS support to configure sync-clock ([#1562](https://github.com/device-management-toolkit/rpc-go/issues/1562)) ([f8a6f5c](https://github.com/device-management-toolkit/rpc-go/commit/f8a6f5c00f2730ef7153366d5f7a6cd23252f07f)), closes [#1561](https://github.com/device-management-toolkit/rpc-go/issues/1561) [device-management-toolkit/rps#2905](https://github.com/device-management-toolkit/rps/issues/2905)
* add status command for pre and post activation checks ([#1630](https://github.com/device-management-toolkit/rpc-go/issues/1630)) ([3e8b18d](https://github.com/device-management-toolkit/rpc-go/commit/3e8b18d8b24051f4f6a5319e8dad3c33d718d5a0))
* adds lipgloss to cli output ([71ccd8c](https://github.com/device-management-toolkit/rpc-go/commit/71ccd8cb54ee23e724219792858287535ad9e81b))
* allow elevation prompt non-admin terminal ([398efb4](https://github.com/device-management-toolkit/rpc-go/commit/398efb4ee2daf85b3dbc7a49bae613828515f023))
* auto-register device on 404 and sync on activation lifecycle ([#1369](https://github.com/device-management-toolkit/rpc-go/issues/1369)) ([8909e5d](https://github.com/device-management-toolkit/rpc-go/commit/8909e5dbbba24be5872e742ffec216d90a3bcd0a))
* **cli:** add --discover and --register as aliases for amtinfo --sync ([#1448](https://github.com/device-management-toolkit/rpc-go/issues/1448)) ([e8267f3](https://github.com/device-management-toolkit/rpc-go/commit/e8267f3615d3eba5c9db6ad2b7786cd262713daf)), closes [#1406](https://github.com/device-management-toolkit/rpc-go/issues/1406)
* **cli:** enable TLS tunnel by default ([#1674](https://github.com/device-management-toolkit/rpc-go/issues/1674)) ([0c1b2a2](https://github.com/device-management-toolkit/rpc-go/commit/0c1b2a225a38ccbc6a46f4a5474e2ff97371be37)), closes [#1400](https://github.com/device-management-toolkit/rpc-go/issues/1400)
* detect LMS availability and report to console ([#1290](https://github.com/device-management-toolkit/rpc-go/issues/1290)) ([e6da61f](https://github.com/device-management-toolkit/rpc-go/commit/e6da61fc8c658b404d8682fe68ca0de2bfca15ed)), closes [#1246](https://github.com/device-management-toolkit/rpc-go/issues/1246)
* Enabled ODCA verification for rpc-go activation ([cab9e79](https://github.com/device-management-toolkit/rpc-go/commit/cab9e7979f80b4ba42425a1514148a44f8b0bb88))
* enables tls tunnel for v3 ([3fe6aac](https://github.com/device-management-toolkit/rpc-go/commit/3fe6aac00163340daf9f1b4f17984341cd2758b6))
* enhance version command with more info for debug ([04df712](https://github.com/device-management-toolkit/rpc-go/commit/04df712686e8413f397908a5f55589dd686b8330))
* expand deviceInfo with discovery fields ([#1341](https://github.com/device-management-toolkit/rpc-go/issues/1341)) ([24170fc](https://github.com/device-management-toolkit/rpc-go/commit/24170fc4e584702510280315b130a76cb0b1aa05)), closes [#1340](https://github.com/device-management-toolkit/rpc-go/issues/1340)
* Implement diag bundle command ([#1547](https://github.com/device-management-toolkit/rpc-go/issues/1547)) ([8b1f5ff](https://github.com/device-management-toolkit/rpc-go/commit/8b1f5ffd7a06851be676ffe7c51a73b3a70a9b0b)), closes [#1544](https://github.com/device-management-toolkit/rpc-go/issues/1544)
* include discovered flag in device sync payloads ([#1397](https://github.com/device-management-toolkit/rpc-go/issues/1397)) ([cf35329](https://github.com/device-management-toolkit/rpc-go/commit/cf353295882a0483ee6eecbce1957e4e38c8655e))
* include isElevated and heciAvailable in device sync payload ([#1614](https://github.com/device-management-toolkit/rpc-go/issues/1614)) ([8b5f38a](https://github.com/device-management-toolkit/rpc-go/commit/8b5f38a2d5486e67da6adf2125347cbbe2246e31)), closes [#1613](https://github.com/device-management-toolkit/rpc-go/issues/1613)
* **internal:** forward tenant header and fix deactivation sync ([#1533](https://github.com/device-management-toolkit/rpc-go/issues/1533)) ([8daa112](https://github.com/device-management-toolkit/rpc-go/commit/8daa112c0992ba6cff2377f5214c83a6d94788da))
* **internal:** include OEM serial number in amtinfo ([#1681](https://github.com/device-management-toolkit/rpc-go/issues/1681)) ([bc47a52](https://github.com/device-management-toolkit/rpc-go/commit/bc47a529a453b8c1dfd667112b99991f60506867)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)
* **internal:** show Intel TEP status in amtinfo ([#1661](https://github.com/device-management-toolkit/rpc-go/issues/1661)) ([d15af0e](https://github.com/device-management-toolkit/rpc-go/commit/d15af0e57027c9d0377318dee204dff3c82784f8))
* return not supported error when running cira diag cmd on unsupported platform ([4340900](https://github.com/device-management-toolkit/rpc-go/commit/4340900fd8522fc717258ca3dda2ba6fdf505db6)), closes [#1183](https://github.com/device-management-toolkit/rpc-go/issues/1183)
* **rps:** report AMT crypto capabilities to RPS ([#1615](https://github.com/device-management-toolkit/rpc-go/issues/1615)) ([14b3cbc](https://github.com/device-management-toolkit/rpc-go/commit/14b3cbcc9d3d227abeb6a5123e1117a2fa322496))
* send additional device export fields as required for device export ([#1529](https://github.com/device-management-toolkit/rpc-go/issues/1529)) ([752595b](https://github.com/device-management-toolkit/rpc-go/commit/752595b1a2a5a0cd472baa32dcdfbd9ded154035)), closes [#1513](https://github.com/device-management-toolkit/rpc-go/issues/1513)
* show proxy configuration in amtinfo ([#1261](https://github.com/device-management-toolkit/rpc-go/issues/1261)) ([4889234](https://github.com/device-management-toolkit/rpc-go/commit/488923439343f1e551021b5db3105f145d73c631)), closes [#1245](https://github.com/device-management-toolkit/rpc-go/issues/1245)
* SMBIOS UUID fallback for non-vPro device sync ([#1356](https://github.com/device-management-toolkit/rpc-go/issues/1356)) ([7f692f7](https://github.com/device-management-toolkit/rpc-go/commit/7f692f74f8ee6777918611baeb596c067f801848)), closes [#1355](https://github.com/device-management-toolkit/rpc-go/issues/1355)
* **utils:** support non-AMT device discovery on macOS ([#1585](https://github.com/device-management-toolkit/rpc-go/issues/1585)) ([01362c2](https://github.com/device-management-toolkit/rpc-go/commit/01362c2008eca284f7232c467bdca98f57a237cf)), closes [#1355](https://github.com/device-management-toolkit/rpc-go/issues/1355)
* warn when credentials are passed via CLI flags for remaining flags ([#1543](https://github.com/device-management-toolkit/rpc-go/issues/1543)) ([7303adf](https://github.com/device-management-toolkit/rpc-go/commit/7303adff4700435a97df4c9467deb2875c324b39))
* warn when credentials passed via CLI flags ([#1472](https://github.com/device-management-toolkit/rpc-go/issues/1472)) ([9f373ea](https://github.com/device-management-toolkit/rpc-go/commit/9f373eab183cce39c79817167c89f1911697eec4))

Performance Improvements

* **lms:** port session-aware TLS streaming to RPC 3.x ([28d6d3e](https://github.com/device-management-toolkit/rpc-go/commit/28d6d3e0ecb57d5a3fee117814b0a595add7a362))

BREAKING CHANGES

* see the [RPC-Go v3 migration guide](Reference/RPC/v3/about-v3.md#migration-guide-v2x-v3x) for the command and flag syntax, profile/config realignment, and the new restful profile activation flow.

#### [3.0.0-beta.89](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.88...v3.0.0-beta.89) (2026-11-30)

Bug Fixes

* **internal:** send required settings in configure synchostname ([#1715](https://github.com/device-management-toolkit/rpc-go/issues/1715)) ([42e42be](https://github.com/device-management-toolkit/rpc-go/commit/42e42be4e4b93f3aca713b50425bb57817081989))

#### [3.0.0-beta.88](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.87...v3.0.0-beta.88) (2026-11-30)

Bug Fixes

* return an error when CIRA finds fewer than two policies ([#1717](https://github.com/device-management-toolkit/rpc-go/issues/1717)) ([2e3afdd](https://github.com/device-management-toolkit/rpc-go/commit/2e3afdd0031996bce5c9ee7cf2680be3adeb06e4)), closes [#1581](https://github.com/device-management-toolkit/rpc-go/issues/1581)

#### [3.0.0-beta.87](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.86...v3.0.0-beta.87) (2026-11-25)

Bug Fixes

* **rps:** reject requests from retired TLS sessions ([2efe5da](https://github.com/device-management-toolkit/rpc-go/commit/2efe5da9bed4bd7a94a534d1bf70d80adc8b5b24))

Performance Improvements

* **lms:** port session-aware TLS streaming to RPC 3.x ([28d6d3e](https://github.com/device-management-toolkit/rpc-go/commit/28d6d3e0ecb57d5a3fee117814b0a595add7a362))

#### [3.0.0-beta.86](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.85...v3.0.0-beta.86) (2026-11-17)

Bug Fixes

* skip wired configuration on devices without a wired NIC ([#1675](https://github.com/device-management-toolkit/rpc-go/issues/1675)) ([3324817](https://github.com/device-management-toolkit/rpc-go/commit/3324817b7ddd6c0ebc09c5552505cf9de8f947d7))

#### [3.0.0-beta.85](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.84...v3.0.0-beta.85) (2026-11-17)

Features

* **cli:** enable TLS tunnel by default ([#1674](https://github.com/device-management-toolkit/rpc-go/issues/1674)) ([0c1b2a2](https://github.com/device-management-toolkit/rpc-go/commit/0c1b2a225a38ccbc6a46f4a5474e2ff97371be37)), closes [#1400](https://github.com/device-management-toolkit/rpc-go/issues/1400)

#### [3.0.0-beta.84](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.83...v3.0.0-beta.84) (2026-11-16)

Bug Fixes

* **internal:** report an unset UPID OEM ID as Not Set ([#1718](https://github.com/device-management-toolkit/rpc-go/issues/1718)) ([1cb73f3](https://github.com/device-management-toolkit/rpc-go/commit/1cb73f373d71ab6a2da3a6eaa92f245162bb0e66)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)

#### [3.0.0-beta.83](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.82...v3.0.0-beta.83) (2026-11-16)

Features

* **internal:** include OEM serial number in amtinfo ([#1681](https://github.com/device-management-toolkit/rpc-go/issues/1681)) ([bc47a52](https://github.com/device-management-toolkit/rpc-go/commit/bc47a529a453b8c1dfd667112b99991f60506867)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)

#### [3.0.0-beta.82](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.81...v3.0.0-beta.82) (2026-11-16)

Bug Fixes

* rotate the AMT password when a profile step gets a 401 ([#1709](https://github.com/device-management-toolkit/rpc-go/issues/1709)) ([8a81217](https://github.com/device-management-toolkit/rpc-go/commit/8a81217cffc03fd60da65308008bbe9e7d226199)), closes [#1581](https://github.com/device-management-toolkit/rpc-go/issues/1581)

#### [3.0.0-beta.81](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.80...v3.0.0-beta.81) (2026-11-09)

Bug Fixes

* verify the server reply before reporting a device sync ([#1678](https://github.com/device-management-toolkit/rpc-go/issues/1678)) ([6efc968](https://github.com/device-management-toolkit/rpc-go/commit/6efc9689fc8998c344a24fa8cdb3d6b4c1c241b1)), closes [device-management-toolkit/console#1299](https://github.com/device-management-toolkit/console/issues/1299)

#### [3.0.0-beta.80](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.79...v3.0.0-beta.80) (2026-11-05)

Features

* add status command for pre and post activation checks ([#1630](https://github.com/device-management-toolkit/rpc-go/issues/1630)) ([3e8b18d](https://github.com/device-management-toolkit/rpc-go/commit/3e8b18d8b24051f4f6a5319e8dad3c33d718d5a0))

#### [3.0.0-beta.79](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.78...v3.0.0-beta.79) (2026-11-04)

Bug Fixes

* close idle WSMAN connections on client Close ([#1670](https://github.com/device-management-toolkit/rpc-go/issues/1670)) ([5200bbf](https://github.com/device-management-toolkit/rpc-go/commit/5200bbf414b22855cef4dead78abbf2a81208b6c)), closes [#1581](https://github.com/device-management-toolkit/rpc-go/issues/1581)

#### [3.0.0-beta.78](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.77...v3.0.0-beta.78) (2026-11-04)

Bug Fixes

* detect WiFi hardware on wireless-only devices ([#1669](https://github.com/device-management-toolkit/rpc-go/issues/1669)) ([77dae52](https://github.com/device-management-toolkit/rpc-go/commit/77dae52530a78644fe5d032ea928956f1d09a2ad))

#### [3.0.0-beta.77](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.76...v3.0.0-beta.77) (2026-11-02)

Bug Fixes

* unify amtinfo warning styling ([#1643](https://github.com/device-management-toolkit/rpc-go/issues/1643)) ([b8d2371](https://github.com/device-management-toolkit/rpc-go/commit/b8d2371520b204d8524bc4687fef43b7ad855a47)), closes [#1638](https://github.com/device-management-toolkit/rpc-go/issues/1638)

#### [3.0.0-beta.76](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.75...v3.0.0-beta.76) (2026-10-27)

Features

* **internal:** show Intel TEP status in amtinfo ([#1661](https://github.com/device-management-toolkit/rpc-go/issues/1661)) ([d15af0e](https://github.com/device-management-toolkit/rpc-go/commit/d15af0e57027c9d0377318dee204dff3c82784f8))

#### [3.0.0-beta.75](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.74...v3.0.0-beta.75) (2026-10-26)

Bug Fixes

* **internal:** keep amtinfo output free of log lines ([#1657](https://github.com/device-management-toolkit/rpc-go/issues/1657)) ([4a82ac8](https://github.com/device-management-toolkit/rpc-go/commit/4a82ac8ddb729268ba973c8af2f4d27a9e58a944))

#### [3.0.0-beta.74](https://github.com/device-management-toolkit/rpc-go/compare/v3.0.0-beta.73...v3.0.0-beta.74) (2026-10-26)

Bug Fixes

* **local:** report AMT cert errors instead of falling back to HECI ([#1654](https://github.com/device-management-toolkit/rpc-go/issues/1654)) ([364ff4c](https://github.com/device-management-toolkit/rpc-go/commit/364ff4c7343728fdec1dc7654be1ffd0f4855eac))

### Sample Web UI

#### [4.7.2](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.7.1...v4.7.2) (2026-11-30)

#### [4.7.1](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.7.0...v4.7.1) (2026-11-26)

Bug Fixes

* device status synchronization ([#3692](https://github.com/device-management-toolkit/sample-web-ui/issues/3692)) ([b83e73d](https://github.com/device-management-toolkit/sample-web-ui/commit/b83e73d02a18bc545b661ce3ca55cdb2e397c2d1))

#### [4.7.0](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.6.0...v4.7.0) (2026-11-23)

Features

* **devices:** flag stale discovered pane data and show AMT DNS suffix ([#3701](https://github.com/device-management-toolkit/sample-web-ui/issues/3701)) ([fa5f06e](https://github.com/device-management-toolkit/sample-web-ui/commit/fa5f06ef55b46f1307e310856ff8b367a65410c5))

#### [4.6.0](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.5.1...v4.6.0) (2026-11-20)

Features

* **devices:** add selectable SOL character encoding ([#3699](https://github.com/device-management-toolkit/sample-web-ui/issues/3699)) ([4b919a7](https://github.com/device-management-toolkit/sample-web-ui/commit/4b919a7975f47ba2a1ba9cdc38479aee1ffbdaf5))

#### [4.5.1](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.5.0...v4.5.1) (2026-11-20)

Bug Fixes

* **devices:** hide edit on discovered rows ([#3712](https://github.com/device-management-toolkit/sample-web-ui/issues/3712)) ([659e91b](https://github.com/device-management-toolkit/sample-web-ui/commit/659e91b46eb542313c4b72b65ab922ec6db1cd4d)), closes [device-management-toolkit/console#1378](https://github.com/device-management-toolkit/console/issues/1378)

#### [4.5.0](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.4.0...v4.5.0) (2026-11-19)

Features

* **devices:** adopt discovered devices through the edit dialog ([#3702](https://github.com/device-management-toolkit/sample-web-ui/issues/3702)) ([8d1256d](https://github.com/device-management-toolkit/sample-web-ui/commit/8d1256db2966a930c9922f2b0a56848974383ec9)), closes [device-management-toolkit/console#1378](https://github.com/device-management-toolkit/console/issues/1378)

#### [4.4.0](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.3.1...v4.4.0) (2026-11-06)

Features

* hide RPE tab and checkbox when not supported by the device ([#3687](https://github.com/device-management-toolkit/sample-web-ui/issues/3687)) ([6a249f5](https://github.com/device-management-toolkit/sample-web-ui/commit/6a249f567c7db47c1d8dc489f8aa9b8e98afe31e))

#### [4.3.1](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.3.0...v4.3.1) (2026-11-04)

Bug Fixes

* **login:** ask to log in again when a session expires ([#3686](https://github.com/device-management-toolkit/sample-web-ui/issues/3686)) ([64e887a](https://github.com/device-management-toolkit/sample-web-ui/commit/64e887a09b726ffbb56c9cdd023fe4a9224662d2)), closes [device-management-toolkit/console#993](https://github.com/device-management-toolkit/console/issues/993)

#### [4.3.0](https://github.com/device-management-toolkit/sample-web-ui/compare/v4.2.1...v4.3.0) (2026-11-04)

Features

* **devices:** show discovered devices in a read-only side pane ([#3670](https://github.com/device-management-toolkit/sample-web-ui/issues/3670)) ([d37499e](https://github.com/device-management-toolkit/sample-web-ui/commit/d37499e164dfef5458655e276db89f250fd58960)), closes [#3612](https://github.com/device-management-toolkit/sample-web-ui/issues/3612)

### UI Toolkit

#### [3.3.24](https://github.com/device-management-toolkit/ui-toolkit/compare/v3.3.23...v3.3.24) (2026-11-29)

#### [3.3.23](https://github.com/device-management-toolkit/ui-toolkit/compare/v3.3.22...v3.3.23) (2026-11-13)

Bug Fixes

* support selectable UTF-8 and PC-ANSI/CP437 decoding for SOL ([#1913](https://github.com/device-management-toolkit/ui-toolkit/issues/1913)) ([6136360](https://github.com/device-management-toolkit/ui-toolkit/commit/6136360d98575e2c9ecabed18aae678317e6433b))

### UI Toolkit Angular

#### [12.1.1](https://github.com/device-management-toolkit/ui-toolkit-angular/compare/v12.1.0...v12.1.1) (2026-11-29)

#### [12.1.0](https://github.com/device-management-toolkit/ui-toolkit-angular/compare/v12.0.1...v12.1.0) (2026-11-20)

Features

* **sol:** expose terminal type input ([#2716](https://github.com/device-management-toolkit/ui-toolkit-angular/issues/2716)) ([1415b1d](https://github.com/device-management-toolkit/ui-toolkit-angular/commit/1415b1dc81b19def04bb619c8f751c9d4bf69243))

### UI Toolkit React

#### [5.1.1](https://github.com/device-management-toolkit/ui-toolkit-react/compare/v5.1.0...v5.1.1) (2026-11-30)

#### [5.1.0](https://github.com/device-management-toolkit/ui-toolkit-react/compare/v5.0.10...v5.1.0) (2026-11-20)

Features

* **sol:** support configurable terminal type ([#2314](https://github.com/device-management-toolkit/ui-toolkit-react/issues/2314)) ([46b9b3e](https://github.com/device-management-toolkit/ui-toolkit-react/commit/46b9b3e1ef07aca7ecb24e3bcb6f198615f44ac2))

### Console

#### [1.52.1](https://github.com/device-management-toolkit/console/compare/v1.52.0...v1.52.1) (2026-11-30)

Bug Fixes

* **auth:** enforce config-mode password rules in keyring first-run prompt ([#1431](https://github.com/device-management-toolkit/console/issues/1431)) ([5748beb](https://github.com/device-management-toolkit/console/commit/5748beb2b2600b13705705784872f91d8a7fb31f))

#### [1.52.0](https://github.com/device-management-toolkit/console/compare/v1.51.0...v1.52.0) (2026-11-23)

Features

* **auth:** validate CLI keyring credential setup ([#1363](https://github.com/device-management-toolkit/console/issues/1363)) ([83d312b](https://github.com/device-management-toolkit/console/commit/83d312b6e27a04b59889b07e059b0e79a37f5dfa)), closes [#1355](https://github.com/device-management-toolkit/console/issues/1355)

#### [1.51.0](https://github.com/device-management-toolkit/console/compare/v1.50.0...v1.51.0) (2026-11-23)

Features

* **auth:** add configurable secret backend for standalone authentication ([#1361](https://github.com/device-management-toolkit/console/issues/1361)) ([04e4b62](https://github.com/device-management-toolkit/console/commit/04e4b6288c9c1fbf45a851e2dd0bb7a884e66603)), closes [#1353](https://github.com/device-management-toolkit/console/issues/1353)

#### [1.50.0](https://github.com/device-management-toolkit/console/compare/v1.49.0...v1.50.0) (2026-11-20)

Features

* **devices:** add manage dialog and adopt eligibility for discovered devices ([#1405](https://github.com/device-management-toolkit/console/issues/1405)) ([d4021e8](https://github.com/device-management-toolkit/console/commit/d4021e80aa35b78dde34ad8733aa804e328f949a))

#### [1.49.0](https://github.com/device-management-toolkit/console/compare/v1.48.0...v1.49.0) (2026-11-19)

Features

* **ui:** tell the UI when auth is disabled ([#1325](https://github.com/device-management-toolkit/console/issues/1325)) ([6a65917](https://github.com/device-management-toolkit/console/commit/6a65917d7ecc592b0f842df99604cce5e66a11bc))

#### [1.48.0](https://github.com/device-management-toolkit/console/compare/v1.47.0...v1.48.0) (2026-11-16)

Features

* **api:** accept serialNumber in deviceInfo ([#1409](https://github.com/device-management-toolkit/console/issues/1409)) ([ba1d92d](https://github.com/device-management-toolkit/console/commit/ba1d92dff0f1897910d1dbaebb22ab31881b7d66)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)

#### [1.47.0](https://github.com/device-management-toolkit/console/compare/v1.46.2...v1.47.0) (2026-10-27)

Features

* return a 409 error when a device reaches max 8 wireless profiles ([#1326](https://github.com/device-management-toolkit/console/issues/1326)) ([36ac246](https://github.com/device-management-toolkit/console/commit/36ac2469afbff417517e1f2a61303588afa859e4))

### Go WSMAN Messages

#### [2.51.3](https://github.com/device-management-toolkit/go-wsman-messages/compare/v2.51.2...v2.51.3) (2026-11-29)

#### [2.51.2](https://github.com/device-management-toolkit/go-wsman-messages/compare/v2.51.1...v2.51.2) (2026-11-17)

Bug Fixes

* **amt:** skip malformed event and audit log records ([#834](https://github.com/device-management-toolkit/go-wsman-messages/issues/834)) ([5f0c6a2](https://github.com/device-management-toolkit/go-wsman-messages/commit/5f0c6a22796d9f3ad9d36c5a14999b4ef8b68f61)), closes [#829](https://github.com/device-management-toolkit/go-wsman-messages/issues/829) [#830](https://github.com/device-management-toolkit/go-wsman-messages/issues/830)

#### [2.51.1](https://github.com/device-management-toolkit/go-wsman-messages/compare/v2.51.0...v2.51.1) (2026-11-17)

Bug Fixes

* **amt:** check the matching _OUTPUT return value ([#833](https://github.com/device-management-toolkit/go-wsman-messages/issues/833)) ([e10241c](https://github.com/device-management-toolkit/go-wsman-messages/commit/e10241c4f726d32902d9eb00dfed0d7c774a3cd1)), closes [#828](https://github.com/device-management-toolkit/go-wsman-messages/issues/828)

#### [2.51.0](https://github.com/device-management-toolkit/go-wsman-messages/compare/v2.50.6...v2.51.0) (2026-11-17)

Features

* **amt:** add UpdateUserAclEntryEx to AuthorizationService ([#832](https://github.com/device-management-toolkit/go-wsman-messages/issues/832)) ([c9ffa4e](https://github.com/device-management-toolkit/go-wsman-messages/commit/c9ffa4e53ba85c206d75748f864838623f197ea8)), closes [#827](https://github.com/device-management-toolkit/go-wsman-messages/issues/827)

#### [2.50.6](https://github.com/device-management-toolkit/go-wsman-messages/compare/v2.50.5...v2.50.6) (2026-11-16)

Bug Fixes

* **amt:** send false booleans in GeneralSettings Put ([#831](https://github.com/device-management-toolkit/go-wsman-messages/issues/831)) ([e2bec87](https://github.com/device-management-toolkit/go-wsman-messages/commit/e2bec87da7db99ca276089ad8775a59ebba2c2f3)), closes [#826](https://github.com/device-management-toolkit/go-wsman-messages/issues/826)

### WSMAN Messages

#### [6.4.1](https://github.com/device-management-toolkit/wsman-messages/compare/v6.4.0...v6.4.1) (2026-11-29)

#### [6.4.0](https://github.com/device-management-toolkit/wsman-messages/compare/v6.3.1...v6.4.0) (2026-11-19)

Features

* add return value descriptions for AMT, IPS and CIM method codes ([#1468](https://github.com/device-management-toolkit/wsman-messages/issues/1468)) ([e2402d4](https://github.com/device-management-toolkit/wsman-messages/commit/e2402d49c86885c7ea274741af5175141cde11fd))

### MPS Router

#### [2.5.17](https://github.com/device-management-toolkit/mps-router/compare/v2.5.16...v2.5.17) (2026-11-29)
