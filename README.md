# claude-skills

Personal collection of [Claude Code](https://code.claude.com/docs/en/skills) skills, packaged as a plugin. This repository is both the marketplace (`anuarhdz-skills`) and its only plugin (`anuarhdz`).

## Install

### Local sessions

```bash
claude plugin marketplace add anuarhdz/claude-skills
```

```bash
claude plugin install anuarhdz@anuarhdz-skills
```

### Cloud sessions

Plugins installed locally do not load in cloud sessions. Add this repository as a marketplace at [claude.ai/customize/plugins](https://claude.ai/customize/plugins), add the `anuarhdz` plugin, then start a new session.

## Use

Skills are namespaced by the plugin: `/anuarhdz:<skill-name>`.

## Structure

```text
.claude-plugin/marketplace.json   Marketplace catalog
.claude-plugin/plugin.json        Plugin manifest
skills/<skill-name>/SKILL.md      One directory per skill
templates/skill/                  Starting point for new skills
```

A skill can also include supporting files, such as `references/`, `scripts/` or `templates/`, inside its own directory.

## Develop

Create a skill from the template:

```bash
cp -R templates/skill skills/my-skill
```

Try the working copy without installing it:

```bash
claude --plugin-dir .
```

Validate the manifests and skills:

```bash
claude plugin validate .
```

After pushing, update the local installation:

```bash
claude plugin marketplace update anuarhdz-skills
```

```bash
claude plugin update anuarhdz@anuarhdz-skills
```

## Skills

| Skill | Description |
| --- | --- |
| [`new-tanstack-start`](skills/new-tanstack-start/SKILL.md) | Create a TanStack Start app with Vite+, pnpm, shared oxfmt and oxlint configs, ui-sdk, cn and VS Code settings; optionally as a Cloudflare Worker |
| [`pr`](skills/pr/SKILL.md) | Write PR bodies, publish evidence as PR artifacts, and split large changes into stacked PRs |
