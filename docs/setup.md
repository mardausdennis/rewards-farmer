# Set up the command line version

For [Docker](#docker), skip the Python install. For the Windows desktop app, [start here](../README.md#run-the-desktop-app)

For the CLI on Windows, extract the branch ZIP linked in the README. Use Python 3.12 and Poetry 2. Open PowerShell next to `pyproject.toml`

```powershell
poetry env use 3.12
poetry install
poetry run python src/main.py --help
```

Look for `--check-only` in the output. The help command doesnt open Edge

## Sign in once

You need Edge and a Microsoft Rewards account. Automating tasks can get your account restricted

Setup overwrites the `.env` file you select. If you only need to sign in again, use `poetry run python src/init-config.py --manage-accounts` instead

For a new setup run:

```sh
poetry run python src/init-config.py
```

Choose `trends` to skip model setup. Leave headless mode off so you can sign in

Edge remembers the English language setting and may sync browser data. Keep `data-dir` separate from your everyday profile

Name the profile, then sign in to Bing and Rewards in the window that opens. Check which account Edge picked. Handle any consent prompts and close that window to let setup finish

## Check whats open

This opens Edge and reads your Rewards page without doing tasks. From the project root with your profile signed in, run:

```sh
poetry run python src/main.py --check-only
```

Edge reads the dashboard and closes. Press Enter if prompted

The run can say `checked` even if the page didnt load. Open the newest `.jsonl` file in `runs/`. Check `unreadable` in the `state` event before trusting the points

## Run tasks

Without `--check-only` the farmer can submit searches and complete tasks. Visual search uploads `visual_search.jpg` next to `pyproject.toml` by default. The farmer tries to fetch an image if the file is missing

Use a nonpersonal image or skip that task with `REWARDS_SKIP_TASKS=visual_search`

An unlocked quest can still run by itself below 15 points. An unreadable dashboard normally skips the run. `--run-if-unreadable` overrides that last check

To check first and skip small runs, use:

```sh
poetry run python src/main.py --only-if-open --min-points 15
```

| Option | What changes |
| --- | --- |
| No flags | Run tasks without checking the threshold |
| `--read-state` | Save the before and after readings |
| `--only-if-open` | Use `REWARDS_MIN_POINTS` or 15 unless you pass `--min-points` |
| `--unattended` | Exit without waiting for Enter |

## Profiles and searches

Each name in `REWARDS_ACCOUNTS` gets a folder under `USER_DATA_DIR`, normally `data-dir`. Leave the list empty for a single profile at the root

The farmer processes profiles in order. A failed profile doesnt stop the next one. A lock blocks overlapping runs

The setup wizard suggests `trends`. It uses public feeds and falls back to `nouns.txt` for daily searches if the feeds fail. With no `QUERY_SOURCE` set the [CLI defaults to `llm`](../src/queries.py)

For a local model, set `LLM_PROVIDER=local`, `LOCAL_LLM_BASE_URL` and `LOCAL_LLM_MODEL`. The endpoint must accept OpenAI-style requests

OpenRouter sends prompts to a third party and can cost money. Its settings are `LLM_PROVIDER=openrouter`, `OPENROUTER_MODEL` and `OPENROUTER_API_KEY`. Keep keys out of Git and bug reports

## Docker

Use Docker Compose v2 with Linux containers from the checkout root. The [Compose file](../docker-compose.yml) mounts `visual_search.jpg` from the host. A missing file can turn into a directory, so put a nonpersonal JPEG there before the first run

The container cant always read a profile from another operating system. Its sign-in screen shows your Microsoft session. Keep the port bound to `127.0.0.1` and use a machine you trust

Start the sign-in screen inside the container:

```sh
docker compose build
docker compose run --rm --service-ports signin
```

Open `http://localhost:6080` on the same machine. Close Edge inside that page after signing in. The container exits and `data-dir` keeps the profile

The next command runs tasks with `trends` by default:

```sh
docker compose run --rm rewards-farmer
```

## If Edge wont start

Close other windows using that profile. If Selenium cant locate the driver, set `MSEDGEDRIVER_PATH` to the matching driver executable. Use `EDGE_BINARY` for a nonstandard Edge location

Set `REWARDS_DRIVER_LOG` to a file path for driver startup errors. For a Python traceback set `REWARDS_FARMER_LOG_LEVEL=DEBUG`. `REWARDS_FARMER_LOG_FILE` also saves console output to a file

Remove account details, paths and secrets before sharing an excerpt
