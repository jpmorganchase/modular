<div align="center">
  <h1>
    <img height="38px" width="44px" style="height: 38px; max-width: 44px" 
         src="https://raw.githubusercontent.com/jpmorganchase/modular/main/docs/img/modular-hero.svg" alt="Modular logo"> 
    &nbsp; Modular
  </h1>

  <p><strong>Scaled Web Engineering</strong>. Where libraries and micro-frontends coexist and tooling is a first-class citizen.</p>
</div>

---

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/jpmorganchase/modular/blob/main/CONTRIBUTING.md)
[![NPM version](https://img.shields.io/npm/v/modular-scripts.svg)](https://www.npmjs.com/package/modular-scripts)
![Static](https://github.com/jpmorganchase/modular/actions/workflows/static.yml/badge.svg)
![Tests](https://github.com/jpmorganchase/modular/actions/workflows/test.yml/badge.svg)
[![Coverage](https://coveralls.io/repos/github/jpmorganchase/modular/badge.svg?branch=main)](https://coveralls.io/github/jpmorganchase/modular?branch=main)

`modular` is a collection of tools and guidance to enable **micro-frontend development at scale**. It was created at JPMorgan Chase to support large monorepositories developed by many teams.

It provides a powerful CLI to:

- Scaffold new micro-frontends and libraries from scratch
- Provide ready-to-use, opinionated test, lint, and build configurations
- Incrementally and selectively run operations on large monorepositories

## Pre-requisites

See the [compatibility page](https://modular.js.org/compatibility/).

## Getting Started

```bash
yarn create modular-react-app my-new-modular-project [--verbose] [--prefer-offline] [--repo]
```

This bootstraps a new project configured with Yarn workspaces.
It automatically creates a workspace named app — a new modular app written in TypeScript.
Supported Flags

--verbose — Enables verbose logging for both yarn and modular
--prefer-offline — Prefers locally cached node_modules over remote registry versions
--repo <value> — Controls whether a new Git repository is initialized and the initial files are committed

Commands
More documentation about all Modular commands is available here.
Configuration
Modular is designed around minimal configuration. See the full options here.
Contributing
We welcome contributions! Please read our Contributing Guide before submitting a PR.

Made with ❤️ at JPMorgan Chase