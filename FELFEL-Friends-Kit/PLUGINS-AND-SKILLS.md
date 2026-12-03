# Relevant plugin and skill inventory

Snapshot: December 3, 2026. Scope: the FELFEL computer-control and engineering coordination system, not unrelated media, shopping or personal-account apps. A visible tool is not evidence that an account is authenticated or a capability is authorized. Friends must connect their own accounts.

| Component | Role | Observed status on original setup | Needed by friends? |
|---|---|---|---|
| Remote Desktop Commander | Local filesystem, terminal, process sessions | Device listed online, v0.3.3 | Yes (primary route) |
| SentinelX | Alternative host administration, scoped commands and files | Host listed operational, v0.23.33 | Optional |
| GitHub | Remote code, PRs, issues | Authenticated repository listing and source reads succeeded | Optional for code |
| ChatGPT Automations | Registered triggers and scheduled tasks | Actions exposed; actual task runtime not tested here | Optional |
| ChatGPT Space | Project pages and operating contracts | Actions exposed; not tested here | Optional |
| Notion | Project documentation and knowledge | Actions exposed; authentication not rechecked | Optional |
| Cortex Semantic Memory | Project decisions and knowledge | Actions exposed; authentication not rechecked | Optional |
| Supabase | Application/database projects | Actions exposed; authentication not rechecked | Optional |
| Google Drive | Cloud files, Docs, Sheets, Slides | Installed; authentication not rechecked | Optional |
| Gmail | Mail | Installed; authentication not rechecked | Optional |
| Google Calendar | Scheduling | Installed; authentication not rechecked | Optional |
| Plugin Creator / Plugin Management | Create private plugins, manage supported app permissions | Actions exposed; not tested here | Optional |
| Native Files | ChatGPT uploads/library | Available; not a laptop connector | Optional |
| Browser-related tools | Browser access where supported | Tool exposure is not live local browser access | Not required; OpenBrowser is deliberately excluded from this setup |
| Codex / OpenCode / Ollama / Ubuntu WSL2 | Optional local development and worker environment | Prior FELFEL configuration, not live-revalidated for this export | Not needed for basic control |

## Included custom skills

| Archive under `skills/` | Function | Provenance |
|---|---|---|
| `windows-laptop-operator/skill.zip` | File/terminal operations, context packs, guarded edits, Git, process management, Windows UIA, optional Swarm Console | Exact 51-file public-allowlisted installed source package |
| `orchestrating-chatgpt/skill.zip` | Tool routing, task ownership, authorization and verified execution | Portable adaptation of installed skill; private task/document IDs and project-specific rules generalized |
| `improving-chatgpt-capabilities/skill.zip` | Evidence-based tool/skill audits, bounded repairs, optional offline notification gate | Portable adaptation of installed skill; owner-specific restrictions generalized; helper's tested timezone remains America/New_York |
| `security-assurance-review/skill.zip` | Scoped security review, read-only preflight scanner and verified repairs | Installed reusable source package |

Other available standard skills include DOCX, PDFs, spreadsheets, slides, skill-creator and provider-specific skills (e.g. Google Drive/Docs/Sheets/Slides, Notion, Supabase). They are not prerequisites for PC control, and are not re-exported or impersonated here. Use the plugin/skills directory on each friend's account for provider-distributed skills.

## Sources and setup

- ChatGPT plugin directory: https://chatgpt.com/plugins
- Skill uploads and availability: https://help.openai.com/en/articles/20001066-skills-in-chatgpt
- Plugins documentation: https://help.openai.com/en/articles/20001256-plugins-in-chatgpt
- Remote Desktop Commander: https://desktopcommander.app/mcp/chatgpt/
- Device setup: https://desktopcommander.app/help/devices/connect-computer
- SentinelX: https://sentinelx.app/
- Public operator source: https://github.com/felfel-aly/windows-laptop-operator

## What is deliberately not transferred

Your original device enrollment, remote agent credentials, connected service credentials, personal schedules/automations, project repositories unrelated to the operator, browser profile, user data, financial systems, private operating contracts, registry state, and machine-specific worker configuration. The portable Overwatch-style prompt is a template, not the complete live Overwatch deployment. Each recipient must provide their own project roots, device names, authorizations and actual schedule configuration.
