# Handoff: HomeNet, an AI home network monitor

**Status:** Brainstorming and planning only. **No project code has been written yet.**
Last updated: 2026-12-04

---

## 1. How the user wants to work (read this first)

- Answers must be truthful and factual (about 95% accuracy). If unsure, say **"I dont know for now"**.
- Cite external sources with links.
- Keep everything **KISS** (keep it simple), with steps in plain language anyone can follow.
- When proposing solutions, give **at least three options**, each with KISS in mind, plus a recommendation.
- **Wait for the user's approval before building or implementing anything.**
- Check online resources for current information when possible.

---

## 2. Project goal

Use AI to monitor the user's **own** home network, supporting both **WiFi and wired** devices.

- **Runs on:** a Windows laptop for now.
- **Must also support:** Unix/Linux, including a **Raspberry Pi**, later.
- **Only the user's own network** is monitored. Ignore neighbours' networks and devices.

---

## 3. User's hardware

- Windows laptop. **Still unknown** whether it is on WiFi or a wired cable.
- **Hak5 WiFi Pineapple Mark VII** with the **MK7AC** adapter (MediaTek MT7612U chip, dual band).
- Possibly a Raspberry Pi later.
- **Router:** model still unknown.

---

## 4. Decisions made so far

1. **Scope:** the user chose the **"Big"** version 1, built in **five phases** so something works at each step:

   | Phase | Contents |
   |---|---|
   | 1. Foundation | **Network adapter selection** (new feature, see below) and the device list |
   | 2. Blocking and WiFi | AdGuard Home–style DNS blocking and WiFi stats |
   | 3. Performance | Delay and packet loss, speed tests, speed history, outage log, speed tests inside the house |
   | 4. AI | Daily or weekly report, chat with your network, unusual-behaviour alerts, alert explanations with fix steps, troubleshooting assistant |
   | 5. Security, parental controls and extras | See below |

   **Phase 5 contents:**
   - **Security:** open-port check on own devices, WiFi security check (WPA2, WPA3, open), fake-network ("evil twin") alerts using the Pineapple, suspicious-website alerts, known-weakness lookup (hard to make accurate)
   - **Parental and privacy:** per-device blocking and schedules, per-device website reports, smart-device "phone home" report
   - **Convenience:** web dashboard, phone or email notifications, Home Assistant integration, history and export

2. **The user's original must-have features:**
   - View all devices on the network
   - AdGuard Home–like features
   - Detect whether the network has WiFi, with stats about the connected network
   - Overall network performance statistics

3. **New feature the user added: choose which network adapter to use** (wired and WiFi).
   - Recommended approach: **auto-pick the best adapter, with manual override, and allow several at once.**
   - Hide virtual adapters (VPN, Docker, WSL).
   - Show WiFi stats for WiFi adapters and link speed for wired ones.
   - Alert when the chosen adapter disconnects.

4. **Pineapple:** use only **passive Recon** (listening), never its attack features (PineAP, kicking devices off).
   - Keep the MK7AC plugged into the Pineapple for now.
   - Connect the Pineapple to the laptop by **USB-C** now. Later, use **client mode** (joining the home WiFi) for the Pi.

---

## 5. Not decided yet (pick up here)

1. **Technical option.** The user has **not chosen yet**. The three options are on the dashboard:
   - **Option 1, no adapter needed (my recommendation):** AdGuard Home plus a device scan (Nmap) on the laptop. Works on Windows today and moves easily to a Pi.
   - **Option 2, MK7AC on the laptop through WSL2:** needs usbipd-win and a custom WSL2 kernel. Hard, and untested for this chip.
   - **Option 3, MK7AC on a Raspberry Pi with Kismet:** good later, but needs a Pi.
2. **How to provide AdGuard-like features.** Three choices:
   - (a) Use AdGuard Home through its API (recommended)
   - (b) Build our own DNS blocker
   - (c) AdGuard does the blocking, and our app adds AI on top
   - The user said "I like 3" in reply to the scope question. I took that to mean the **Big scope**. Confirm they didn't mean choice (c) here, although (c) fits the Big plan anyway.
3. **AI location:** local (Ollama), cloud (Claude API) or hybrid.
4. Router brand and model.
5. Pineapple firmware version (Settings page). The API may differ by version.
6. Whether the laptop is on WiFi or a cable.
7. Main goal priority: security, visibility or parental controls.

---

## 6. Key research findings (with sources)

### Collecting data and cross-platform support
- **AdGuard Home** runs natively on Windows, Linux (including Raspberry Pi), macOS and BSD, and has a REST API.
  - Sources: [AdGuard](https://adguard.com/en/blog/introducing-adguard-home/), [Getting Started](https://github.com/adguardTeam/adGuardHome/wiki/Getting-Started), [API](https://github.com/AdguardTeam/AdGuardHome/tree/master/openapi)
- **Pi-hole** isn't native on Windows. It runs only through Docker or WSL, with network problems.
- **Docker Desktop on Windows** runs containers inside a VM, so they **can't reliably scan the home network** (ARP and broadcasts fail). Run scanning natively on Windows instead.
  - Sources: [Docker forum](https://forums.docker.com/t/arp-not-working-in-docker-container/122535), [Docker networking docs](https://docs.docker.com/desktop/features/networking/)
- **Cross-platform building blocks:**
  - Python
  - psutil, which lists network adapters ([docs](https://psutil.readthedocs.io/))
  - Nmap (`-e` picks the adapter, [docs](https://nmap.org/book/man-bypass-firewalls-ids.html); OS and device detection, [docs](https://nmap.org/book/man-os-detection.html))
  - Windows `Get-NetAdapter` ([docs](https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapter)) and `netsh wlan show interfaces` for WiFi stats ([docs](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-contexts))
  - Linux `ip link` ([manual](https://man7.org/linux/man-pages/man8/ip-link.8.html))
  - [Speedtest CLI](https://www.speedtest.net/apps/cli) and [iperf3](https://github.com/esnet/iperf)
  - Maker lookup from the [IEEE registry](https://standards.ieee.org/products-programs/regauth/)
  - Vulnerability lookup through the [NVD API](https://nvd.nist.gov/developers)
- **Local AI:** [Ollama](https://ollama.com/download) runs on Windows and Linux. A Raspberry Pi can only run small models.

### Pineapple Mark VII
- **REST API:** [docs](https://hak5.github.io/mk7-docs/docs/rest/rest/)
  - Address in Hak5's examples: `http://172.16.42.1:1471`.
  - Log in with `POST /api/login` (username and password), which returns a token. Send it as `Authorization: Bearer <token>`.
  - Long-lived API tokens are only a "planned feature". The program must log in itself, and token expiry isn't documented.
- **Recon endpoints** ([docs](https://hak5.github.io/mk7-docs/docs/rest/recon/recon/)):
  - `POST /api/recon/start` and `POST /api/recon/stop`
  - `GET /api/recon/status`
  - `GET /api/recon/scans` and `GET /api/recon/scans/{id}` (networks and clients)
  - `POST /api/recon/scans/{id}/download/json`
  - `DELETE /api/recon/scans/{id}`
- **Other endpoints:**
  - `GET /api/status`
  - `GET /api/helpers/lookupOUI/{oui}` (maker lookup)
  - Notifications and client-mode settings ([generic](https://hak5.github.io/mk7-docs/docs/rest/generic/generic/), [settings](https://hak5.github.io/mk7-docs/docs/rest/settings/settings/))
- **Caveats:**
  - The docs date from around 2020, and some result field names don't match their examples. Test against the real device.
  - The Dashboard, Campaigns, PineAP and Modules API sections haven't been read yet.
- The MK7AC gives the Mark VII 802.11ac (5 GHz) monitoring ([Hak5](https://docs.hak5.org/wifi-pineapple/faq/compatible-802.11ac-adapters)).

### MK7AC directly on the Windows laptop
- Monitor mode on Windows needs driver support plus Npcap's raw 802.11 option, and it's poorly supported in general.
  - Sources: [Npcap guide](https://npcap.com/guide/npcap-users-guide.html), [SecWiki list](https://secwiki.org/w/Npcap/WiFi_adapters), [Wireshark Q&A 2026](https://ask.wireshark.org/question/37809/netgear-usb-wifi-adapters-windows-11-and-monitor-mode)
- Whether the MT7612U works for this on Windows: **"I dont know for now"**. It needs a real test.
- **WSL2 route:** [usbipd-win](https://github.com/dorssel/usbipd-win) plus a custom kernel, because stock WSL2 has no WiFi drivers ([community guide](https://github-cdn.pages.dev/seanhungtw/usb-wifi_monitor-mode_on_WSL2)).

### Limits to remember
- Encrypted traffic content can't be read.
  - WPA2 decryption needs the password plus each device's connection handshake. WPA3 can't be decrypted passively ([Wireshark wiki](https://wiki.wireshark.org/HowToDecrypt802.11)).
- **Data used per device** needs router support, because traffic doesn't pass through the laptop.
- Phones with private WiFi addresses show up as unknown makers.
- Devices with built-in encrypted DNS can bypass DNS blocking.
- A laptop acting as the DNS server must stay on and at home. Start with a few test devices.

### Existing projects (inspiration only, maintenance not verified)
- **Mature, but no built-in AI:** Pi-hole, AdGuard Home, NetAlertX, ntopng, SELKS, Security Onion
- **Small AI experiments:**
  - [pihole-llm-analytics](https://awesome.ecosyste.ms/projects/github.com%2Fliteobject%2Fpihole-llm-analytics)
  - [pihole-mcp-server](https://discourse.pi-hole.net/t/pihole-mcp-an-mcp-server-that-gives-ai-assistants-full-control-over-pi-hole-v6/85670)
  - [Network Guardian AI](https://devpost.com/software/network-guardian-ai)
  - [HookProbe](https://sourceforge.net/p/hookprobe/)

---

## 7. Dashboard artifact

- **URL:** https://claude.ai/artifact/Se96kaJxLERuE53TGSgcBJ (private to the user)
- **Slug:** `cfa3fa2e-a82e-4bf9-898c-04c005d9e2c9`
- **Live version at handoff:** `1796361301-b097`
- **Contents:**
  - Comparison board of the three technical options
  - Plain steps with good and weak points for each
  - Pineapple notes
  - The "Big" feature list in five phases
  - Sources
- **To edit it in a new session:** `read_artifact` with the slug to get the current HTML and version, then `edit_version` or `publish_version`.

---

## 8. Suggested next steps

1. Get answers to the open questions in section 5, starting with the **technical option** and **AI location**.
2. Write a short project plan (architecture, folder layout, Phase 1 tasks), with no code, and get approval.
3. Only after approval, start **Phase 1: adapter selection and device list**, working natively on Windows.
