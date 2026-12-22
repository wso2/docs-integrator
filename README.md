# docs-integrator

The Integration (Cloud and Integrator), Agent Builder and Integration Platform Cloud documentation for Choreo Labs Docs, published at https://choreolabs.com/documentation.

## Write on `docs-v2`

Write on `docs-v2`, and open your pull requests to it. That is the content Choreo Labs Docs is built from.

The legacy branches keep the old site until it goes offline. Nothing converts them any more: a change made on a legacy branch after its cutover tag does not reach Choreo Labs Docs. Make that change on `docs-v2` too.

| Legacy branch | Converted up to the tag |
|---|---|
| `main` | `docs-v2-cutover/main` |
| `saas` | `docs-v2-cutover/saas` |
| `choreo-cloud` | `docs-v2-cutover/choreo-cloud` |
| `wso2-integrator` | `docs-v2-cutover/wso2-integrator` |
| `choreo-agent-builder` | `docs-v2-cutover/choreo-agent-builder` |

To list the changes made on a legacy branch after its cutover tag:

```bash
git fetch origin --tags
git log --oneline docs-v2-cutover/main..origin/main
git log --oneline docs-v2-cutover/saas..origin/saas
git log --oneline docs-v2-cutover/choreo-cloud..origin/choreo-cloud
git log --oneline docs-v2-cutover/wso2-integrator..origin/wso2-integrator
git log --oneline docs-v2-cutover/choreo-agent-builder..origin/choreo-agent-builder
```

## Layout

| Branch | Doc space folder | Edition folders |
|---|---|---|
| `docs-v2` | `agent-builder/` | `1.0.0/` (Agent Builder 1.0.0), `next/` (Agent Builder next) |
| `docs-v2` | `context-engine/` | `main/` (Context Engine, unversioned) |
| `docs-v2` | `devant/` (unlisted) | `cloud/` (Integration Platform Cloud) |
| `docs-v2` | `integration/` | `5.0.0/` (Integrator 5.0.0), `5.1.0/` (Integrator 5.1.0), `cloud/` (Integration Cloud) |

Each Doc space folder holds:

- `docspace.yaml`, the Doc space manifest: its Editions, their order and its menus.
- One Edition folder per Edition, each with:
  - `edition.yaml`: which Edition the folder is (Doc space, id, name, variables). The tools read this file, not the folder's name or the branch's name.
  - `docs/`: the pages. The folders are the menu.
  - `assets/`: images and downloads.
  - `redirects.yaml`: pages that moved.

A `next/` folder is the next version, not published yet.

## Preview your change

You need Node.js 22 or later. No login is needed: the tools are the public npm package `@choreolabs/docs`.

```bash
npx @choreolabs/docs preview <doc space>/<edition folder>
```

For example, `npx @choreolabs/docs preview agent-builder/1.0.0`. It serves the Edition at http://localhost:3000, in the menus of the published site, and reloads when you save.

## Check your change

```bash
npx @choreolabs/docs check <doc space>/<edition folder> --base origin/docs-v2
```

It runs the checks a pull request runs. The last line says `Result: pass` or `Result: fail`. Pull requests have no automatic checks yet; they come with the next Platform release.

## Notes for this repo

- The pages say "WSO2 Integrator" and "WSO2 Cloud", the products' names. "Integration" is the Doc space's name on Choreo Labs Docs.

## Help

`npx @choreolabs/docs help` lists the tasks and the commands; `npx @choreolabs/docs help write-a-page` is the place to start. Agents: see `AGENTS.md`.

Licensed under the Apache License 2.0 (`LICENSE`).
