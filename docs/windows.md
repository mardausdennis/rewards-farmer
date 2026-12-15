# Rewards Farmer on Windows

The desktop app runs on Windows 10 and 11 x64. You need Edge for tasks and WebView2 for the app. Microsoft can restrict accounts for automated activity

## First launch

[Start the app from source](../README.md#run-the-desktop-app). The app and CLI in the same checkout share settings and profiles. Finish any CLI run first

Look for **Connect your Microsoft account** in the English setup screen. Edge may sign in with your Windows account automatically, so check the name before continuing. This build only lets you add the first account

The app and the CLI installer can both schedule runs. Leave one schedule off for the same profile. New app setups use `trends` unless you already chose a search source

## Build an installer

The [build script](../app/packaging/build.ps1) packages a Git commit. Local edits and ZIP downloads wont work for this step. Use a checkout of `feat/windows-desktop-app`, Python 3.12 x64, Poetry 2 and Inno Setup 6

From PowerShell in a fresh checkout, run:

```powershell
$env:POETRY_VIRTUALENVS_IN_PROJECT = "true"
poetry env use 3.12
poetry install --with app,build
.\app\packaging\build.ps1 -Commit HEAD
```

The installer is unsigned. A matching SHA256 checksum verifies the file, not the publisher. Windows may block it

Run `RewardsFarmer-<version>-windows-x64-Setup.exe` under your own account. Setup offers WebView2 if missing. Open **Rewards Farmer** from Start

## Where your data goes

Setup puts the binaries in `%LOCALAPPDATA%\Programs\RewardsFarmer`. Profiles, logs, `.env`, the driver cache and `app-prefs.json` live in `%LOCALAPPDATA%\RewardsFarmer`

Wait for the current run to finish and quit the app before updating. Uninstall keeps the data folder

The separate [CLI installer](../install.ps1) downloads upstream `main` by default. It uses `%LOCALAPPDATA%\rewards-farmer` and can register a daily `rewards-farmer` task

Removing the folder alone leaves the task behind. Check Task Scheduler as well as Start if you retire that copy

## Schedule and notifications

Change these in Settings or in the app's `.env`. The [settings code](../app/rfapp/settings.py) maps each field to its key

| Key | Default | Effect |
| --- | --- | --- |
| `REWARDS_SCHEDULE_MODE` | `automatic` | Check within a window, use `fixed` for one time or `manual` for no task |
| `REWARDS_SCHEDULE_WINDOW` | `09:45-21:45` | Local time |
| `REWARDS_SCHEDULE_CHECKS` | `4` | Checks per window, 1 to 12 |
| `REWARDS_SCHEDULE_TIME` | `09:45` | Fixed time |
| `REWARDS_SCHEDULE_DAYS` | All days | Comma-separated days from `mon` to `sun` |
| `REWARDS_SCHEDULE_RANDOM_DELAY` | `15` | Maximum delay in minutes, 0, 5, 15, 30 or 60 |
| `REWARDS_SCHEDULE_CATCH_UP` | `true` | Catch up a missed check |
| `REWARDS_SCHEDULE_ON_BATTERY` | `true` | Allow checks on battery |
| `REWARDS_MIN_POINTS` | `15` | Threshold for open points, 1 to 500 |
| `REWARDS_SKIP_TASKS` | Empty | Comma-separated task IDs from the settings code |
| `REWARDS_PAUSED_ACCOUNTS` | Empty | Account IDs to pause |
| `REWARDS_NOTIFY` | `always` | Use `errors` for failures only or `never` to mute |
| `REWARDS_WEBHOOK_URL` | Empty | Sends completion notices to an HTTPS endpoint. Keep the URL private |

## Browser windows

`REWARDS_HEADLESS=1` runs Edge without a visible window. The CLI can also switch Windows desktops, which briefly takes focus

`USE_VIRTUAL_DESKTOP=true` creates a desktop, `SWITCH_BACK_TO_MAIN_DESKTOP` controls the return and `SWITCH_BACK_DELAY_SECONDS` sets the delay. `CLEANUP_VIRTUAL_DESKTOP` closes the extra desktop on exit
