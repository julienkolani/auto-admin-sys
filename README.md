# Auto Admin Sys

An automated infrastructure monitoring tool that watches systemctl services and Docker Compose stacks, restarts them on failure, and sends status reports to a Rocket.Chat channel every 4 hours. All monitored targets and notification settings are defined in a single configuration file.

## Features

- Monitors systemctl services and restarts them at configurable intervals
- Monitors Docker Compose stacks and ensures containers remain running
- Executes arbitrary shell commands on a schedule
- Sends periodic status reports to Rocket.Chat via a bot account
- Multithreaded: each monitored target runs in its own thread
- Fully config-driven via `autoadmin.conf`

## Tech Stack

- Python 3
- Rocket.Chat API (rocketchat Python client)
- systemctl (Linux service management)
- Docker Compose

## Setup

1. Install dependencies:
   ```bash
   pip install rocketchat-API
   ```
2. Edit `autoadmin.conf` with your Rocket.Chat credentials, service names, and Docker Compose paths (see configuration section below).
3. Run the script:
   ```bash
   python autoadmin.ipynb
   # or convert to .py first:
   jupyter nbconvert --to script autoadmin.ipynb
   python autoadmin.py
   ```

## Configuration

Edit `autoadmin.conf` before running. Replace all placeholder values:

- `notify_bot_username` / `notify_bot_password`: Rocket.Chat bot account credentials
- `notify_user_list`: comma-separated Rocket.Chat user IDs to notify
- `notify_domain`: your Rocket.Chat server URL (e.g. `http://your-server:3000/`)
- Each `[service*]` section defines a systemctl service to monitor
- Each `[composeservice*]` section defines a Docker Compose stack to monitor
- Each `[custom_config*]` section defines a shell command to execute on a schedule

**Note:** Do not commit real credentials. Keep `autoadmin.conf` private or use environment variables.
