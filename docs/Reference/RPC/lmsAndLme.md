# Local Communication: LMS and LME

RPC-Go talks to Intel® AMT on the same device in one of two ways. Both are fully supported. LME works without LMS installed.

| | LMS (Local Management Service) | LME (Local Management Engine) |
| :-- | :----------------------------- | :----------------------------------------- |
| Path | TCP to the LMS service on `localhost:16992` (HTTP) or `16993` (TLS) | In-band over the MEI (HECI) driver |
| Needs | LMS installed and running | The MEI driver and administrator/root rights only |
| Used when | LMS is running and accepts the connection | LMS is not running or not reachable |
| Typical use | Hosts with LMS installed | Hosts without LMS, or where LMS is stopped on purpose |

```mermaid
flowchart LR
    RPC["RPC-Go"] -->|"LMS running: LMS path"| LMS["LMS service<br/>localhost:16992 / 16993"]
    LMS --> MEI["MEI (HECI) driver"]
    RPC -->|"LMS not running: LME path"| MEI
    MEI --> AMT["Intel® AMT"]
```

See [Managed Device Requirements](deviceRequirements.md) for the driver and LMS prerequisites.

## When RPC-Go Uses LME

In server mode (RPS or Console), RPC-Go tries LMS first. If LMS is not running or not reachable, RPC-Go uses LME automatically. No flag is needed, and LME needs no LMS installation.

If you use LMS, keep the service running and RPC-Go uses it. To run in LME mode (LMS not needed):

1. Stop LMS. Disable it if you want it to stay off after a reboot.

    | OS | Check status | Stop (use LME) | Start (use LMS) |
    | :- | :----------- | :------------- | :-------------- |
    | Linux | `systemctl is-active lms.service` | `sudo systemctl stop lms.service` | `sudo systemctl start lms.service` |
    | Linux (snap) | `systemctl is-active snap.lms.lms.service` | `sudo systemctl stop snap.lms.lms.service` | `sudo systemctl start snap.lms.lms.service` |
    | Windows (administrator PowerShell) | `sc.exe query lms` | `sc.exe stop lms` | `sc.exe start lms` |

    If both Linux units are installed, stop both. After starting LMS, wait about 10 seconds before running RPC-Go.

2. Confirm that nothing else is using ports 16992 and 16993.
3. Run RPC-Go as administrator or root.

!!! note
    With LME, `--lmsaddress` and `--lmsport` have no effect.

If the LMS service is stopped or not installed, RPC-Go uses LME. If it is running, RPC-Go uses LMS.
