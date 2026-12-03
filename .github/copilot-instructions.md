# Repository context

This repository provides reusable GitHub Actions workflows for Nav Salesforce CRM repositories and manages shared scratch-org pools. The main implementation is workflow YAML with embedded Bash, `jq`, Salesforce CLI (`sf`), and external `navikt/sf-gha-*` actions. `force-app/main/default/` is a placeholder needed by the workflows, not an application implementation.

## Tooling and validation

Tool versions and installation settings are defined in `mise.toml` and `mise.lock`. Mise manages Node, Java, Python, and Salesforce CLI; Node setup enables Corepack. Use the pnpm installation path used by CI, even though `package-lock.json` also exists:

```sh
mise install
pnpm install --frozen-lockfile
pnpm prettier . --check
```

Formatting commands from `package.json`:

```sh
pnpm run prettier:check
pnpm run prettier:write
```

For a single changed file, narrow the check or formatting operation:

```sh
pnpm exec prettier .github/workflows/validate.yml --check
pnpm exec prettier .github/workflows/validate.yml --write
```

The Husky pre-commit hook runs `npm run lint-staged`, which applies Prettier to staged CSS, HTML, JS, JSON, Markdown, XML, and YAML files. `.prettierignore` excludes `.husky`, `package-lock.json`, and PMD rules.

Salesforce validation is implemented in `.github/workflows/validate.yml` and runs against the calling repository:

- Formatting always runs. Change detection is delegated to `navikt/sf-gha-detect-changes`.
- Code Analyzer scans existing changed code files by default, with a separate quoted `--workspace` argument for each file. Removed files are skipped. `run-all-validations: true` scans `.` and forces both Salesforce jobs.
- Pool validation runs for code or metadata changes, fetches an org with `sf pool fetch`, and delegates tests to `navikt/sf-gha-run-tests` with an 85% coverage requirement. Preserve the `always()`-guarded org return and fallback deletion.
- Code Analyzer failures, critical violations, or more than 10 non-informational violations fail validation. Reports are uploaded as artifacts; SARIF upload is limited to the default branch.

## Workflow architecture

Reusable workflows expose their API through `on.workflow_call` inputs, secrets, and outputs. A checkout inside a called workflow normally checks out the **caller**, so paths such as `sfdx-project.json`, `force-app`, and `config/` refer to that repository unless an explicit repository is selected.

The package lifecycle spans three workflows:

- `createPackageVersion.yml` reads the package name from `packageDirectories[0]`, creates an unlocked package version, creates a GitHub prerelease, and calls `deploy.yml` for SIT on the default branch. Alpha versions skip validation; other versions request code coverage.
- `deploy.yml` authenticates the selected environment, optionally installs a package, optionally deploys metadata, and exposes both step outcomes.
- `packagePromotion.yml` installs into PREPROD and UAT, gates promotion on PREPROD, rejects versions created with skipped validation, promotes the package, bumps the package patch version, and updates the GitHub release.

Scratch-org provisioning has two distinct implementations; keep their configuration formats separate:

- `ciScratchPool.yml` updates package dependencies from the Dev Hub, then calls the SFP-container-based `manageScratchPool.yml`. `config/pool-matrix-def.json` selects the individual `ci-pool-def.json` and `dev-pool-def.json` files. These use SFP fields such as `maxAllocation`, `expiry`, and `configFilePath`. The nightly schedule clears unused pool orgs; daytime replenishment does not. Cron expressions are UTC with separate seasonal schedules.
- `maintainPool.yml` uses `@navikt/sf-cli-plugin-pool` and `config/pool-config.json`, whose top-level `pools` array uses `count`, `definitionFilePath`, and `expirationDays`. Validation also uses this plugin to fetch and return orgs.

`sfdx-project.json` supplies the package dependency graph and package aliases used for provisioning. Scheduled automation refreshes dependency versions. `config/project-scratch-def.json` defines the common scratch-org features and settings.

`workflow-sync.yml` copies only `.github/dependabot.yml` and `.github/workflows/automergeDependabot.yml` into callers and opens a PR using a GitHub App token. It does not synchronize all reusable workflows.

## Repository conventions

- Treat workflow filenames, input/secret names, types, defaults, and output wiring as caller-facing contracts. Consumers and internal workflow calls commonly reference `navikt/crm-workflows-base/.github/workflows/<file>@main`.
- Consult `docs/workflows/` when changing a workflow and keep its corresponding documentation consistent. Some examples describe older inputs or SFP commands; the current workflow YAML is authoritative.
- Actions are pinned to full commit SHAs, often with a version comment. Preserve SHA pinning when adding or updating actions.
- Workflows start with `permissions: {}` and grant permissions per job. Checkouts normally use `persist-credentials: false`; write operations explicitly opt into the credentials or GitHub App token they need.
- Embedded Bash passes inputs and secrets through step `env`, quotes values, uses `jq` for JSON, and writes step outputs to `$GITHUB_OUTPUT`. Follow the array-based command construction in `createPackageVersion.yml` for optional CLI arguments.
- Preserve the exact Salesforce directory spelling `unpackagable`. Packaging excludes `force-app/unpackagable`, `force-app/unpackagable-with-auto-deploy`, and `force-app/scratch-org`; deployment can separately deploy `unpackagable-with-auto-deploy`.
- Keep authentication action inputs matched to their pinned revision: existing workflows use both camelCase and kebab-case variants at different revisions.
