# Deploying a loop (point Alfred at a project)

> **SUPERSEDED 2026-12-06:** the hourly driver LaunchAgent `ai.openclaw.pincer-loop-driver` is intentionally UNLOADED (owner decision, 2026-07-01) and its plist is no longer in `~/Library/LaunchAgents/` (dormant snapshot: `~/.openclaw/workspace/tools/pincer-local-config/`). Registered loops only run via `deploy.py run <name>` (manual) or `python3 tools/loop_driver.py`; re-loading the driver needs the owner's explicit go. → `memory/projects/pincer.md`

One command registers a project; the driver (LaunchAgent, hourly; currently unloaded, see above) runs it autonomously.

    # maintain a repo: fix open issues, ship bugfixes, PR features, every 6h
    python3 tools/deploy.py add --name myproj --mode fix \
        --repo owner/name --workdir /abs/clone --target all-issues \
        --schedule 6h

    # audit mode: find bugs, file them, fix them
    python3 tools/deploy.py add --name myproj --mode audit --repo owner/name --workdir /abs/clone --schedule 1d

    python3 tools/deploy.py run myproj      # fire once now (detached, Telegram)
    python3 tools/deploy.py list            # all deployed loops
    python3 tools/deploy.py disable myproj  # pause   (enable to resume)

Flags (`deploy.py add --help`; there is no `--autonomy` flag — autonomy is `auto` unless `--pr-only`): --pr-only (never auto-merge), --max-coders N, --budget-window 80 --budget-week 80 (halt usage %).
Schedule: manual | Nh | Nm | Nd | always.   The repo needs a `.pincer.toml` test_command.
Driver: ai.openclaw.pincer-loop-driver (StartInterval 3600). Runs only enabled+due loops; budget-gated; single-runner lock; reports on signals.
