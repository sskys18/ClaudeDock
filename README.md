# ClaudeDock

ClaudeDock is a macOS menu bar app for checking Claude and Codex usage. It reuses the current Claude Code login, can save and switch among Claude accounts, and can optionally rotate the active login when configured quota thresholds are reached.

It is a local status and account-switching utility, not an account-management service or a quota guarantee.

## What it shows

- The menu bar title displays the active Claude account's five-hour and seven-day utilization.
- The menu shows Claude and Codex usage side by side, with reset timing where available.
- Claude rows include saved accounts and the active account. Codex values come from local Codex or OMX session data rather than a separate Codex login flow.
- Manual refresh clears account backoff and requests fresh Claude usage data.

Claude usage is fetched using existing local Claude authentication. Codex usage is read from `.omx/metrics.json` and, when needed, recent `.codex` session rollout files. Codex values can be unavailable until local session data exists, and may reflect the last locally recorded state rather than a live server query.

## Install and run

Requirements: macOS 13 or later and Swift 5.9 or later.

From the repository root:

```sh
swift build
./scripts/install_launchagent.sh
```

The installer builds the app, places it in `~/Library/Application Support/ClaudeDock/bin/`, installs a per-user LaunchAgent, and starts it at login. It also updates `~/.codex/config.toml` with a Codex status-line setting. If an existing config changes, the script writes a timestamped backup first. Review the status-line change if you maintain that file yourself.

Check the LaunchAgent:

```sh
launchctl print "gui/$(id -u)/com.claudedock.ClaudeDock"
```

The app logs to `~/Library/Logs/ClaudeDock/`.

To uninstall the app binary and LaunchAgent:

```sh
./scripts/uninstall_launchagent.sh
```

Uninstall does not remove the saved Claude account bundles from Keychain, `~/.claude/claudedock.json`, or the Codex config change. Handle those separately if you intend to remove the associated data.

## Account workflow

1. Sign in to Claude Code with `claude /login` for the account you want to save.
2. In the ClaudeDock menu, choose **Save current login as...** and enter a label.
3. Use **Switch to <label>** under a non-active account to make it the current Claude Code login.

Account bundles are stored in macOS Keychain under services named `ClaudeDock Account <label>`. The active credential is written to the `Claude Code-credentials` Keychain slot and the active account ID is recorded in `~/.claude/claudedock.json`. If the legacy `~/.claude/.credentials.json` file exists, switching also updates that file.

Switching affects the next `claude` process. Already-running Claude Code sessions keep the token they loaded at startup. A stale refresh token may require running `claude /login` again and saving the account bundle again. MCP integrations can require their own re-authorization after an account change. For additional examples and recovery steps, see [`docs/account-switching.md`](docs/account-switching.md).

## Optional auto-rotation

Enable **Auto-rotate accounts** in the menu only if automatic account changes are desired. The default policy considers five-hour and seven-day remaining capacity, treats a five-hour reset within two hours as a refill, requires a 15 percentage point advantage for a candidate account, and enforces a ten-minute cooldown. Its threshold gate is 95 percent use in the five-hour window or 90 percent use in the seven-day window. Accounts at the seven-day cap are not useful rotation candidates.

Set `CLAUDEDOCK_AUTO_ROTATE=0` in the LaunchAgent environment to disable rotation regardless of the saved setting. Rotation updates the Keychain slot but does not interrupt existing Claude Code processes.

## Data and security boundaries

- ClaudeDock uses the macOS user's existing Claude authentication and stores additional saved account bundles in that user's Keychain. It can refresh OAuth credentials and write refreshed values back to the saved bundle and active login.
- Keep the macOS account private. Anyone who can use that account or access its Keychain may be able to use the saved Claude logins.
- Claude usage requires network requests using the existing Claude credentials. Codex usage is local-only and depends on available local session artifacts. Network failures, rate limits, missing files, or stale local data can produce missing or outdated values.
- Switching Claude accounts does not switch MCP service credentials, isolate projects, or change the identity in already-running Claude processes.
- The app does not submit prompts, manage subscriptions, change quota limits, or provide an authoritative billing record.

## Project files

- `ClaudeDock/UsageService.swift`: Claude usage retrieval and Codex local data loading.
- `ClaudeDock/AccountStore.swift` and `ClaudeDock/AccountSwitcher.swift`: Keychain account bundle storage and switching.
- `ClaudeDock/RotationPolicy.swift`: auto-rotation decision rules.
- `scripts/install_launchagent.sh`: build, install, LaunchAgent setup, and Codex status-line update.
- `scripts/uninstall_launchagent.sh`: remove the installed binary and LaunchAgent.

## License

MIT