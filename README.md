# PS5-P2PINFO

**English** | [한국어](README.ko.md) | [日本語](README.ja.md)

PS5-P2PINFO is a Windows monitoring tool for Armored Core peer traffic captured from a mirrored PS5 LAN port.


## Latest RTT and packet loss (1.1.4)

- **Ping** shows a filtered estimate. **Latest RTT** shows the most recent matched response within three seconds, even if it exceeds the Ping display limit. Hover over either value to see its age. Each value dims after 25 seconds without a new sample.
- Hover over **Packet Loss** for the measurement source and counts. The app uses capture timestamps to handle reordered packets and counts expired probes when a match ends or you press **Stop**.
- Hover over the capture **Status** value for queue drops and available driver and adapter counters. These cover the whole capture and may overlap.

## Arrival Ratio P95 (1.1.3)

`Arrival Ratio P95` compares each received game-channel packet interval with its recent typical interval (a rolling 2-second median). `1.18x` means approximately 95% of measured intervals were no more than 1.18 times their corresponding typical interval. It is not ping, an average, or a confirmed lag score; lower values indicate less upper-tail arrival variation relative to the sender's observed cadence.

- **Monitor:** P95 over the most recent 5 seconds; `Collecting` until enough fresh samples exist.
- **History:** one P95 over the retained match samples, excluding the final 5 seconds before the last game-packet arrival. This also applies to timeout matches and manual Stop; it does not detect slow motion. It is not an average of Monitor values.
- Old records and matches with insufficient retained samples show `-`. Warm-up, long pauses and sparse traffic are excluded. History stores no peer IP addresses or ports.


## Demo video

Watch the pre-match introduction OCR fill in the opponent's Pilot Name and PSN ID while connection monitoring continues. Press Play to watch.

https://github.com/user-attachments/assets/407d5249-2e13-4ceb-be3f-f961211cb531

## Download

- [Latest release page](https://github.com/Rubicon-Developers/PS5-P2P-INFO/releases/latest)
- [Download PS5-P2PINFO-Setup-x64.exe](https://github.com/Rubicon-Developers/PS5-P2P-INFO/releases/latest/download/PS5-P2PINFO-Setup-x64.exe) — most Intel and AMD PCs
- [Download PS5-P2PINFO-Setup-arm64.exe](https://github.com/Rubicon-Developers/PS5-P2P-INFO/releases/latest/download/PS5-P2PINFO-Setup-arm64.exe) — experimental ARM64 build, not tested on physical ARM64 hardware

This `.exe` is an installer built with Inno Setup, not a portable application file. It installs the application, creates the selected shortcuts, and adds a standard Windows uninstall entry. The application is self-contained, so a separate .NET installation is not required.

The installer is currently unsigned, so Windows SmartScreen may show a warning. Download it only from the official GitHub release link above.

## Features

- Monitor pilot names and PSN IDs with estimated Ping, Latest RTT, RTT Jitter and whole-match Packet Loss. Unavailable names display `-`; network estimates continue.
- Optional local OBS integration and PaddleOCR in English, Korean or Japanese.
- Automatic pre-match introduction recognition; result screens are read with **OCR Selected Match**.
- Local History with match start, identity, completion state and connection estimates. **Edit Identity...** corrects a selected record.
- No peer IP, range or port display, IP Map, IP lookup or IP-based identity inference. History contains no network endpoints.

`RTT Jitter` is the mean absolute change between adjacent matched raw RTT samples within 60 seconds. It needs at least six samples (five changes); `Collecting` is normal at first, often for about 50 seconds. An old complete estimate is labeled `stale`. Packet Loss accumulates over the whole match using readable game sequence gaps, or probe timeouts when those sequences are unavailable.

> [!NOTE]
> These are reference estimates from mirrored PS5 traffic, not direct console measurements. RTT includes both directions and peer response processing. Mirroring, adapter or PC capture drops can affect loss estimates; short disruptions between probes may be missed.

## OBS and OCR setup (optional)

Network monitoring works without OBS. OCR additionally needs the PS5 game video available in OBS on the **same Windows PC and user account**, for example through an HDMI/USB capture device.

1. Install [OBS Studio](https://obsproject.com/download) 28 or later. Add your game video under **Sources → + → Video Capture Device**, or select your existing game video input. Check that it shows the complete, unobstructed game image.
2. In OBS, open **Tools → WebSocket Server Settings**, enable **Enable WebSocket Server**, keep authentication enabled, and apply the settings. WebSocket support is built into OBS 28+. See the [official OBS guide](https://obsproject.com/kb/remote-control-guide).
3. In PS5-P2PINFO **Config → OBS & OCR**, enter your own online ID in **My PSN ID** and select **Save Config**.
4. Click **Connect OBS**, then explicitly select your game capture source from the list. Source names can be in any language; there is no preset device name. Your choice is saved and reused on the next connection if the source still exists.
5. Leave **Automatically read pre-match introductions** checked, then **Start Capture** before the next match. The app checks introduction cards in memory for up to 90 seconds and stops once both cards are stable and your configured ID uniquely identifies Self. **If a pilot name is decoded from game packets, as in custom matches, automatic OCR is skipped for that match. A name decoded later also cancels automatic recognition.**
6. For result screens, leave the result visible in OBS, select the correct **History** row, and click **OCR Selected Match**. Result screens are never scanned automatically. The selected match remains the target even if the table selection changes while reading. Manual OCR remains available for custom matches.
7. If names are incorrect, keep the result screen visible and open **Config → Calibrate Regions...**. Select English, Korean or Japanese for pilot/AC names, adjust all six text boxes, and **Save Regions**. PSN IDs always use the English model. Use **Edit Identity...** in History for manual correction.

The source is requested at 1920×1080 with aspect ratio preserved; no projector window, streaming or recording is required. OCR runs locally with bundled models. Images are processed in memory and are not saved. Auto recognition currently targets the supported single-match introduction layout; team matches, altered layouts or missed introductions may require manual result OCR. Multiple simultaneous matches disable automatic association for those matches.

### OBS connection troubleshooting

- Keep OBS running and its WebSocket server enabled. After changing OBS sources or settings, click **Reconnect OBS**.
- Standard installations use `%APPDATA%/obs-studio/plugin_config/obs-websocket/config.json`. The local port and password are read from that file; the app does not copy them into its settings or logs. Do not send your password to anyone.
- For portable or nonstandard OBS, use **OBS settings file → Browse...** to select that installation's WebSocket `config.json` (normally `config/obs-studio/plugin_config/obs-websocket/config.json` under the portable OBS folder). Save and reconnect. Leave this field empty for standard OBS.
- Remote OBS on another PC is not supported. A changed or missing source must be selected again. Black/cropped video must be corrected in OBS before calibration.

Since 1.1.2, a missing/invalid **My PSN ID**, an OCR mismatch or a duplicate Self appears as an amber notice above the tabs, without an error popup. Network monitoring and match statistics continue; uncertain OCR identities are not saved over confirmed ones. Check the configured ID and OBS image. IDs must match exactly (case-insensitive); similar characters are never guessed. Automatic introductions can retry within the original 90-second window. After that, correct and **Save Config**, then use **OCR Selected Match** on the result screen. Editing the ID does not silently save an earlier OCR preview.

### History and local files

Settings, `ocr-settings.json` and `history.json` are stored under `%LOCALAPPDATA%/PS5-P2PINFO`. History begins when recognizable match traffic is observed, then the same record is finalized after inactivity or capture stop. A crash leaves an `Interrupted` record on the next launch. Confirmed identities survive finalization; different matches and pilot aliases remain separate. History does not infer the next opponent from an IP address. Use **Open History Folder** to locate your records. Keep the installed `OcrData` folder beside the executable; no Python or separate OCR download is required.

If a match update cannot be saved, the app retries during capture, on **Stop** and at the next launch. The recovery file `history.json.pending.json` uses the same fields as History, including player names and PSN IDs. It contains no peer addresses or ports. If the app says changes are in memory only, restore folder access before closing.

Since 1.1.1, History saves **Jitter Avg / Min / Max** (ms) for each completed match. It aggregates each complete 60-second jitter value once per new RTT sample: Avg is their arithmetic mean, and Min/Max are the smallest/largest values observed. `Collecting`, stale values and repeated screen refreshes do not count. Earlier measurements survive a gap. The summary is accumulated in memory and saved at match completion or capture stop; an abrupt exit can lose the unfinished summary. Existing records are preserved; old or too-short matches without these statistics show `-`, not zero. A legacy single value cannot reconstruct the three statistics.

![History with synthetic sample data](assets/history.png)
![OBS configuration without personal settings](assets/obs-config.png)

## Policies and Terms

Applicable policies and terms vary by country or region. This English document provides the official United States links. If you live elsewhere or use a PlayStation account registered in another region, review the current terms for that region. Additional terms presented within a game or service may also apply.

PS5-P2PINFO is designed with the intention of respecting and complying with applicable laws, platform policies, and terms of service.

### United States

- [PlayStation Terms of Service](https://www.playstation.com/en-us/legal/terms-of-service/)
- [PlayStation Software Application EULA](https://www.playstation.com/en-us/legal/software-eula/)
- [PS5 System Software Licence Agreement](https://www.playstation.com/en-us/legal/ps5-ssla/)
- [Bandai Namco Entertainment America Terms of Service](https://www.bandainamcoent.com/legal/bnea-tos-online-services)

## Supported environment

- A currently supported Windows 11 x64 release listed in the [.NET supported OS policy](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md) — verified on Windows 11 Home build 26200
- Windows 10 x64 — only Enterprise or LTSC releases currently listed in the [.NET supported OS policy](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md); not tested by this project on physical Windows 10 hardware
- A router or managed switch that supports port mirroring
- Both PS5 traffic directions mirrored to the monitoring PC
- [Npcap](https://npcap.com/#download) installed with **WinPcap API-compatible Mode** enabled
- Administrator privileges to run the installer

> [!WARNING]
> A separate Windows ARM64 installer is provided as an experimental build. It was built successfully but has not been tested on physical ARM64 hardware. Installation, Npcap integration, and packet capture compatibility on ARM64 are therefore not confirmed.

If Npcap was installed with `Restrict Npcap driver's access to Administrators only`, starting capture may require UAC approval. Run PS5-P2PINFO as administrator only if a capture permission error persists.

## Installation and setup

This guide uses the most broadly compatible setup: your **existing Wi-Fi router plus a TP-Link TL-SG108E**. The TL-SG108E does not replace your router. It connects to a LAN port on the router, so your phones, laptops, Internet connection, and Wi-Fi continue to work as before.

> [!IMPORTANT]
> Check the `E` at the end of the model name before buying. `TL-SG108E` supports port mirroring; `TL-SG108` is an unmanaged switch and does not.

### 1. Gather the required equipment

- A supported x64 PC: a current Windows 11 release, or a Windows 10 Enterprise/LTSC release currently supported by .NET
- A PS5 connected by wired LAN
- Your existing Wi-Fi router
- A [TP-Link TL-SG108E](https://www.tp-link.com/us/business-networking/easy-smart-switch/tl-sg108e/) 8-port Gigabit Easy Smart Switch
- Three Cat5e-or-better Ethernet cables
- A USB Gigabit Ethernet adapter for the dedicated capture connection if the PC has no wired Ethernet port. Even when the PC has a wired port, an **extra/spare adapter** is convenient if you want to keep the PC's existing wired Internet connection while capturing. If the PC uses Wi-Fi for its normal connection, one Ethernet adapter is sufficient for capture.

TP-Link lists Layer 2 port mirroring on the regional product pages below. The same Easy Smart Configuration Utility and official guide can be used for this setup.

| Region | Official product and support pages | Example price checked August 10, 2026 |
| --- | --- | --- |
| United States | [Product](https://www.tp-link.com/us/business-networking/easy-smart-switch/tl-sg108e/) · [Support and downloads](https://www.tp-link.com/us/support/download/tl-sg108e/) | [About US$29.99 at Lenovo](https://www.lenovo.com/buy/us/en/easy-setup-switches-0avz00a) |
| South Korea | [Product](https://www.tp-link.com/kr/business-networking/easy-smart-switch/tl-sg108e/) · [Support and downloads](https://www.tp-link.com/kr/support/download/tl-sg108e/) | [About KRW 36,000–43,000 on Danawa](https://prod.danawa.com/info/?pcode=4922979) |
| Japan | [Product](https://www.tp-link.com/jp/business-networking/easy-smart-switch/tl-sg108e/) · [Support and downloads](https://www.tp-link.com/jp/support/download/tl-sg108e/) | [About ¥3,960 and up on Kakaku.com](https://kakaku.com/item/K0000886515/) |

Price, stock, shipping, and hardware revisions can change. Confirm that the exact model is `TL-SG108E` before ordering.

Port mirroring is different from port forwarding. A router or switch that only advertises port forwarding cannot perform this setup.

### 2. Download the PS5-P2PINFO installer

1. Open the [latest GitHub release](https://github.com/Rubicon-Developers/PS5-P2P-INFO/releases/latest).
2. Under **Assets**, choose the installer that matches **Settings → System → About → System type**:
   - **x64-based processor**: [`PS5-P2PINFO-Setup-x64.exe`](https://github.com/Rubicon-Developers/PS5-P2P-INFO/releases/latest/download/PS5-P2PINFO-Setup-x64.exe) — use this on most Intel and AMD PCs.
   - **ARM-based processor**: [`PS5-P2PINFO-Setup-arm64.exe`](https://github.com/Rubicon-Developers/PS5-P2P-INFO/releases/latest/download/PS5-P2PINFO-Setup-arm64.exe) — experimental and not tested on physical ARM64 hardware.

<!-- Screenshot: assets/setup/common/01-github-release-assets.png
     Capture the release Assets list with both architecture-specific installers visible. -->

### 3. Install Npcap

PS5-P2PINFO uses Npcap to receive packets from the wired Ethernet adapter. Wireshark is not required. Npcap is not bundled with PS5-P2PINFO; install it directly from the official website. Npcap Free Edition is licensed for use on up to five systems and may not be externally redistributed. For use outside that scope, review the [official Npcap licensing information](https://npcap.com/#download).

1. Open the [official Npcap download page](https://npcap.com/#download).
2. Under **Downloading and Installing Npcap Free Edition**, download the latest Npcap installer.
3. Run the installer and select **Yes** when Windows requests administrator permission.
4. Make sure **Install Npcap in WinPcap API-compatible Mode** is selected. Current Npcap releases select it by default, but confirm it on the installer screen.
5. **Restrict Npcap driver's access to Administrators only** is optional. Leaving it cleared lets standard users capture more conveniently; selecting it restricts capture access to administrators and can require UAC approval when capture starts.
6. **Support raw 802.11 traffic** is not required for this wired port-mirroring setup.
7. Complete the installation. Restart Windows if the installer asks you to do so.

<!-- Screenshot: assets/setup/common/02-npcap-download.png
     Capture the current Free Edition installer link on the official Npcap page. -->
<!-- Screenshot: assets/setup/common/03-npcap-winpcap-mode.png
     Capture the Npcap options page with WinPcap API-compatible Mode selected. -->

See the [Npcap Users' Guide](https://npcap.com/guide/npcap-users-guide.html#npcap-installation) for the official explanation of each installation option.

### 4. Install PS5-P2PINFO

1. Run the x64 or ARM64 installer selected above.
2. If Windows SmartScreen appears, confirm that you downloaded the file from the official GitHub release. Then select **More info**, confirm the filename is `PS5-P2PINFO-Setup-x64.exe` or `PS5-P2PINFO-Setup-arm64.exe` as selected, and choose **Run anyway**. Because the installer is unsigned, the publisher may be shown as **Unknown publisher**.
3. Select **Yes** when Windows requests administrator permission.
4. Read the Npcap requirement message and select **OK**.
5. On **Select Destination Location**, choose the installation folder. Keep the default folder if you are unsure.
6. On **Select Additional Tasks**, select **Create a desktop shortcut** if you want one.
7. On **Ready to Install**, review the options and select **Install**.
8. When installation finishes, leave **Launch PS5-P2PINFO** selected and choose **Finish**.

<!-- Screenshot: assets/setup/common/04-smartscreen.png -->
<!-- Screenshot: assets/setup/common/05-setup-npcap-notice.png -->
<!-- Screenshot: assets/setup/common/06-setup-destination.png -->
<!-- Screenshot: assets/setup/common/07-setup-additional-tasks.png -->
<!-- Screenshot: assets/setup/common/08-setup-ready.png -->
<!-- Screenshot: assets/setup/common/09-setup-complete.png -->

### 5. Connect the Ethernet cables

Use the port numbers below so that the remaining steps match the screenshots and settings exactly.

```mermaid
flowchart TB
    Internet["Internet"] --> Router["Existing Wi-Fi router<br/>Existing Wi-Fi remains unchanged<br/>Use an empty LAN port (not WAN)"]
    Router == Ethernet cable 1 - switch port 1 ==> Switch["TP-Link TL-SG108E<br/>one physical switch<br/><br/>Port 1 = router<br/>Port 2 = PS5<br/>Port 8 = capture PC"]
    PS5["PS5<br/>wired LAN required<br/>not Wi-Fi"] == Ethernet cable 2 - switch port 2 ==> Switch
    Switch == Switch port 8 - Ethernet cable 3 ==> PC["Windows monitoring PC<br/>capture Ethernet adapter"]

    classDef router fill:#f0fdf4,stroke:#16a34a,stroke-width:2px
    classDef switch fill:#eff6ff,stroke:#2563eb,stroke-width:3px
    classDef endpoint fill:#fff7ed,stroke:#ea580c,stroke-width:2px
    class Router router
    class Switch switch
    class PS5,PC endpoint
```

> [!NOTE]
> Only the three thick lines in the diagram are physical Ethernet cables. Copying traffic from `port 2 → port 8` is a TL-SG108E management setting—not another cable—and is covered in step 7 below.

1. Connect an unused **LAN** port on the existing Wi-Fi router to **port 1** on the TL-SG108E. Do not use the router's `WAN` or `Internet` port for this cable.
2. Connect the PS5 LAN port to **port 2** on the TL-SG108E.
3. Connect the monitoring PC's Ethernet port to **port 8** on the TL-SG108E.
4. Connect power to the TL-SG108E and wait one or two minutes.
5. Confirm that the link LEDs for ports 1, 2, and 8 turn on or blink.
6. On the PS5, open **Settings → Network → Settings → Set Up Internet Connection**, select **Set Up Wired LAN**, and connect through the cable.

TP-Link's [TL-SG108E support and downloads page](https://www.tp-link.com/us/support/download/tl-sg108e/) provides the official installation guide for each hardware revision. A PS5 connected over Wi-Fi does not pass through physical port 2 and cannot be captured with this wiring.

> [!WARNING]
> Do not connect the router and switch with two Ethernet cables. That can create a network loop.

### 6. Open the TL-SG108E management screen

The screens can differ slightly by hardware revision and firmware. Check the label on the bottom of the switch for a value such as `Ver: 6.0` or `Ver: 6.6` before downloading software.

1. On the [official TL-SG108E support page](https://www.tp-link.com/us/support/download/tl-sg108e/), select the hardware version that matches the label on the switch.
2. Download the latest **Easy Smart Configuration Utility** for Windows. If it is supplied as a ZIP file, extract it first, then run the installer `.exe` inside.
3. Make sure the PC is connected to port 8, then open the utility.
4. Wait for the utility to discover the switch. If it does not appear, select **Refresh**.
5. Select the **Login** icon on the discovered `TL-SG108E` row.
6. If the switch asks you to create an administrator username or password, follow the on-screen instructions. Older firmware may use `admin` for both the initial username and password; change the password immediately after signing in.

<!-- Screenshot: assets/setup/common/10-tplink-discovery.png
     Capture TL-SG108E in Discovered Switches and point to Login. Mask the switch MAC address. -->

The official [Easy Smart Configuration Utility User Guide - Discovering Switches](https://static.tp-link.com/upload/manual/2025/202510/20251023/1910013735_Easy%20Smart%20Configuration%20Utility_UG_1022.pdf#page=13) covers switch discovery, checking its assigned address, and signing in.

### 7. Mirror both directions of the PS5 port

Open **Monitoring → Port Mirror** and enter only the following values:

| Setting | Value | Purpose |
| --- | --- | --- |
| `Port Mirror Status` | `Enable` | Turns on port mirroring |
| `Mirroring Port` or `Destination` | `8` | PC port that receives the copied traffic |
| `Mirrored Port` or `Source` | `2` | PS5 port to monitor |
| `Mirrored Mode` | `Both` | Copies both incoming and outgoing PS5 traffic |

If your firmware shows separate `Ingress` and `Egress` options instead of `Both`, enable **both options for port 2**.

- `Ingress`: traffic sent by the PS5 into switch port 2
- `Egress`: traffic sent by the switch out of port 2 to the PS5

![TL-SG108E port mirroring settings example](assets/setup/common/tl-sg108e-port-mirror-guide.svg)

This is an instructional illustration of the values to enter. The actual screen can differ by hardware revision and firmware.

Select **Apply** to save the setting.

<!-- Screenshot: assets/setup/common/11-tplink-port-mirror-both.png
     Capture Monitoring > Port Mirror with Status=Enable, Mirroring Port=8,
     Mirrored Port=2, Mirrored Mode=Both. -->
<!-- Screenshot: assets/setup/common/12-tplink-port-mirror-directions.png
     Alternative UI: capture port 2 with Ingress=Enable and Egress=Enable,
     and Mirroring Port=8. -->

[TP-Link's official guide - Configuring Port Mirror](https://static.tp-link.com/upload/manual/2025/202510/20251023/1910013735_Easy%20Smart%20Configuration%20Utility_UG_1022.pdf#page=48) includes screenshots of the actual settings screen. See printed pages 44–45, which appear as PDF pages 48–49, for both the `Both` interface and the separate `Ingress`/`Egress` interface.

> [!CAUTION]
> Port 1 is the uplink to the router. Do not select port 1 as the `Mirrored` or `Source` port; doing so can copy traffic from other wired devices on the home network. Select only port 2, where the PS5 is connected.

### 8. Find the PS5 wired LAN MAC address

The PS5 has separate MAC addresses for Wi-Fi and wired LAN. PS5-P2PINFO requires the **wired LAN MAC address** for this setup.

1. On the PS5 home screen, select **Settings** in the upper-right corner.
2. Open **System → System Software → Console Information**.
3. Write down **MAC Address (LAN Cable)**.
4. Do not use **MAC Address (Wi-Fi)**.

The menu location is also shown in PlayStation's official [PS5 console information guide](https://www.playstation.com/en-us/support/hardware/playstation-system-software-application-version/).

<!-- Screenshot: assets/setup/en/13-ps5-lan-mac.png
     Capture Console Information in English. Mask console name, serial number and all real addresses. -->

### 9. Select the capture Ethernet adapter

1. Launch PS5-P2PINFO and open the **Config** tab.
2. Select **Choose Interface...**.
3. Select the physical Ethernet adapter connected to port 8 on the TL-SG108E.
4. Confirm that the correct row is highlighted, then select **Use Selected**.

PS5-P2PINFO may initially suggest an Ethernet adapter, but always confirm that it is the one physically connected to port 8. If the PC has multiple adapters, unplug and reconnect the port 8 cable and watch which Ethernet connection changes state in Windows.

Common physical-adapter names include `Realtek PCIe GbE Family Controller`, `Intel(R) Ethernet Controller`, and `USB Gigabit Ethernet`. Do not select:

- A Wi-Fi or Wireless adapter
- `NPF_Loopback` or `Adapter for loopback capture`
- A Bluetooth adapter
- A VPN, Hyper-V, VMware, or VirtualBox virtual adapter

<!-- Screenshot: assets/setup/common/14-app-interface-selection.png
     Capture a physical Ethernet row selected and the Use Selected button. -->

### 10. Enter and save the PS5 MAC address

1. In the **PS5 MAC Address** field on the **Config** tab, enter the wired LAN MAC address found in the previous step.
2. The recommended format is six pairs separated by colons, for example `AA:BB:CC:DD:EE:FF`.
3. Leave **Promiscuous mode** selected.
4. Keep the other advanced settings at their defaults for the first run.
5. Select **Save Config**.
6. Open the **Log** tab and confirm that `Configuration saved.` appears.

<!-- Screenshot: assets/setup/common/15-app-config.png
     Capture Config with the interface selected, a masked sample MAC,
     Promiscuous mode enabled and Save Config visible. -->

### 11. Start capture

1. Open the **Monitor** tab.
2. Select **Start Capture** in the upper-left corner.
3. Confirm that the status changes from `Ready` to `Capturing`.
4. On the PS5, enter an Armored Core online lobby or match.
5. When peer-to-peer traffic is detected, the `Active peers` count and monitor table update.
6. Select **Stop** when you are finished.

Selecting **Start Capture** also saves the current settings automatically. Use **Save Config** when you want to confirm the configuration before starting.

<!-- Screenshot: assets/setup/common/16-app-capturing.png
     Capture Status=Capturing and Active peers. Mask any user-identifying values. -->

### Troubleshooting

#### Start Capture is disabled

- Confirm that a capture Ethernet interface is selected.
- Confirm that the address contains 12 hexadecimal characters (`0–9`, `A–F`) after removing colons, hyphens, or periods, for example `AA:BB:CC:DD:EE:FF`.
- Confirm that you entered the PS5 wired LAN MAC address, not its Wi-Fi MAC address.

#### The application closes or shows Start failed after selecting Start Capture

- Reinstall the latest version of Npcap.
- Confirm that **WinPcap API-compatible Mode** is selected in the Npcap installer.
- If Npcap was installed with administrator-only access, approve the UAC request when capture starts. If a permission error persists, run PS5-P2PINFO **as administrator**.
- Check the last error shown on the **Log** tab.

#### Capturing is shown, but Active peers remains at 0

- Confirm that the PS5 is connected by cable to TL-SG108E port 2 rather than by Wi-Fi.
- Confirm that the order is `Mirrored/Source = 2` and `Mirroring/Destination = 8`.
- Confirm that `Both`, or both `Ingress` and `Egress` for port 2, is enabled.
- Confirm that the PC is connected to port 8 and that the same physical Ethernet adapter is selected in PS5-P2PINFO.
- Enter an online lobby or match where peer-to-peer traffic is actually present.

#### Ping is unavailable or unexpectedly unstable

- Both directions must be mirrored so that requests and replies can be matched. Check that both ingress and egress traffic for port 2 are enabled.
- Use only port 2, where the PS5 is directly connected, as the mirror source. Do not use the router uplink on port 1 as the source.

#### The PC also needs Internet access while capturing

PS5-P2PINFO calculates Ping passively from mirrored PS5 traffic, so the monitoring PC does not need its own Internet connection or a second adapter merely to display Ping. Keep the adapter connected to TL-SG108E port 8 dedicated to capture. To run a separate ping test or use the PC's normal Internet connection at the same time, use Wi-Fi or a second, spare Ethernet adapter. Do not enable Windows Network Bridge or Internet Connection Sharing on the capture adapter.

## Source and license

This repository distributes release binaries and documentation only. The proprietary PS5-P2PINFO source code is not published, and no open-source license is granted for code owned by Rubicon Developers. Copyright © 2026 Rubicon Developers. All rights reserved.

The installer also contains third-party components. Those components remain subject to their respective licenses; this does not change the proprietary status of PS5-P2PINFO's own code. See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for the applicable copyright, license, and source-availability notices.

## Disclaimer

This is an independent community tool and is not affiliated with or endorsed by Sony Interactive Entertainment, FromSoftware, or Bandai Namco Entertainment.
