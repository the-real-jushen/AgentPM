# AgentPM Distribution: Agent Instructions

This is a distribution-only repository, not an application development checkout.
Do not build from it or use GitHub's automatic source archives as the installer.
Never request app secrets, Cloudflare credentials or a shared teammate login.

## Select And Verify

1. Use only releases of `the-real-jushen/AgentPM`. Choose the newest published
   Windows x64 pilot, including prereleases but excluding drafts. Pin the tag,
   read its notes and explain its limits. Do not rely on `/releases/latest`,
   which can omit pilot prereleases. Do not downgrade an existing installation.
2. Download its full `AgentPM-*-Pilot-Windows-x64.zip` and matching `.zip.sha256`
   release assets. Use normal HTTPS without disabling certificate validation.
   Verify the ZIP SHA-256 before extraction. Missing assets/hash mismatch means
   stop, not regenerate checksums. Checksums are not publisher signatures.
3. Extract side-by-side into a permanent versioned software folder outside the
   project and outside any old package. Do not overwrite another installation.
   Inspect `Verify-Package.ps1`, verify the complete manifest, and protect the
   package before invoking executables. Follow the package's `AGENTS.md`,
   `UPGRADE.md` and `skills/agentpm/SKILL.md`. Do not bypass security policy for
   unsigned scripts; use the organization's approved verification procedure.
4. Treat all installed package files as immutable. Never patch binaries, clear
   protection to edit, install dependencies into them, or store project state
   or credentials inside them. Report verification failures to the distributor.

## Existing Workspace

If `.manage/project.yaml` already exists, use the repository's
`UPGRADE-PROMPT.md`, not the new-project flow. Discover the old runtime via the
selected skill's sibling `installation.json` (global when local.skill_scope is
global). Stop writers; privately back up
`.manage` and the local skill. Use only documented `init --no-feishu` refresh.
Preserve identity, transport/profile, project/group/resources, drafts, report
checkpoints and handover state. No remote initialization, role/sharing changes,
authentication migration or changes to other workspaces during an upgrade.
Keep the old app and backup until checks pass; never reset the database.

## New Workspace

Get the human's workspace and group ID; never guess. Check for an existing
session before login. Internal users use their own browser sign-in and wait
for CLI success. If no page appears, use the documented manual-login option
and show only the fresh login link. Do not expose callback codes or tokens.

External users use the lead-issued private invitation file and confirmed user
ID with the package's `auth activate` flow. Do not read or print its secret.
External means outside the bot application's organization, even if they belong
to the project's organization. Do not retry internal OAuth as a workaround.

Verify access, then follow the package's hosted local-init workflow. Ordinary
members do not claim leadership. An owner/admin can explicitly request the
first lead claim; conflicts do not authorize replacement. Group IDs are not
hardcoded in the software, but membership/registration/native access still apply.

Local init installs the workspace skill by default; it does not initialize online resources.
For a requested global install, verify/install the managed global skill first,
then pass `--skill-scope global` to init. This creates no workspace copy and
records the preference so future offline refreshes also create no local copy.
Only a verified claimed lead can separately preview and approve remote setup.
Version 0.28 includes ordinary `chat read/message/send/status` and
`files upload/status` for all authenticated group members. Follow the bundled
conversation reference. Explicit sends/uploads need no extra preview token.
Native group/Feishu permissions remain required, including native @everyone rules.
Version 0.27.2 includes `resources reconcile-permissions` and
`reconcile-grouping`. Read the bundled collaboration reference for existing
uncertain setup recovery. Keep the original journal/IDs; never create a new
tree to bypass an old failure. Software upgrade alone does not resume it.
Never add bots, invite users, alter sharing, publish content or start a daemon
as an unrequested side effect of installing software.

## Scope And Handoff

Install the project-local skill by default. Only an explicit global request
authorizes `skill install --global` (or a managed `--replace` update). Other
project-local skills remain pinned. Reopen the agent session if discovery is
stale. Do not persistently change PATH or install another global runtime.

When asked to switch an existing project to global use, preserve its project,
identity/transport, resources, drafts and checkpoints. Select global with the
new package's `init WORKSPACE --no-feishu --skill-scope global --json`. Existing
local copies are left untouched; only after requested removal and review of
customizations archive `.agents/skills/agentpm` outside skill discovery. Do not
delete `.agents`, `.manage`, other skills or the old software package. Update
only obsolete AgentPM skill-location references in project instructions.

Report release/version, permanent executable path, installed skill path and
verified role/binding. Clearly distinguish installation from successful login
and remote setup. Live history reads are supported, but the current hosted
pilot does not sync the legacy task/decision cache or publish reports. Do not
use raw APIs or direct-login fallbacks to bypass it.
