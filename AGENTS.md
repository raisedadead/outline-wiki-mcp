# outline-wiki-mcp

An MCP server for [Outline](https://www.getoutline.com/) wiki. It runs over stdio or HTTP and is published as an npm package and a Docker image. [README.md](README.md) covers setup, configuration and the tools.

## Commands

`package.json` is the source for commands. The command table and release steps in `CONTRIBUTING.md` are out of date.

- Install: `pnpm install --frozen-lockfile`
- Build: `pnpm run build`
- Test: `pnpm run test`
- One test file: `pnpm exec vitest run tests/tools.test.ts`
- Lint: `pnpm run lint`
- Format: `pnpm run format` writes, `pnpm run format:check` checks
- Type check: `pnpm run typecheck`
- Lint, format check, type check and tests together: `pnpm run check`

The Git hooks run checks on each commit and push. CI also builds the package.

## Limits

- The tools write to a real wiki and can delete for good. Tests replace `fetch` or the client. Keep them that way. Try manual calls only on a disposable Outline instance.
- In stdio mode, stdout carries the protocol. Do not print to stdout there.
- Never commit an API key or a real instance URL.

## Releases

- A release is a manual run of `.github/workflows/release.yml`. It publishes to npm and GHCR. `.github/workflows/publish-docker.yml` pushes the image, `latest` included. Do not start either one or run `pnpm run release` unless asked.
- `semantic-release` sets the version from the commit types. Do not edit the version in `package.json` or edit `CHANGELOG.md`.
- Commit subjects and PR titles use Conventional Commits.

## Read before you change

- A tool, resource, option or environment variable: update its table in [README.md](README.md).
- Commit types: [CONTRIBUTING.md](CONTRIBUTING.md) and `commitlint.config.mjs`.
