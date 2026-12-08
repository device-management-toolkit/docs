# Release Notes

!!! note "Note From the Team"

    Hello, DMT community!

    November Release (v2.41) adds opt-in support for Intel® AMT 22 devices and delivers the first stable release of RPC-Go v3. It also brings structured failure reporting in RPS, much faster provisioning, discovered-device adoption in Console and Sample Web UI, a Google Cloud Secret Manager provider for RPS, and OS keyring storage for Console administrator credentials. MPS also adds bulk power state retrieval, through an opt-in device power state cache, so you can read the power state of many devices without a separate call for each device.

    This release also includes a breaking change for RPC-Go users moving to v3 detailed below.

    Looking ahead, we are working on supported deployment architectures where customers can run Console and RPS together (a key v3 capability)

    **Thank you, DMT community!** This month, contributors from outside the core team helped make the toolkit more reliable.

    - [@Srv-02](https://github.com/Srv-02) delivered five merged fixes and features to go-wsman-messages and filed seven well-documented issues, covering boolean settings in Put, user ACL updates, error handling after AMT commands, and malformed or truncated log records.
    - [@michaelmadell](https://github.com/michaelmadell) fixed KVM mouse positioning in UI Toolkit, so the remote cursor lands in the right place in fullscreen, with scaled or letterboxed video, and when the page is scrolled.
    - [@ZivHartal](https://github.com/ZivHartal) tested a fix on real hardware and reported a follow-up CIRA issue, with logs attached.

    Your time, careful testing and quality reports are what make this project better. Thank you!

    As always, thanks to everyone providing feedback, testing new functionality, and contributing to the toolkit. Follow our [Sprint Board](https://github.com/orgs/device-management-toolkit/projects/10/views/2) for updates on work in progress.

    Cheers,<br>
    **The Device Management Toolkit Team**

## 🚀 What's New?

### RPS, MPS and RPC-Go: Intel® AMT 22 Support (Opt-In)

The toolkit can now onboard Intel® AMT 22 (Nova Lake) devices. AMT 22 firmware no longer accepts weak algorithms: SHA-256, RSA 2048-bit keys, ECC-256 and AES-128 can't be used for TLS. AMT 22 support is opt-in. With default settings, existing deployments and AMT 11-21 devices behave as before.

- **RPS** uses the crypto capability reported by RPC-Go to choose key types, digests and certificate sizes, including an ECC-384 device certificate. For hardened devices it verifies AMT 22 DICE chains against the DCP DICE root. It also rejects an incompatible provisioning certificate chain before anything is sent to the device, and names the certificate that failed. Devices that don't report the hardening are unaffected.
- **MPS** can serve a larger CIRA leaf certificate (`mps_cert_key_size`: 2048, 3072 or 4096; the default stays 2048).
- **RPC-Go** reports the firmware crypto capability to RPS (v2.53.0+ and v3.0.0-beta.64+).

!!! note "Onboarding AMT 22 devices"

    1. Upgrade RPC-Go before, or together with, RPS.
    2. Use a SHA-384 provisioning certificate (RSA 3072-bit or larger) for ACM.
    3. Serve a 4096-bit RSA MPS leaf certificate signed with SHA-384:
        - **Fresh deployments:** Set `mps_cert_key_size: 4096` before the first start.
        - **Existing deployments (customer-managed certificates):** Keep `mps_cert_reissue_enabled: false`. Follow your existing certificate management process (for example, OpenSSL or your internal PKI) to issue a 4096-bit leaf signed with SHA-384 (SHA-256 is not supported on AMT 22 and later platforms) using your existing root, update the leaf certificate and key in Vault (`MPSCerts`) or in your configured certificate files (when `generate_certificates: false`), and restart MPS to load it.
        - **Existing deployments (MPS-generated certificates):** Set `mps_cert_key_size: 4096` and `mps_cert_reissue_enabled: true`, restart MPS to rotate the leaf under the existing root, and then set `mps_cert_reissue_enabled: false`.

    In the upcoming MPS v3 release, `mps_cert_key_size` will default to `4096`.

    If only the RPS or the MPS side is done, the device activates but never connects to MPS. See [AMT 22 Support and Mixed Fleets](Deployment/amt22Support.md) and [MPS Certificate Key Size](Deployment/amt22Support.md#mps-certificate-key-size).

!!! warning "Disclaimer: `mps_cert_reissue_enabled: true` rotates and overwrites the stored leaf certificate"

    Enabling `mps_cert_reissue_enabled: true` causes MPS to automatically generate a new leaf certificate and overwrite the stored leaf certificate and key in Vault at startup whenever the stored leaf key size differs from `mps_cert_key_size` (up or down). **Do not enable this setting if you generate or manage your own certificates.** Update the certificate in Vault through your own process and restart MPS instead.

### RPC Go: AMT Crypto Capabilities

rpc-go reports the AMT crypto capabilities to RPS.

### RPC-Go v3.0.0: First Stable Release

RPC-Go v3.0.0 is the first stable release of the v3 line. It introduces the RESTful profile activation flow with Console, explicit `--long`/`-short` flag syntax, a clear split between application configuration (`config.yaml`) and provisioning profiles (`--profile`), and profile steps that now run in-process instead of re-invoking the binary for each step.

See [About RPC-Go v3](Reference/RPC/v3/about-v3.md#migration-guide-v2x-v3x) for the migration guide and [RPC-Go v3 Commands](Reference/RPC/v3/commands.md) for the full CLI reference.

!!! warning "Breaking change - check your image tags and download links"

    - The `latest` Docker tag for RPC-Go and GitHub's "Latest release" now point to **v3.0.0**. RPC-Go v2 images are published under the `v2` tag. If you pull `latest` and are not ready for v3, switch to `v2` or pin an exact version.
    - RPC-Go v2 continues to receive maintenance releases. The cloud deployment bundle for this release still ships RPC-Go **v2.56.1**.
    - Review the migration guide before moving from RPC-Go v2 or a v3 beta build to v3.0.0.

### RPC-Go v3: TLS Tunnel by Default, Health Checker and TEP Status

- **TLS tunnel by default:** Remote activation now tunnels TLS end-to-end between RPS and the device by default. Use `--tls-tunnel=false` to opt out.
- **Health Checker:** The new `status` command (aliases `health` and `doctor`) checks provisioning readiness before activation and manageability after activation. See [Health Checker](Reference/RPC/v3/commandsHealthChecker.md).

    ```console
    sudo rpc status
    ```

- **`amtinfo`:** Now shows the Intel TEP status and the OEM serial number.

### RPS: Structured Failure Reporting

Activation, deactivation and maintenance tasks in RPS now report structured failures. Each failed component result records a failure code from the new provisioning error catalog, the step that failed, and the AMT return value, next to the existing `Details` text. AMT return values are named using the `wsman-messages` return value tables.

RPC-Go v2 (v2.56.0 and later) renders the structured provisioning error and maps it to an exit code. RPC-Go v3.0.0 does not include this yet.

### Console and Sample Web UI: Discovered Devices

Sample Web UI shows discovered devices in a read-only side pane, flags stale discovered pane data and shows the AMT DNS suffix. Discovered devices can be adopted through the edit dialog, backed by the new Console manage dialog and adopt eligibility for discovered devices.

### RPS: Google Cloud Secret Manager Provider

RPS can now use Google Cloud Secret Manager instead of Vault as its secret store. Set `RPS_SECRETS_PROVIDER=gcpsm`; RPS authenticates with Application Default Credentials.

| Setting | Required | Description |
| :-- | :-- | :-- |
| `gcpsm_project`{ .nowrap } | Yes | Google Cloud project that holds the RPS secrets. |
| `gcpsm_location`{ .nowrap } | No | Region for user-managed replication. If unset, Secret Manager uses automatic replication. |
| `gcpsm_secret_prefix`{ .nowrap } | No | Prefix for RPS secret IDs (default `rps-store-`). When several deployments share a project, give each a prefix that isn't a prefix of another, and restrict the service account to its prefix with an IAM condition. |

RPS also stores the device hostname as metadata on device secrets: a `hostname` label in Secret Manager, or KV v2 custom metadata in Vault. Operators can then find a device's credentials by hostname without MPS.

!!! note "Note"
    The Secret Manager provider is available in RPS only; MPS continues to use Vault. To write hostname metadata to Vault, the RPS token needs the `patch` capability on the KV v2 metadata path (Vault 1.9 or later). Without it, RPS logs a warning and the secret write still succeeds.

### Console: Configurable Secret Backend for Standalone Authentication

Console adds a configurable secret backend for standalone authentication. Set `AUTH_SECRET_BACKEND=keyring` (`auth.secretBackend`) to store the administrator username and a salted password hash in the OS credential store instead of `config.yml`. The default, `config`, keeps the existing behavior. Console also validates the CLI keyring setup, enforces first-run password rules, and tells the UI when authentication is disabled. See [Admin Credential Storage](Reference/Console/configuration.md#admin-credential-storage).

!!! note "Keyring mode needs an interactive first run"

    The first start in keyring mode prompts for credentials, so it does not work in a headless or unattended first run. Use `AUTH_SECRET_BACKEND=config` for unattended deployments.

### MPS: Bulk Power State Retrieval (Opt-In Device Power State Cache)

MPS v2.38.0 adds bulk power state retrieval. Until now, getting the power state of many devices took a separate API call for each device. With the new device power state cache, MPS stores each device's power state in the database, keeps it up to date from CIRA keepalives and after power actions, and returns `powerState`, `osPowerSavingState` and `powerStateUpdatedAt` for every device in the device list response. A cached value is refreshed on a keepalive once it is older than 300 seconds by default (`power_state_refresh_interval`).

The cache is **off by default**. When it is off, MPS does not read the new columns and returns these three fields as `null`.

To turn it on, set `power_state_cache_enabled` (`MPS_POWER_STATE_CACHE_ENABLED=true`, or `mps.powerStateCacheEnabled: true` in Helm). MPS reads the flag at startup, so restart MPS after changing it.

The cloud deployment bundle includes the supporting changes:

- Three new nullable `devices` columns (`powerstate`, `ospowersavingstate` and `powerstateupdatedat`) in `initMPS.sql` and the embedded Azure init SQL, so a fresh install is ready for the cache.
- `MPS_POWER_STATE_CACHE_ENABLED=false` in `.env.template`, and the `mps.powerStateCacheEnabled` Helm value (default `false`).

!!! note "Existing databases need a migration"

    The deployment changes only apply to new installs. Existing PostgreSQL databases need the three columns added with an `ALTER TABLE` migration before you turn the cache on. No action is needed while the cache stays off. Run the steps in [Upgrade to 2.41 (Nov 26) from 2.28 (Sep 25) or later](Deployment/upgradeVersion.md#upgrade-to-241-nov-26-from-228-sep-25-or-later), then see [Device power-state cache](Reference/MPS/configuration.md#device-power-state-cache) to enable it. The Azure template has no parameter for the flag, so the cache stays off there.

## 🧩 Enhancements & Improvements

### RPC-Go v2: Device Identity Reporting

RPC-Go v2 (v2.54.0 and later) reports the host OS, serial number and UPID to RPS, and RPS stores them in `deviceInfo`. Console accepts `serialNumber` in `deviceInfo`. `amtinfo` reports the OEM serial number and Intel UPID in both RPC-Go v2 and v3.

### UI Toolkit Angular, UI Toolkit React and Sample Web UI: SOL Terminal Type and Character Encoding

SOL output can now be decoded as **PC-ANSI (CP437)** or **VT-UTF8**. Before, high-bit bytes were decoded one character at a time, so multibyte UTF-8 and CP437 box-drawing characters rendered incorrectly (for example, € showed as ¼). Sample Web UI adds a character-encoding selector to the SOL page, UI Toolkit Angular exposes a `terminalType` input on `amt-sol` (`SolTerminalType.PCANSI` or `SolTerminalType.VTUTF8`), and UI Toolkit React supports a configurable terminal type. PC-ANSI is the default, so existing behavior doesn't change.

### Sample Web UI: Hide RPE When Not Supported

The RPE (Remote Platform Erase) tab and checkbox are hidden when the device does not support it.

### Console: Wireless Profile Limit

Console returns a 409 error when a device reaches the maximum of 8 wireless profiles.

### Go WSMAN Messages and WSMAN Messages: New Messages and Return Values

go-wsman-messages adds `UpdateUserAclEntryEx` to `AuthorizationService`. wsman-messages adds return value descriptions for AMT, IPS and CIM method codes.

### RPS and RPC-Go: AMT Provisioning Improvements

Provisioning through RPS is much faster. On AMT 21 test systems, activation time dropped by about 62% and reconfiguration time by about 94%.

- **Immediate TLS streaming:** RPC-Go forwards TLS bytes to RPS as they arrive, instead of waiting for one second of silence (activation ~53% and reconfiguration ~73% shorter on its own).
- **TLS identity reuse:** RPS skips repeated AMT and Vault reads and reuses an eligible, verified TLS certificate during reconfiguration.

Streaming requires RPS v2.48.1 or later together with RPC-Go v2.55.1 or later (or RPC-Go v3.0.0). Older RPS versions keep the buffered forwarding.

## 🔧 Fixes & Maintenance

- RPS recovers digest challenges across provisioning steps, and enables the redirection listener for KVM-only profiles
- MPS restores the 2048-bit default for the CIRA leaf key size, which v2.37.0 had changed
- RPC-Go isolates TLS stream sessions and forwards ordered closure events, retains buffered TLS forwarding for older RPS versions, closes replacement tunnels and blocks failed session records, and recovers TLS writes while preserving closed session boundaries
- RPC-Go v3:
    - Reports AMT certificate errors instead of falling back to HECI, keeps `amtinfo` output free of log lines, unifies `amtinfo` warning styling, and reports an unset UPID OEM ID as Not Set
    - Detects WiFi hardware on wireless-only devices and skips wired configuration on devices without a wired NIC
    - Closes idle WSMAN connections on client Close, verifies the server reply before reporting a device sync, and rotates the AMT password when a profile step gets a 401
    - Rejects requests from retired TLS sessions, returns an error when CIRA finds fewer than two policies, and sends the required settings in `configure synchostname`
- Sample Web UI fixes device status synchronization, hides edit on discovered rows, and asks to log in again when a session expires
- UI Toolkit supports selectable UTF-8 and PC-ANSI/CP437 decoding for SOL
- Console enforces the config-mode password rules in the keyring first-run prompt, and hardens Vault address and key validation
- Console's `.env.example` now uses the correct `SECRETS_ADDR` and `SECRETS_TOKEN` variable names. If you created your `.env` from an earlier copy, rename `SECRET_ADDR` and `SECRET_TOKEN`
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

#### [2.38.0](https://github.com/device-management-toolkit/mps/compare/v2.37.2...v2.38.0) (2026-12-04)

Features

* **config:** gate the power state cache on power_state_cache_enabled ([#2785](https://github.com/device-management-toolkit/mps/issues/2785)) ([ee91183](https://github.com/device-management-toolkit/mps/commit/ee911833d453a76f3b2ba895f3ec39c86b41d885)), closes [#2614](https://github.com/device-management-toolkit/mps/issues/2614)

#### [2.37.2](https://github.com/device-management-toolkit/mps/compare/v2.37.1...v2.37.2) (2026-12-01)

Bug Fixes

* **cira:** restore the 2048-bit default MPS leaf key size ([#2782](https://github.com/device-management-toolkit/mps/issues/2782)) ([bde0512](https://github.com/device-management-toolkit/mps/commit/bde0512a5c11fc9653a9084636a6cdaab6768570))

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
* **lms:** isolate TLS stream sessions and forward ordered closure events ([#2935](https://github.com/device-management-toolkit/rps/issues/2935)) ([566d8d0](https://github.com/device-management-toolkit/rpc-go/commit/566d8d0926a475433f2704deba60718b8292924e))
* **lms:** retain buffered TLS forwarding for older RPS versions ([#2935](https://github.com/device-management-toolkit/rps/issues/2935)) ([9aec874](https://github.com/device-management-toolkit/rpc-go/commit/9aec874cc6aa4302f3c7797cbc856804c82c166c))
* **rps:** close replacement tunnels and block failed session records ([#2935](https://github.com/device-management-toolkit/rps/issues/2935)) ([947d5c2](https://github.com/device-management-toolkit/rpc-go/commit/947d5c2a04df0dffe51e0c1c55ec49b63ffcaed2))
* **rps:** recover TLS writes and preserve closed session boundaries ([#2935](https://github.com/device-management-toolkit/rps/issues/2935)) ([e3e9cb8](https://github.com/device-management-toolkit/rpc-go/commit/e3e9cb848b8543734b71d588384fc3aa00e83efc))
* **rps:** retain closed tunnel identity for untagged TLS records ([70c2781](https://github.com/device-management-toolkit/rpc-go/commit/70c2781b2ecbe9a94fcdc00cee45989a229e73ba))

Performance Improvements

* **lms:** stream TLS tunnel bytes to RPS instead of waiting for silence ([#2935](https://github.com/device-management-toolkit/rps/issues/2935)) ([2c58f5f](https://github.com/device-management-toolkit/rpc-go/commit/2c58f5f0f418edd8ff720c28c9ae452ae79491dc))

#### [2.55.0](https://github.com/device-management-toolkit/rpc-go/compare/v2.54.0...v2.55.0) (2026-11-16)

Features

* **cli:** report OEM serial number and Intel UPID in amtinfo ([#1710](https://github.com/device-management-toolkit/rpc-go/issues/1710)) ([f867361](https://github.com/device-management-toolkit/rpc-go/commit/f8673612e2b972d9d02179f23243dec6d92b9264)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)

#### [2.54.0](https://github.com/device-management-toolkit/rpc-go/compare/v2.53.0...v2.54.0) (2026-11-16)

Features

* report host OS, serial number, and UPID to RPS ([#1679](https://github.com/device-management-toolkit/rpc-go/issues/1679)) ([5e715f9](https://github.com/device-management-toolkit/rpc-go/commit/5e715f9dc276dba9f6555df0d520aee2fadd0ed9)), closes [device-management-toolkit/deployment#729](https://github.com/device-management-toolkit/deployment/issues/729)

#### [2.53.0](https://github.com/device-management-toolkit/rpc-go/compare/v2.52.8...v2.53.0) (2026-11-13)

Features

* **rps:** report AMT crypto capabilities to RPS ([#1623](https://github.com/device-management-toolkit/rpc-go/issues/1623)) ([fd214c9](https://github.com/device-management-toolkit/rpc-go/commit/fd214c94a42c73fbb6e8a60c050184af10602f4f)), closes [#1615](https://github.com/device-management-toolkit/rpc-go/issues/1615)

### RPC Go v3

#### [3.0.0](https://github.com/device-management-toolkit/rpc-go/releases/tag/v3.0.0) (2026-11-30)

First stable release of RPC-Go v3. It promotes the v3.0.0-beta series; see the [release page](https://github.com/device-management-toolkit/rpc-go/releases/tag/v3.0.0) for the full cumulative changelog. Changes since the October release are listed in the beta entries below.

BREAKING CHANGES

* see the [RPC-Go v3 migration guide](Reference/RPC/v3/about-v3.md#migration-guide-v2x-v3x) for the command and flag syntax, profile/config realignment, and the new RESTful profile activation flow.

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
