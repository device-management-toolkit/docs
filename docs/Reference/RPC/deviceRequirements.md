# Managed Device Requirements

RPC-Go runs on the device you want to activate. Check these requirements before you run it.

| Requirement | Needed? | Notes |
| :---------- | :------ | :---- |
| Intel® AMT-capable device | Required | |
| Intel® MEI driver (HECI) | Required | RPC-Go reaches AMT through it. See [Intel MEI Driver](#intel-mei-driver). |
| Administrator (Windows) or root (Linux) | Required | HECI access needs elevation. |
| Intel® Local Management Service (LMS) | Optional | RPC-Go uses LMS when it is running. Otherwise it uses LME, so LMS does not need to be installed. See [LMS and LME](lmsAndLme.md). |
| Network access to the server | Server mode only | RPS or Console, over WSS or HTTPS. |

## Intel MEI Driver

**Windows:** install the complete OEM Intel® CSME driver package from your system manufacturer's support site, not just the MEI driver. The package also contains LMS. Reinstall it after reinstalling the operating system.

**Linux:** Ubuntu 24.04 and 26.04 are supported. The MEI driver is part of the Linux kernel, so no separate driver install is needed on these releases.

## Intel LMS

LMS is optional for activation and configuration. Some features, such as the local [power actions](../powerstates.md#local-power-actions), require it. For install steps, see [Installing LMS and Drivers](../powerstates.md#local-power-actions). On Linux the service is `lms.service`, or `snap.lms.lms.service` when installed as a snap.

## Quick Check

1. Run `rpc amtinfo` as administrator or root. If it returns the AMT version and control mode, the driver and permissions are correct. Without elevation, `amtinfo` runs in a reduced mode.
2. Check the LMS service status with the commands in [LMS and LME](lmsAndLme.md#when-rpc-go-uses-lme). A stopped or missing service means RPC-Go uses LME.
