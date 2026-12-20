# Zoho Assist 2026.3.19.0 Download for Windows (x64)

![version](https://img.shields.io/badge/version-2026.3.19.0-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-83.7_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

Zoho Assist is a cloud remote-support service: a technician connects from a browser, and a small Windows agent on the target machine carries the session.

<p align="center">
  <a href="https://github.com/zohhook/ZohoAssist/releases/tag/2026.3.19.0" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Zoho_Assist_2026.3.19.0_%C2%B7_83.7_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Zoho Assist">
  </a>
</p>

| Version | OS | License | Size | SHA-256 |
|---|---|---|---|---|
| 2026.3.19.0 | Windows 10 / 11, Server 2016+ (x64) | Commercial; free tier available | 83.7 MB | Published in the release assets (`SHA256SUMS.txt`) |

## Description

The product has two halves. The technician side runs in a browser: a dashboard lists devices, sessions and technicians, and a session window carries the screen, keyboard, clipboard and file transfer. The customer side is the agent installed on the Windows machine — either started for a single session or installed for unattended access.

Unattended access is the part most teams deploy. The agent registers with the tenant, appears in the device list, and accepts a connection when the technician opens it. No user on the far side has to click anything, which is the point for servers and kiosks.

| Capability | Detail |
|---|---|
| Unattended access | Persistent agent, device list, wake and reconnect |
| Remote support | On-demand session with a session code |
| Screen sharing | Multi-monitor switch, resolution scaling |
| File transfer | Drag and drop inside the session |
| Reboot and reconnect | Reconnects after a restart |
| UAC elevation | Technician can answer the prompt remotely |
| Session recording | Stored for audit and handover |
| Branding | Custom logo and colours on the customer side |
| Integrations | Zoho Desk, Freshdesk, ServiceNow, Slack |

The Windows build in this release is the desktop installer. For mass deployment, the admin console also produces an MSI package named `ZA_Access.msi`, which is the file to use with Group Policy or Intune.

## Works with

| | |
|---|---|
| OS | Windows 10, Windows 11, Server 2016 and newer |
| Architecture | x64 |
| RAM | 2 GB free |
| Disk | ~250 MB for the agent and logs |
| Network | Outbound TCP 443 and 80; no inbound port required |
| Rights | Administrator for the unattended service |
| Account | A Zoho Assist tenant; the free tier covers one technician and five unattended devices |
| Browsers | Chrome, Edge, Firefox, Safari for the technician console |

## Install

1. Sign in to the Zoho Assist console and open **Unattended Access → Deployment**.
2. Download the Windows installer, or take the MSI package for a managed rollout.
3. Run `zoho-assist-desktop-installer-x64.exe` on the target machine as administrator.
4. Enter the tenant email or the deployment code when prompted, and give the device a name.
5. Confirm that the machine appears in the device list, then start a test session from the console.

The on-demand agent follows the same pattern: the customer opens a session link, runs the small executable, and the technician connects. Nothing is installed permanently in that mode. Sessions carry screen updates rather than a full video stream, so a 2 Mbit uplink is enough for desktop work; file transfer and multi-monitor sessions need more headroom. The agent reconnects on its own after a network drop, which matters on laptops that move between Wi-Fi and a dock.

## Silent install

For the MSI package from the console:

```cmd
msiexec /i ZA_Access.msi /quiet SILENT=TRUE
```

The `info.json` file that comes with the MSI must sit in the same folder during installation; it carries the tenant binding. Uninstall with the product code:

```cmd
msiexec /x "{8509B274-CC47-4D1C-8A1E-85A32010876B}" /quiet SILENT=TRUE
```

For the EXE installer, run it with administrator rights and complete the wizard once per machine. The MSI path is the one to script: it is the supported route for Group Policy and Intune deployments.

## Verify the download

```powershell
Get-FileHash .\zoho-assist-desktop-installer-x64.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` in the release assets. The installer is signed by Zoho Corporation; check the signature in file properties as a second check.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Agent installed but offline | Outbound 443 blocked | Allow HTTPS to the Zoho service endpoints |
| MSI fails with 1603 | `info.json` missing next to the package | Copy both files to the same folder and rerun |
| Device appears twice | Old agent not removed before reinstall | Uninstall the previous entry, then re-register |
| Session drops after reboot | Reconnect not enabled | Turn on **Reboot and reconnect** for the device |
| UAC prompt not visible | Technician lacks elevation rights | Enable UAC elevation in the session settings |
| Free tier limit reached | More than five unattended devices | Remove a device or move to a paid plan |

## FAQ

**Is there a free plan?**
Yes. It covers one technician and five unattended computers, with limits on file transfer and some session features.

**Does it need an inbound port?**
No. The agent connects out to the service over TCP 443, so a NAT or firewall in front of the machine needs no port forwarding.

**Can I deploy it with Group Policy?**
Yes, with the `ZA_Access.msi` package and `info.json` from the admin console, installed silently with `msiexec`.

**Does the customer need to install anything?**
For unattended access, yes — the agent. For a one-off support session, the customer runs a temporary executable and nothing stays installed.

Open the console, download the MSI, and install the agent on the first machine in the list.
