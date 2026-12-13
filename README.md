# AgentPM

Manage a Feishu project through Codex or another coding agent. Leads review and
publish tasks/design decisions; members prepare concise progress reports.

**Windows x64 pilot.** This repository contains installation instructions and
release downloads, not the application source.

Version 0.28.1 adds renewable internal sign-in and small-file upload diagnostics.
Version 0.28.0 adds normal group conversation, @member/@everyone, live history
and selected-file/ZIP uploads for every verified member. Explicit requests need
no second approval ceremony. Update a managed global skill once for all projects
already configured to use it; project-local copies need their own refresh.

## Install With Your Agent

Open your existing project folder in your agent and paste:

> Read https://github.com/the-real-jushen/AgentPM/blob/main/AGENTS.md and install
> AgentPM for this workspace from its newest published Windows x64 pilot release.
> My Feishu group ID is `oc_REPLACE_ME`. Verify the download before running it.
> Keep the app outside this project. Ask before claiming leadership or creating
> anything in Feishu. Do not ask me for an App Secret or Cloudflare credentials.

Replace the group ID. Internal users sign in with their own Feishu account.
External collaborators need a **private personal invitation from the lead**;
give your agent its file path and confirmed user ID, not its secret contents.
Being in the group alone does not enable the app's organization-only login.

No Python, Node or always-on daemon is needed. A workspace may contain zero,
one or several Git repositories. Software is public; project access is not.

## Everyday Requests

| Role | Ask your agent |
| --- | --- |
| Owner/admin | "Claim AgentPM leadership for this group." |
| Lead | "Initialize our project folders and Kanban. Show the plan first." |
| Lead | "Invite this external member" / "Make this member a deputy." |
| Lead/deputy | "Draft tasks with assignees, deadlines and acceptance criteria." |
| Lead/deputy | "Extract a design decision. Show me before publishing." |
| Member | "Draft my progress report with a short TL;DR." |
| Everyone | "Read the group, reply and @ these people, or upload this file." |

Published project resources stay together in one project folder. Native Feishu
bot admission and file permissions still apply, including in external groups.
Deputies cannot appoint other deputies. New remote writes require review.

**Pilot limits:** legacy task/design synchronization and report publication
are not available yet. Live group reads are available through `chat read`.
Reports can be drafted locally and posted manually.
Existing direct-login projects keep their existing workflow during upgrades.

## Upgrade Any Project

Use this prompt in each existing workspace:

> Follow https://github.com/the-real-jushen/AgentPM/blob/main/UPGRADE-PROMPT.md
> to upgrade AgentPM in this workspace. Preserve its project data, Feishu
> bindings and authentication method. Do not change anything in Feishu.

Skills are project-local by default. Add "Also install/update my managed global
AgentPM skill" to opt in globally; other project-local copies stay unchanged.

For a new project using the global skill, add: "Install the skill globally and
initialize this project with `--skill-scope global`; do not create a local skill."
The choice is remembered for later refreshes. Project `.manage` data stays local.
For an existing project, ask to select global offline and archive only its local
AgentPM skill after reviewing customizations; preserve all project bindings/data.

## Downloads And Safety

[Releases](https://github.com/the-real-jushen/AgentPM/releases) include pilot
prereleases. Download the full Windows x64 ZIP and its matching `.sha256` file,
not GitHub's automatic "Source code" archive. Check the ZIP checksum, then
verify the extracted package manifest before running the app. Keep the whole
extracted folder together and unchanged.

No App Secret, Cloudflare key or personal login is required to download.
Never post credentials, project backups or invitation files to this repository.
Executables are unsigned; checksums detect changes, not publisher identity.

Agents: [installation guide](AGENTS.md). Existing users:
[upgrade prompt](UPGRADE-PROMPT.md). Details: release notes for the selected tag.

See release-notes/v0.28.1.md for verification limits. Live token renewal and a successful real file upload remain unverified.
