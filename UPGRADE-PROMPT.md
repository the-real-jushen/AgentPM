# Reusable AgentPM Upgrade Prompt

Use this same prompt from any initialized project workspace. The public
repository distributes software and instructions only; project access still
requires the appropriate Feishu identity and AgentPM role.

## Copy This Prompt

> Upgrade AgentPM in the current project using releases from
> `https://github.com/the-real-jushen/AgentPM` only. Discover the current installation
> from this project's selected AgentPM skill and its sibling `installation.json`.
> If `.manage/project.yaml` records `local.skill_scope: global`, use the global
> record and preserve that selection; do not recreate a project-local copy.
> Explain that updating this shared global skill affects all global-selected
> projects. If a shared update was not requested, obtain approval first; do not
> silently switch to local or claim a new runtime while retaining the old one.
> Select the newest published Windows x64 pilot release (including prereleases,
> excluding drafts), pin its exact tag, and read its release notes. Do not
> downgrade or reinstall a matching version unnecessarily.
>
> Download the matching AgentPM ZIP and `.sha256` asset from that exact release,
> using my normal GitHub authentication if required. Never ask me to paste a
> token or copy credentials into the project. Verify SHA-256 before extraction;
> extract into a new permanent versioned app folder, outside this project and
> outside the old package. Verify the package manifest and follow its `AGENTS.md`
> and `UPGRADE.md`. Checksums detect changes; they are not publisher signatures.
>
> With AgentPM writers stopped, make a private backup of `.manage` and the local
> skill. Upgrade only this workspace's software/skill using the new package's
> documented offline refresh. Preserve the group, identity, authentication
> transport/profile, resource bindings, drafts, report checkpoints and handover
> state. Do not initialize or migrate remote resources, change roles/sharing,
> publish to Feishu, or change another project's installation.
>
> Leave the global skill unchanged unless I explicitly request a global update.
> Keep the old package and backup. If this workspace is not initialized, stop
> and tell me rather than guessing a group or creating a project. Report the
> release tag, old/new versions, runtime path, workspace skill path and whether
> the preserved project bindings/data checks passed. Stop on verification or
> compatibility failure; do not patch either installed package.

## Optional Global Update

Add: "Also update my managed global AgentPM skill from the same verified
package. Do not change other project-local skill copies."

To switch this project too, add: "Select global use with the verified package's
`init --no-feishu --skill-scope global`. Review customizations and archive only
this project's local AgentPM skill outside skill discovery; preserve all other
project state and update stale AgentPM skill-location instructions."

## Release Access

The ZIP is public; downloading it requires no App Secret or Cloudflare key.
Public releases do not make the hosted AgentPM service anonymous: its
identity/group/role checks still apply. Never upload project backups, personal
invitations or credentials to this repository.
