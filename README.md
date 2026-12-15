# Rewards Farmer for Windows

Rewards Farmer runs Microsoft Rewards tasks in Edge. Microsoft can restrict your account for automating them

This branch is the 0.1.0 source. The current app and its Setup are in [rewards-farmer-app](https://github.com/mardausdennis/rewards-farmer-app/releases/latest)

## Run the desktop app

[Download this branch](https://github.com/mardausdennis/rewards-farmer/archive/refs/heads/feat/windows-desktop-app.zip) and unzip it. Skip `install.ps1`, it sets up the CLI from upstream `main` and not this app

Use Windows 10 or 11 x64 with Edge, WebView2, Python 3.12 x64 and Poetry 2. Open PowerShell next to `pyproject.toml`

```powershell
poetry env use 3.12
poetry install --with app
poetry run python app/launcher.py --version
```

The last line prints `0.1.0` on this branch. Start the app from the same folder:

```powershell
poetry run python app/launcher.py
```

On a fresh install the first screen asks you to connect a Microsoft account. Edge can pick up the one you use for Windows, so check the name before you continue

## Already running the command line version?

The app has its own [schedule](docs/windows.md#schedule-and-notifications). Pick **Manual** if you already have a daily task for that profile or both will try to run it

To see whats left without doing the tasks, use [the CLI check](docs/setup.md#check-whats-open). [Docker](docs/setup.md#docker) has its own sign-in

## If Edge wont start

[Check the driver and logs](docs/setup.md#if-edge-wont-start). Report app problems in [rewards-farmer-app](https://github.com/mardausdennis/rewards-farmer-app/issues)

[MIT](LICENSE)
