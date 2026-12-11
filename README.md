# Home Assistant Apps

[![Open app repo on your Home Assistant instance][repo-badge]][repo-link]

[![CI](https://github.com/steiner-dominik/home-assistant-apps/actions/workflows/ci.yml/badge.svg)](https://github.com/steiner-dominik/home-assistant-apps/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/steiner-dominik/home-assistant-apps/badge)](https://scorecard.dev/viewer/?uri=github.com/steiner-dominik/home-assistant-apps)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%E2%9D%A4-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/steiner-dominik)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-donate-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/dominik_steiner)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dominik.st)

A [Home Assistant app repository](https://www.home-assistant.io/common-tasks/os#installing-a-third-party-app-repository)
maintained by Dominik Steiner.

## 🏠 Installation

1. Click the badge above, **or** add the repository manually:
   **Settings → Apps → App Store → ⋮ → Repositories** and enter

   ```text
   https://github.com/steiner-dominik/home-assistant-apps
   ```

2. Install an app from the store and follow its documentation tab.

## 📦 Apps

| App | Description |
| ------ | ----------- |
| [**⚡ Tesla Invoices**](ha-tesla-invoices/) | Downloads your Tesla charging & subscription invoices, with an analytics dashboard (monthly kWh/cost charts, price per kWh, CSV export) and optional email export. |
| [**🌡 Shelly Add-on Temperature Debug**](ha-shelly-add-on-temperature-debug/) | Troubleshooting view for DS18B20/DHT22 sensors on Shelly Sensor Add-ons: live status with failure guidance, wiggle test, history charts, CSV export, optional Prometheus metrics. |
| [**🏊 Shelly Pool Control**](ha-shelly-pool-control/) | Solar pool heating panel for a Shelly 2PM/1PM controller: monitoring, settings, history charts, notifications and backups — the safety-critical control loop runs on the Shelly itself. |
| [**💽 VMware Disk Health**](ha-vmware-disk-health/) | SMART and SSD health for VMware ESXi hosts: wear, data written, temperatures and error counters, with history charts, per-disk Home Assistant entities over MQTT and optional notifications. |
| [**📷 UniFi Protect Timelapse**](ha-unifi-protect-timelapse/) | Timelapse capture and archive watchdog for a UniFi Protect camera: live view, archive browser with gap detection, MP4/ZIP export, and health entities for camera reachability and archive freshness. |
| [**🧠 VMware Memory Tiering Report**](ha-vmware-memory-report/) | Memory collector for VMware vCenter with a trend report that shows whether NVMe memory tiering pays off: clusters ranked by active vs. consumed memory, the DRAM you would save, failover headroom, oversized VMs, and health entities. |

## 🧩 How this repository works

This repository only contains the app **manifests and documentation**. Each
application lives in its own repository —
[steiner-dominik/tesla-invoices](https://github.com/steiner-dominik/tesla-invoices),
[steiner-dominik/shelly-add-on-temperature-debug](https://github.com/steiner-dominik/shelly-add-on-temperature-debug),
[steiner-dominik/shelly-pool-control](https://github.com/steiner-dominik/shelly-pool-control),
[steiner-dominik/unifi-protect-timelapse](https://github.com/steiner-dominik/unifi-protect-timelapse),
[steiner-dominik/vmware-memory-report](https://github.com/steiner-dominik/vmware-memory-report)
and
[steiner-dominik/vmware-disk-health](https://github.com/steiner-dominik/vmware-disk-health)
— which publishes a prebuilt multi-arch Docker image to GHCR. The Supervisor
pulls that image directly (`image:` key in `config.yaml`) — installs are fast
and nothing is compiled on your Home Assistant machine.

Found a bug or have a feature request?

- **App behavior** → the application repository's issues
  ([tesla-invoices](https://github.com/steiner-dominik/tesla-invoices/issues),
  [vmware-disk-health](https://github.com/steiner-dominik/vmware-disk-health/issues),
  [shelly-add-on-temperature-debug](https://github.com/steiner-dominik/shelly-add-on-temperature-debug/issues),
  [shelly-pool-control](https://github.com/steiner-dominik/shelly-pool-control/issues),
  [unifi-protect-timelapse](https://github.com/steiner-dominik/unifi-protect-timelapse/issues),
  [vmware-memory-report](https://github.com/steiner-dominik/vmware-memory-report/issues))
- **Installation, app options, ingress** → [this repository's issues](https://github.com/steiner-dominik/home-assistant-apps/issues)

## 🏷️ Versioning & releases

Every app's `version` in its `config.yaml` is the CalVer release (`YYYY.M.N`, like
Home Assistant) of its application repository, and the Supervisor pulls exactly
that image tag. To ship an update: cut the release in the application repository
(**Actions → Release → Run workflow**), then bump `version` and the app's
`CHANGELOG.md` here in a pull request. CI
refuses a bump whose image tag does not exist yet.

## ❤️ Support the project

If these apps are useful to you, you can support their development:

- [GitHub Sponsors](https://github.com/sponsors/steiner-dominik)
- [Ko-fi](https://ko-fi.com/dominik_steiner)
- [Buy Me a Coffee](https://buymeacoffee.com/dominik.st)

## 📄 License

[MIT](LICENSE)

## ⚖️ Disclaimer

The apps in this repository are independent community projects. They are
**not affiliated with, endorsed by, sponsored by, or in any way officially
connected to any third party whose services they interact with — in
particular not with Tesla, Inc., Ubiquiti Inc., VMware or Broadcom Inc.** or any of their
subsidiaries. All product
names, trademarks and registered trademarks are property of their respective
owners.

This software is provided “as is” and without any warranty. Use at your own
risk.

[repo-badge]: https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg
[repo-link]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsteiner-dominik%2Fhome-assistant-apps
