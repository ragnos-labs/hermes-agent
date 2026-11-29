# Website

This website is built using [Docusaurus](https://docusaurus.io/), a modern static website generator.

## Installation

```bash
yarn
```

## Local Development

```bash
yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Build

```bash
yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

The npm lock temporarily overrides Docusaurus 3's `tinypool` dependency to
2.2.0 for security fixes. Docusaurus 3 declares support for 1.x; this override
is outside that range. Both the default build and a two-worker SSG build were
checked. Remove the override when an upstream release supports a fixed version.
The upstream v3 backport remains unmerged: [Docusaurus PR 12758](https://github.com/meta/docusaurus/pull/12758).

## Deployment

Using SSH:

```bash
USE_SSH=true yarn deploy
```

Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.

## Diagram Linting

CI runs `ascii-guard` to lint docs for ASCII box diagrams. Use Mermaid (````mermaid`) or plain lists/tables instead of ASCII boxes to avoid CI failures.
