# app-template

This is a TanStack Start app on Bun, with Soliton and Cloudflare build targets. Run commands from the repository root. Read PRODUCT.md and DESIGN.md before changing the UI, and use the global superthread-design skill for fleet design work. Install shared components through `@mk` in components.json.

- `bun run dev`: local development on 127.0.0.1:3000.
- `bun run build`: stamps and builds both targets, including `bun --check`.
- `bun run test`: tests the built Soliton server through HTTP. Build first.
- `bun run test:a11y`: axe in headless Chromium against the built Soliton server. Install the pinned Playwright browser first.
- `bun run start`: serves dist on 127.0.0.1:$PORT (3000 by default).
- `bun run deploy:verify <sha>`: waits for a stamped app's `<name>.mauricekleine.com`, its stamp's `url`, or DEPLOY_URL, to serve the expected build stamp; this template checkout needs DEPLOY_URL.
- `bun run registry:install`: reinstalls the manifest's items from the live registry.

Keep copy understated and in natural sentence case, with no em dashes. The registry owns `src/components/superthread/`; change it through a registry install. A ship never restyles an item from outside: no `[data-slot]` rule and no look class at a call site, since anything that changes how an item looks (colour, type, border, case) changes Superthread. Margins, widths and grid placement stay composition. The sync boundary is template.json; files and package keys outside it belong to the app. Pushes to `main` deploy themselves: on Soliton a timer runs `bash infra/soliton/deploy.sh <commit>` through Soliton's release command (`--rollback` swaps back), and a Cloudflare app's Workers Builds trigger runs `bun run deploy`, which refuses unless `.mk/app.json` targets cloudflare; the unit and Caddyfile in infra/soliton are install-time templates. With `soliton.static` in .mk/app.json the build prerenders to dist/client, the vhost serves it and no unit runs (README, "Static on Soliton"). `@tanstack/react-router` is pinned exactly to the version `@tanstack/react-start` depends on, so server routes type-check; move both together. CI fails on high and critical `bun audit` advisories; fix a transitive one by raising its parent or with an exact `overrides` entry, which template.json owns when a template dependency brings the package in.

## Operating posture

Fleet apps operate at single-operator stakes. Move fast on reversible code and UI bets. Slow down and verify thoroughly on irreversible migrations, auth, shared state, deployment boundaries, and secret hygiene. Optimize quality, velocity, and security as one system: search before building, fix root causes, finish the authorized outcome with tests and docs, and leave every file or boundary you touch cleaner than you found it. Fix small problems in files already in scope; report out-of-scope findings rather than widening the PR (exempt read-only reviews).

Apply these design checks silently (never name them in prose, code, or reviews):

- **Partial evaluation:** substitute today's known facts (`N`, how to undo the simpler version, what breaks without the change) and prune unreachable branches; irreversible data loss, a broken deploy boundary, or an exposed secret is a valid witness.
- **Zero-noun base and witness:** draft the version with no new role, tier, flag, list, or service first; every added mechanism requires a concrete execution that fails without it and succeeds with it.
- **Exception as bug report:** when a fix adds a skip list or special case, fix the underlying rule or bottleneck instead.
- **Cut the execution trace:** stop immediately after every external effect, trace who owns the residue and how recovery converges, and preserve distinct failure states (success, rejection, unknown) without silent erasure.
- **Perturb the constant:** name what a green test or check holds fixed and vary that axis before trusting it or adding caches.

Default unresolved in-scope choices inside a worktree or PR and record each in the PR body's assumption ledger (choice, alternative, commit to revert). Get explicit authority before pushes to shared branches, manual deployments, deleting durable data or work you did not create, spending, external messages, or scope changes. Write canonical docs in present tense and plain, direct language with zero em dashes; reconcile or delete competing rules before adding new ones and keep history in Git and PRs.
