# FELFEL Friends Kit 2.0

**First read [UPGRADE.md](UPGRADE.md) for the 2.0 changes and master prompt.**

**Version:** 2026-12-03 | **Target:** personally owned or explicitly authorized Windows 10/11 laptops. This is a portable reproduction of the laptop-control layer, not a copy of an enrolled computer or a turnkey always-on agent.

## What to install first

1. Install Remote Desktop Commander in the [ChatGPT plugin directory](https://chatgpt.com/plugins) and connect using your own account. Provider guide: https://desktopcommander.app/mcp/chatgpt/.
2. On your Windows laptop, install [Node.js](https://nodejs.org/) 22.12+ and open PowerShell as your normal user. Check `node --version`. Run:

   ```powershell
   npx.cmd @wonderwhy-er/desktop-commander@latest remote
   ```

   Review the package/provider before execution. Match the verification code in the terminal to the browser; authorize only your own device. Keep the process running and laptop online/awake. To stop, press Ctrl+C. To remove enrollment, use https://mcp.desktopcommander.app/. See the [official device instructions](https://desktopcommander.app/help/devices/connect-computer).
3. On eligible ChatGPT accounts, open Plugins > Skills > Add > Upload from your computer. Upload **only** `skills/windows-laptop-operator/skill.zip` (not this whole kit). Review it and enable it. See [official Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt). If the UI is unavailable, use the prompts in `PROMPTS.md` with your connected app; this does not install a skill or change permissions.
4. Open a new chat; choose the skill if available. Copy Prompt 1 from `PROMPTS.md` and verify the selected device. Then create a disposable folder manually, e.g. `C:\Users\<your-user>\Documents\AI-Test`, and run Prompt 2. Do not test in system folders or sensitive projects.
5. (Optional) Upload the other three skill archives individually. Connect GitHub or other services only if you actually use them. They are separate tools, not required for laptop access.

## Optional local helper runtime

The main skill includes the Python and PowerShell source. To use it locally, extract the skill ZIP in an ordinary user-owned folder on your laptop, install Python 3.12+ and Git, and read `windows-laptop-operator/INSTALL.md` and `SECURITY.md`. The desktop helper needs Windows PowerShell 5.1 and an accessible interactive session. Python helpers use the standard library. No admin elevation or security-policy bypass is needed for these helpers.

From the extracted `windows-laptop-operator` directory:

```powershell
python --version
git --version
python -m unittest discover -s tests -v
python tools/privacy_scan.py
python tools/package_skill.py
python .\scripts\context_pack.py --root (Get-Location).Path
python -u .\scripts\operator_runtime.py --root (Get-Location).Path
```

For the last command, send one JSON line at a time, awaiting a response:

```json
{"id":1,"op":"hello"}
{"id":2,"op":"health"}
{"id":3,"op":"project_snapshot"}
{"id":4,"op":"shutdown"}
```

Expect protocol 1, the selected root, writes disabled, and successful shutdown. Follow INSTALL.md for a stable versioned runtime directory. Tell ChatGPT the verified local path privately. A tool must support retained stdin/stdout for a persistent task session; otherwise use the one-shot helpers. The runtime is not a remote server or background daemon.

### Source repository

Public original: https://github.com/felfel-aly/windows-laptop-operator (main). The bundled 2.0 operator archive contains the upgraded control plane and Swarm Console 2.0; the main source baseline is separate. The original repository has its own `INSTALL.md`, tests and `tools/package_skill.py`. Clone it only if you prefer the public baseline:

```powershell
git clone https://github.com/felfel-aly/windows-laptop-operator.git
Set-Location windows-laptop-operator
python -m unittest discover -s tests -v
python tools/privacy_scan.py
python tools/package_skill.py
```

The repository packager produces `dist/windows-laptop-operator.zip`.

### Optional SentinelX alternative

[SentinelX](https://sentinelx.app/) is another authorized remote execution agent. Open [its plugin information](https://openai.com/business/plugins/sentinelx/), install and connect it with your account, and use the provider's current Windows/per-user enrollment steps. Review the installer and allowlist. Do not add broad permissions or override Windows/workplace security restrictions. Enroll your own host only. Then ask: "List my SentinelX hosts, verify the selected host is operational, and perform a permitted read-only host-health check." A terminal connector is not automatically a screen-control connector. Do not route through an alternative to bypass a refusal or blocked action.

### Optional Swarm Console and local AI

The installed copy includes `Launch-Swarm-Console.cmd`, a Tk desktop dashboard, bounded device dispatcher and local Ollama planning probe. Read `references/swarm-integration.md`. The launcher was designed for the original Windows setup (Python 3.14); verify the Python path and dependencies locally before use. It can display local host health and optional pre-existing SideTap bridge state. The mobile bridges are **not** bundled or enrolled, and loopback endpoints do not reach other people's phones. The dashboard is optional and does not change the ChatGPT interface. Local Ollama, WSL2/Ubuntu, and Codex/OpenCode are optional separately installed environments, not required for the basic connection. No account, model, agent, or scheduler is automatically activated by these archives.

## Verification checklist

- [ ] Correct personal device online; no shared credentials or enrollment IDs.
- [ ] Read-only device and interpreter check passed.
- [ ] Disposable folder write/readback passed; no unrelated files changed.
- [ ] Skill upload accepted and applicable on this account; otherwise use prompts.
- [ ] Project root explicitly selected; preserve existing Git changes.
- [ ] Optional local runtime hello and shutdown checked.
- [ ] Optional desktop capability tested read-only; do not bypass secure desktops or foreground safeguards.
- [ ] For any scheduled work, verify an actual registered trigger and successful run, then test failure and stop/revocation paths.

## Security and limits

Only work on devices and folders the owner authorizes. Pair each user's own account. Do not share OAuth tokens, device identifiers, private keys, registry data, browser profiles, raw logs, screenshots, or personal project folders. Do not open inbound ports, disable antivirus/firewalls, change execution policy, grant blanket administrative rights, or hide persistence. Ask before destructive actions, private-data transfer, purchases, account/security changes, public publishing and consequential communications. A skill is instructions, not a permission grant; a prompt cannot override platform restrictions. All activity remains subject to connector policy, device availability, plan/usage limits and task scope.

**For friends who just want their AI to operate their PC: do Steps 1–4.** The rest is optional.
