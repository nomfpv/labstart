<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/hero-still.webp">
  <img src="docs/hero.webp" alt="labstart, a new tab that knows your homelab" width="100%">
</picture>

<br>

<img src="docs/parts.webp" alt="the four parts: new tab with homelab boxes, toolbar icon, site chip, alerts" width="100%">

<p align="center"><img src="docs/new-tab.png" alt="the new tab in demo mode" width="86%"></p>

### Feed it anything

<img src="docs/sources.webp" alt="a JSON answer from your server, its fields mapped to rows in the new tab" width="100%">

Add a source, press **test source**, pick the fields. Every value can turn yellow or red at a limit you set.

### Install

[**Download the zip**](../../releases) and extract it, open `chrome://extensions` (in Helium `helium://extensions`), turn on
**Developer mode**, click **Load unpacked** and pick the folder. **Demo mode** in the settings fills everything with fake data.

<details>
<summary><b>build it yourself</b></summary>
<br>

With Node 24, then load `dist/chrome`:

```sh
npm ci
npm run build
```

</details>

<details>
<summary><b>how each part behaves</b></summary>
<br>

<p align="center"><img src="docs/site-chip.png" alt="site chip expanded" width="420"></p>

Open **labstart** in the top right of the new tab or **settings** in the toolbar popup to configure it. **Demo mode** fills everything with fake data, **simulate outage** shows the alert line and a notification.

- **New tab:** `homelab`, `net` and `claude` boxes with sparklines. Pick which boxes show, their order and which source feeds each row.
- **Toolbar:** the icon shows one value of your choice (for example the server temperature) and turns yellow or red when a check is bad. Click it for all boxes and a list of your other extensions: open their settings or switch them on and off.
- **Site chip:** click **enable website overlays** first. It shows address family, ASN, protocol and time to first byte. It stays faint, moves out of the way when the pointer comes near (move along the bottom edge of the window to reach it), hides while scrolling, in fullscreen and on video sites. Click it for details. **Alt+Shift+S** toggles it everywhere, and each site can be switched off.
- **Alerts:** when a check turns bad, a 2 px line appears along the top of web pages and one notification is sent per state change, at most once every 10 minutes per state.

</details>

<details>
<summary><b>sources in detail</b></summary>
<br>

Under **sources**, click **add source**, then **test source** to see the raw response and the mapped values. **save** asks for access to the source's host.

- **Custom JSON:** URL, optional header (`Authorization: Bearer …`), fields with dot paths (`cpu.temperature`, `disks[0].used`), unit and warn/crit thresholds. Arrays can be counted, booleans become yes/no, and values like `"3 of 5"` or `"3/5"` are read as a fraction (thresholds then use the percentage). Two separate paths work too, with **part / total**.
- **Uptime Kuma** status page, **AdGuard Home** (basic auth), **own egress** IPv4/IPv6 via Cloudflare's trace endpoint, **Claude usage** (unofficial, off by default).

Example: for `{"cpu":{"temperature":57},"tunnels":"3 of 3"}` from `http://192.0.2.10:9000/stats`, add the fields `cpu.temperature` (unit `°C`, warn `70`, crit `85`) and `tunnels` (crit `99`, direction below).

Private `http://` addresses work once access to the host is granted. In Chromium 158 no extra Local Network Access prompt appeared for the extension.

</details>

<details>
<summary><b>privacy and permissions</b></summary>
<br>

Requests only go to the sources you configure. Credentials stay in local extension storage and are left out of exports. The chip uses the IP and timing the browser already has, without extra requests to the site. Optional, off by default: ASN lookup sends visited sites' IPs to RIPEstat, reverse DNS asks Cloudflare DNS for a site's PTR name when you open the details box. The new tab contacts Open-Meteo for weather and your task provider if you use one.

Permissions: `storage`, `alarms` (polling), `notifications`, `webRequest` (main-document IP, read only), `scripting` (overlays), `management` (extension list in the popup). Website access and source hosts are optional and asked for when needed.

</details>

<sub>Based on [re-start by refact0r](https://github.com/refact0r/re-start) · MIT, see [LICENSE](LICENSE)</sub>
