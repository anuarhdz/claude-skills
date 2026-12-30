---
name: new-tanstack-start
description: Create a new TanStack Start app with Vite+, pnpm, shared oxfmt and oxlint configs, ui-sdk, cn and VS Code settings, and optionally configure it as a Cloudflare Worker. Use when asked to start, create or scaffold a new TanStack Start project or app, including a Cloudflare Worker with TanStack Start. Not for adding these tools to an existing project.
argument-hint: "[app-name] [with a Cloudflare Worker]"
---

# New TanStack Start app

Scaffold a blank TanStack Start app and apply the default toolchain. Follow the steps in order: later steps depend on files that earlier ones generate.

Request: `$ARGUMENTS`

Take the app name from the request, if it gives one. Run step 8 only if the user asked for a Cloudflare Worker, here or in their message.

## 1. Choose the target

Check that `vp` is available with `vp --version`. If it is missing, stop and point the user to https://viteplus.dev/guide/.

Run `ls -A` in the current directory. It counts as empty if it contains nothing, or only `.claude`, `.git` or `.DS_Store`.

| Current directory | App name | Target |
| --- | --- | --- |
| Empty | Not given, or same as the directory name | `.` |
| Empty | Different from the directory name | Ask whether to use this directory or create a subdirectory |
| Not empty | Given | New subdirectory with that name |
| Not empty | Not given | Ask for the name |

If the target subdirectory already exists and is not empty, stop and ask. Never delete files to make a directory empty.

## 2. Scaffold

Replace `APP_NAME` with the app name, or with `.` for the current directory:

```bash
vp create @tanstack/start --package-manager pnpm --no-interactive -- APP_NAME --blank -y
```

If the target is `.` and it contains `.claude`, `.git` or `.DS_Store`, append `--force` without asking; otherwise the generator refuses to run. It keeps the contents of `.claude`, the Git history and the remotes. Do not use `--force` in any other case.

Run every remaining command from the app's root. Then rename the agent instructions:

```bash
mv AGENTS.md CLAUDE.md
```

## 3. Configure formatting and linting

```bash
vp add -D github:askhalley/oxfmt-config @cloudflare/oxlint-config
```

Edit `vite.config.ts`. Add these imports:

```ts
import oxfmtConfig, { baseIgnorePatterns } from "@askhalley/oxfmt-config"
import cloudflareLint from "@cloudflare/oxlint-config/vite-plus"
```

Replace the generated `fmt` and `lint` keys with the ones below, and make sure `resolve` matches. Keep everything else the scaffold generated, including `staged` and `plugins`.

```ts
  fmt: { ...oxfmtConfig },
  lint: {
    extends: [cloudflareLint],
    // Oxlint only reads these two from the root config, not from `extends`.
    env: cloudflareLint.env,
    ignorePatterns: [...cloudflareLint.ignorePatterns, ...baseIgnorePatterns],
    jsPlugins: [{ name: "vite-plus", specifier: "vite-plus/oxlint-plugin" }],
    rules: {
      "vite-plus/prefer-vite-plus-imports": "error",
      // HTML requires `<meta charset="utf-8">`, so prefer the dashed form.
      "unicorn/text-encoding-identifier-case": ["error", { withDash: true }],
    },
    overrides: [
      {
        files: ["cloudflare.config.ts"],
        rules: { "import/no-namespace": "off" },
      },
    ],
    options: { typeAware: true, typeCheck: true },
  },
  resolve: { tsconfigPaths: true },
```

Replace the generated VS Code settings with the skill's template, which already includes the generated `routeTree.gen.ts` entries:

```bash
mkdir -p .vscode && cp "${CLAUDE_SKILL_DIR}/templates/vscode-settings.json" .vscode/settings.json
```

Only if the project uses Tailwind CSS, which `--blank` does not include, also add these keys to `.vscode/settings.json`:

```json
"files.associations": {
  "*.css": "tailwindcss"
},
"tailwindCSS.classFunctions": ["cn", "cva"]
```

## 4. Set up ui-sdk

1. Install the packages. If a release-age policy blocks the install, stop and ask the user instead of changing the policy.

   ```bash
   vp add @ui-sdk/react @ui-sdk/core
   ```

2. Import the default styles once.

   - **Without Tailwind CSS** (what `--blank` generates): add this import to `src/routes/__root.tsx`, the app's entry.

     ```ts
     import "@ui-sdk/core/web.css"
     ```

   - **With Tailwind CSS**: start the global stylesheet with these lines instead, in place of its own `@import "tailwindcss"`, so Tailwind's base styles don't reset them.

     ```css
     @import "@ui-sdk/core/layer.css";
     @import "tailwindcss";
     @import "@ui-sdk/core/web.css" layer(components);
     ```

3. Append this section to `CLAUDE.md`, after the `<!--VITE PLUS END-->` marker:

   ```md
   ## ui-sdk

   Before using ui-sdk, follow the `ui-sdk` skill if it's installed, and read `node_modules/@ui-sdk/react/docs/llms.txt`. To build a new component, also search `node_modules/@ui-sdk/react/docs/core.md` by heading, and read `rendering.md` next to it.
   ```

4. Install the ui-sdk skill in the project. Use `vp dlx`: `npx` fails here because the scaffold pins pnpm in `devEngines`.

   ```bash
   vp dlx skills@latest add vercel-labs/ui --skill ui-sdk --agent claude-code -y
   ```

## 5. Install cn and approve package skills

```bash
vp add cn
```

Import it directly with `import { cn } from "cn"`. Do not add `clsx`, `tailwind-merge` or a wrapper around them.

Then approve the agent skills that these packages provide, which pnpm leaves pending:

```bash
pnpm approve @cloudflare/oxlint-config @tanstack/react-router @tanstack/react-start
```

Leave `@ui-sdk/core` pending: its skill is already installed in step 4. Do not use `--all`, and do not approve any other package without asking.

## 6. Remove the `#/*` alias

The scaffold defines two aliases for `src`. Keep only `@/*`:

- In `tsconfig.json`, remove `"#/*": ["./src/*"]` from `compilerOptions.paths`. Keep `"@/*"`.
- In `package.json`, remove the `"#/*": "./src/*"` entry from `imports`, and the whole `imports` key if that leaves it empty.

If any file in `src` imports from `#/`, change it to `@/`.

## 7. Verify

Build first: it generates `src/routeTree.gen.ts`, and type checking fails without it.

```bash
vp build
```

```bash
vp check --fix
```

Both must pass. Fix the cause of any failure; do not disable rules or loosen the config to get a pass.

## 8. Configure a Cloudflare Worker (only if requested)

Skip this step unless the user asked for a Cloudflare Worker. Do not offer it or add it by default.

1. In `pnpm-workspace.yaml`, add `workerd: true` under the existing `allowBuilds` key. Without it, pnpm blocks the install script of the local Workers runtime and the setup stops halfway.

2. Install `cf` in the project and use that copy for the setup. An older global `cf` may not recognize the `lazyPlugins` wrapper in `vite.config.ts`.

   ```bash
   vp add -D cf
   ```

   ```bash
   vp exec cf init .
   ```

   This adds the Cloudflare plugin to `vite.config.ts`, creates `cloudflare.config.ts`, and adds the `deploy` and `cf-typegen` scripts. Do not install Wrangler or create a Wrangler configuration file.

3. Append this section to the end of `CLAUDE.md`:

   ```md
   ## Cloudflare

   When interacting with Cloudflare, use the `cf` CLI.
   ```

4. Verify again. The check also formats the files `cf` edited.

   ```bash
   vp exec cf build
   ```

   ```bash
   vp check --fix
   ```

Do not deploy or create Cloudflare resources unless the user asks.

## 9. Report

Keep it short. Tell the user:

- Where the app is, and whether the build and check passed.
- That `vp run dev` starts it on port 3000.
- If you configured a Worker, its name from `cloudflare.config.ts` and that it is not deployed.
- Any step that failed, was skipped or was done differently from these instructions.

Do not add a "things to note" section or similar. Expected behavior is not worth reporting: using `--force` as described above, the default observability settings from `cf`, the security ratings printed by the skills installer, or `@ui-sdk/core` pending approval.

Leave the files uncommitted unless the user asked for a commit.
