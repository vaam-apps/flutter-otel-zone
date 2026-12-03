# AGENTS.md

`otel_zone`: one `Talker`, one OpenTelemetry SDK and one guarded zone for a
Flutter app, with a Kotlin and a Swift plugin that recover native crashes.
`CLAUDE.md` is a link to this file.

## Commands

[Building and testing](docs/development/index.md) has the Dart, web, Android
and iOS commands that CI runs. Also:

```bash
node ci/docs-check.mjs                       # page length and this file's budget
cd docs && pnpm install && pnpm build        # the docs site; a dead link fails it
```

## Rules

- No Markdown page over 2,400 words. The README keeps install, use and links,
  500 words at most.
- The architecture is the arc42 in `docs/architecture/`. Update the section a
  change alters in the same pull request.
- The Pigeon output is generated and committed: change `pigeons/native_crash.dart`,
  then regenerate as [Platforms](docs/platforms/index.md#the-pigeon-channel) says.
- Conventional Commits; CI checks the pull request title.
