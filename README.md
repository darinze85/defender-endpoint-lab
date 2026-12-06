# Microsoft Defender Lab

A hands-on Microsoft Defender lab built in a Microsoft 365 E5 trial tenant. Defender for Endpoint is the core; two optional topics add Defender for Office 365 and Defender for Cloud Apps. It's a companion to my `intune-endpoint-lab` and `purview-lab` repos, and builds on Topic 6 of the Intune lab (Defender connector, device onboarding, Antivirus and Firewall policies, an EICAR test), which isn't repeated here.

Each topic file follows the same structure: **Concepts → Configuration → Verification → Troubleshooting → Takeaways**. They include what broke and how it was fixed. Anything that was built but not yet verified is marked that way.

## Status

| # | Topic | Status |
|---|---|---|
| 1 | Portal, roles and device health | 🟡 In progress (device health check deferred until devices are back in scope) |
| 2 | Next-generation protection | Planned (needs the VM) |
| 3 | Attack surface reduction | Planned (needs the VM) |
| 4 | Controlled folder access and device control | Planned (needs the VM) |
| 5 | Web protection and indicators | Planned (needs the VM) |
| 6 | Vulnerability management | Planned (needs device data) |
| 7 | Alerts and incidents | Planned (needs the VM) |
| 8 | Response actions | Planned (needs the VM) |
| 9 | Automated investigation | Planned |
| 10 | Advanced hunting | Planned |
| 11 | Risk-based access | Planned (needs the VM) |
| 12 | Reporting and offboarding | Planned |
| 13 | Defender for Office 365 (optional) | Planned |
| 14 | Defender for Cloud Apps (optional) | Planned |

## Environment

| Item | Details |
|---|---|
| Tenant | Personal Microsoft 365 lab tenant, custom domain `blanny.us` |
| Licensing | Microsoft 365 E5 (no Teams) trial: Defender for Endpoint P2, Defender for Office 365 P2, Defender for Cloud Apps, Defender XDR |
| Admin | Dedicated lab admin account (`<admin UPN>`), with a break-glass account excluded from Conditional Access |
| Test user | `daniel@blanny.us` (standard user) |
| Devices | Windows 11 Hyper-V VM (`LAB-19995`, Autopilot-deployed) for anything that blocks or isolates; a personal Windows 11 laptop onboarded for visibility only |
| Admin workstation | macOS, PowerShell 7 (`pwsh`), Microsoft Graph PowerShell SDK |
| Portals | security.microsoft.com, Intune, Entra |

Out of scope: Defender for Identity (needs a domain controller sensor) and the premium vulnerability management add-on. Testing uses only Microsoft's published test files and detection tests, never real malware.

## Skills demonstrated
_Filled in as topics are completed._

## Notes
- Defender configuration is split between the Defender portal (what Defender sees and does) and Intune (policies pushed to devices). Each topic records which one owns each setting.
- Tenant identifiers, the admin UPN and personal addresses are scrubbed; screenshots are blurred.
