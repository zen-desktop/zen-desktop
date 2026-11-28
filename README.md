<div align="center">

<p>
  <picture>
    <img src="assets/appicon.png" alt="Zen's Blue Shield Logo" width="150" />
  </picture>
</p>

<h3>
  Zen: Your Comprehensive Ad-Blocker and Privacy Guard
</h3>

<blockquote>
There is, simply, no way, to ignore privacy. Because a citizenry’s freedoms are interdependent, to surrender your own privacy is really to surrender everyone’s.

Edward Snowden, Permanent Record

</blockquote>

</div>

Zen is an open-source system-wide ad-blocker and privacy guard for Windows, macOS, and Linux. It works by setting up a proxy that intercepts HTTP requests from all applications, and blocks those serving ads, tracking scripts that monitor your behavior, malware, and other unwanted content. By operating at the system level, Zen can protect against threats that browser extensions cannot, such as trackers embedded in desktop applications and operating system components. Zen comes with many pre-installed filters, but also allows you to easily add hosts files and EasyList-style filters, enabling you to tailor your protection to your specific needs.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Zen-amd64-installer.exe](../../releases) | Run installer → launch Zen |
| **Windows ARM64** | [Zen-arm64-installer.exe](../../releases) | Run installer → launch Zen |
| **Linux x64** | [Zen-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Intel** | [Zen-amd64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Apple Silicon** | [Zen-arm64.dmg](../../releases) | Open DMG → drag to Applications |

Unsure which Windows version to download? Click on 'Start' and type 'View processor info'. The 'System type' field under 'Device specifications' will tell you which one you need.

During the first run, Zen will prompt you to install a root certificate. This is required for Zen to be able to intercept and modify HTTPS requests. This certificate is generated locally and never leaves your device.

On Linux, automatic proxy configuration is currently only supported on GNOME- and KDE-based desktop environments.

## Screenshots

<table>
  <thead>
    <tr>
        <th>Request history</th>
        <th>Filter list manager</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Request history shows all requests blocked by Zen. Each request can be inspected to see which filter and rule blocked it.
      </td>
      <td>
        Zen comes with many pre-installed filters. You can also add your own by providing a URL to a hosts file or an EasyList-style filter.
      </td>
    </tr>
    <tr>
      <td align="center" valign="top">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/main-dark.png">
          <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/main-light.png">
          <img alt="Screenshot of Zen's Home screen showing blocked network requests. One entry details a blocked request to a Marketo tracking script from politico.com, with several other advertising and analytics domains listed below. Navigation tabs and a Donate button appear at the top, and a blue Stop button is visible at the bottom." src="assets/screenshots/main-light.png">
        </picture>
      </td>
      <td align="center" valign="top">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/regional-dark.png">
          <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/regional-light.png">
          <img alt="Screenshot of Zen's Filter lists screen showing a regional category with multiple ad-block filter lists from different countries. Each list includes a name, a source URL, and toggle switches indicating whether it is enabled." src="assets/screenshots/regional-light.png">
        </picture>
      </td>
    </tr>
  </tbody>
</table>

## License

This project is licensed under the MIT License. Some code and assets included with Zen are licensed under different terms.
