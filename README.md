# docs-updates

A Content repo of Choreo Labs Docs (choreolabs.com/documentation). It holds these Doc spaces, one directory each:

| Directory | Doc space | Editions and branches |
|---|---|---|
| `updates/` | Updates | Cloud on `docs-v2/main` |

Each Doc space directory holds `docspace.yaml` (the Doc space manifest), `editions.yaml` (per-Edition variables), `redirects.yaml` (page moves and legacy maps), `docs/` (pages; folders are the menu), `partials/` (snippets shared inside the Doc space) and `assets/` (with `cloud/` and `self-hosted/` for Edition-only files).

Every branch of this layout starts with `docs-v2/` (`master` still holds the legacy MkDocs site): `docs-v2/main` holds every Doc space's main line. A `docs-v2/<doc space>/release/<version>` branch is a copy of the whole repo, but it builds only `<doc space>/`, and the checks block changes to any other directory there. Docs releases are tagged `<doc space>/<version>-docs.<n>`.

The repo root holds only shared files: this README, `CODEOWNERS`, the workflows (`.github/workflows/docs-bundle-release.yml` releases a Docs bundle on every merge to the main line and by hand from a release branch; `docs-pr.yml` checks and composes the Doc spaces a pull request touches; `docs-branch-cut.yml` follows a Branch cut), the branch ruleset (`.github/branch-ruleset.json`), the editor settings, and `AGENTS.md` and `CLAUDE.md` for agents (they point to `npx @wso2-enterprise/docs help`), all from `templates/content-repo/` in `wso2-enterprise/choreolabs-docs`.

The tools are on GitHub Packages. Once per machine, make a classic personal access token with `read:packages` (authorised for the `wso2-enterprise` organisation's SSO if it asks), then run `npm login --scope=@wso2-enterprise --auth-type=legacy --registry=https://npm.pkg.github.com` with your GitHub user name and the token as the password. This repo's `.npmrc` names the registry for `@wso2-enterprise`; it holds no token.

Get started, from setting up your computer to a Docs release going live: the Choreo Labs Docs Platform's README, https://github.com/wso2-enterprise/choreolabs-docs#readme.
