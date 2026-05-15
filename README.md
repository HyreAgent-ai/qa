# qa

> Test plans, regression suites, manual test scripts, exit-criteria docs, and QA sign-off records for HyreAgent.ai.

## What lives here

- Test plans per feature or component
- Regression suites and manual test scripts
- Exit-criteria documents (definition of done for QA gates)
- QA sign-off records (linked to releases)

## What does NOT live here

- Application source code (lives in each service repo: platform, webapp, resume-compiler, etc.)
- Bug filing (file issues in the repo where the bug lives, not here)
- Test code committed alongside features (lives in each service repo, co-located with source)
- PRDs and feature specs (use [prod](https://github.com/HyreAgent-ai/prod))

## How to contribute

1. File an issue (org templates inherit from `.github`)
2. Follow the workflow in [docs wiki → Workflow](https://github.com/HyreAgent-ai/docs/wiki/Workflow)
3. Submit PR to `main`; CI + self-review check; merge after review

## Templates

See `templates/` for starter content. **All template files are placeholders**, marked with `<!-- TEMPLATE - replace with real content when used -->`. Do not treat templates as real data.

## Wiki

This repo's wiki tab is not active. Documentation lives in the [HyreAgent-ai/docs wiki](https://github.com/HyreAgent-ai/docs/wiki).

## Maintainer

Currently solo (@Siddardth7). See [Hats](https://github.com/HyreAgent-ai/docs/wiki/Hats) for current responsibility map.

## License

Apache 2.0 — see [LICENSE](./LICENSE).
