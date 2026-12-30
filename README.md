# <img src="statsd/icon.png" width="36" alt=""> System Stats for Home Assistant

[![statsd version](https://img.shields.io/badge/statsd-0.8.0-0ea5e9)](statsd/config.yaml) [![License](https://img.shields.io/badge/license-MIT-22c55e)](LICENSE) ![Supported architectures](https://img.shields.io/badge/arch-amd64%20%7C%20aarch64-64748b)

Monitor your Home Assistant OS device from anywhere with [System Stats](https://system-stats.com). Check live resource usage, explore historical charts and set alerts for high CPU or memory usage.

[Dashboard](https://app.system-stats.com) · [Live demo](https://app.system-stats.com/demo/machine/api-01) · [Documentation](https://docs.system-stats.com)

## Features

- Track CPU, memory, disk usage and network traffic.
- Compare current readings with past performance.
- Receive notifications when a metric crosses a threshold.
- Start monitoring automatically after a reboot and stay signed in across updates.

## Installation

The app runs on 64-bit ARM and x86-64 devices. You can install it directly from Home Assistant without SSH.

[![Add this repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsystem-stats%2Fhome-assistant)

<details>
<summary>Add the repository manually</summary>

Open **Settings → Apps → Install app → ⋮ → Repositories** and add the following URL.

```text
https://github.com/system-stats/home-assistant
```

</details>

## Getting started

1. Install **System Stats** from the app store.
2. Enable **Start on boot** and start the app.
3. Open the **Log** tab and follow the authorization link.
4. Sign in to your System Stats account and approve the device.
5. Open [Machines](https://app.system-stats.com) to see your readings.

## Privacy and permissions

The statsd agent sends system metrics to System Stats. It shares the host network to read interface counters and runs with **Protection mode** enabled. It does not request access to your Home Assistant configuration or Docker socket.

Some drives and sensors may be unavailable inside the app container. [Read more about collected metrics and permissions](statsd/DOCS.md#what-the-app-monitors).

## License

[MIT License](LICENSE) © 2026 Serhiy Mytrovtsiy

The license applies only to the Home Assistant configuration and documentation in this repository.

The statsd binary and Docker image have separate licensing terms. The System Stats service is subject to its [Terms of Service](https://system-stats.com/terms). All rights to the System Stats logo and branding are reserved.
