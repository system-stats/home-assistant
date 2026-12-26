# Connect to System Stats

1. Enable **Start on boot** and start the app. Leave **Protection mode** enabled.
2. Open the **Log** tab and copy the authorization link into a browser. If the link expires, use the newest one in the log.
3. Sign in to System Stats and approve the machine.
4. Open [Machines](https://app.system-stats.com) and confirm that readings are arriving.

The app saves its credentials and machine identity in its private data directory. They survive restarts and updates. Removing the app and its data requires a new login. Keep authorization links and backups private.

## What the app monitors

The agent sends system metrics to System Stats. It shares the host network to read network interface counters. CPU, memory, disk and sensor readings depend on what Home Assistant exposes to the container. Some host drives and sensors may be missing.

The app does not request the Docker socket or access to your Home Assistant configuration. It cannot list or control other containers. Remote control is off by default.

If you previously ran statsd directly on the host, stop that agent before switching. The app registers as a separate machine.
