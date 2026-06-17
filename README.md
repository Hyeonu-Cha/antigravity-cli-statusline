# Antigravity CLI Status Line

A highly polished, premium terminal status line for the Antigravity CLI (`agy`) that provides deep real-time visibility into the model, git repository status, execution state, security permissions, and resource constraints.

![Antigravity CLI status line preview](assets/statusline-preview.png)

## Features

This status line is organized into a clean, information-dense two-row layout:

### Row 1: Session & Security Context
* 🤖 **Active Model**: Highlights the active LLM (e.g., `Gemini 3.5 Flash (Low)`) in bold yellow.
* 📁 **Workspace / Project & Git Branch**: 
  * Automatically detects if you are in a git repository.
  * Displays the parent project folder name (green) and the active git branch name (cyan, e.g., `📁 multi-review (main)`).
  * Appends the relative subdirectory path if you navigate into a nested folder (e.g., `📁 multi-review (main) · ./antigravity-statusline`).
* ⏳ **Agent State & Live Execution Timer**: 
  * Displays the active state: `Idle`, `Waiting`, or `Working`.
  * While the agent is in the `Working` state, a live running execution timer (updated every 1 second) tracks how long the current step has been running (e.g., `Working (12s)`).
  * Shows the overall session elapsed duration (e.g., `Elapsed: 2m 15s`).
* 🔒 **Sandbox Mode**: Detects sandbox parameters and displays a security badge: `🔒 Sandbox` (restricted environment) or `🔓 Host` (unrestricted local access).
* 🛡️ **Approval Mode**: Detects if `--dangerously-skip-permissions` is set, showing `⚡ Auto-Approve` (high-risk auto-execution) or `🛡️ Require Approval` (prompt before running commands or edits).

### Row 2: Resource Metrics & Tips
* 📊 **Context / Token usage**: Prints remaining context percentage with color-coded alerts (Green >= 50%, Orange >= 20%, Red < 20%), alongside session token totals (e.g., `Context 92% left (↑85k ↓15k 100k tok)`).
* ⬡ **Live Model Quota**: Automatically syncs with the local `language_server` process to fetch your real-time model quota and display the reset countdown (e.g., `⬡ Quota: 40% · reset 1h 21m`).
* 💡 **Interactive Tips**: Displays rotating CLI utility tips and keyboard shortcuts (stable for >= 3 seconds, rotating on idle intervals).

---

## Preview

```text
Gemini 3.5 Flash (High) │ 📁 multi-review (main) · ./antigravity-statusline │ Working (14s) │ 🔓 Host │ 🛡️ Require Approval │ Elapsed: 2m 15s
  Context 87% left (↑45k ↓8k  53k tok) │ ⬡ Quota: 74% · reset 4m │ 💡 Use /goal for complex, multi-step tasks that need deep focus.
```

---

## Installation

### Prerequisites
* Python 3.8 or higher installed on your system.

### One-Line Install
Run the following command in your terminal:
```bash
git clone https://github.com/Hyeonu-Cha/antigravity-cli-statusline.git /tmp/antigravity-statusline && /tmp/antigravity-statusline/install.sh
```

### Manual Install
1. Clone the repository:
   ```bash
   git clone https://github.com/Hyeonu-Cha/antigravity-cli-statusline.git
   cd antigravity-cli-statusline
   ```
2. Run the install script:
   ```bash
   ./install.sh
   ```
3. Restart your terminal or start a new `agy` session.

---

## Configuration & Environment

The installer configures this script in your global settings (`~/.gemini/antigravity-cli/settings.json`) under the `statusLine` command parameters.

The behavior can be customized using the following environment variables:
* `AGY_QUOTA_REFRESH_INTERVAL_SECONDS`: How often to query the local API for model quota usage (default: `30` seconds).
* `AGY_QUOTA_MAX_AGE_SECONDS`: Maximum cache age before a manual `/usage` sync is recommended (default: `900` seconds / 15 minutes).

---

## Uninstallation

If you ever wish to remove the status line:
```bash
cd antigravity-cli-statusline
./uninstall.sh
```
This will cleanly delete the scripts from `~/.antigravity` and safely restore your original `settings.json` from backups.
