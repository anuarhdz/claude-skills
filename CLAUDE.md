# claude-skills

Source of truth for personal Claude Code skills, distributed as the `anuarhdz` plugin through the `anuarhdz-skills` marketplace. Both manifests live in `.claude-plugin/`. This repository is public.

## Conventions

- Each skill lives in `skills/<name>/SKILL.md`; `name` in the frontmatter matches the directory, in kebab-case.
- `description` says what the skill does and when to use it, since it is what triggers the skill.
- Keep `SKILL.md` focused; move long reference material to files in the skill's directory and link to them.
- Skills are self-contained: do not reference files outside their directory.
- Installed skills are namespaced: refer to them as `/anuarhdz:<name>`.
- Write skills in English.
- When adding, renaming or removing a skill, update the Skills list in `README.md`.
- Run `claude plugin validate .` before committing.

## Public repository

When importing a skill from a project, remove secrets, client names, internal hosts and absolute personal paths before committing.
