# Validate particle projects in CI

Treat effect files like other source assets: validate them on every change and export deterministic bundles only after validation succeeds.

```sh
npx nixie-fx validate ./my-vfx
npx nixie-fx export ./my-vfx
```

A useful CI job should fail on invalid project structure, missing references, blocked backend features, or export errors. Preserve the command exit code and upload the support report as a build artifact when a pipeline fails.

The [NixieFX CLI reference](https://nixiefx.com/cli-reference/) lists commands, arguments, behavior, and exit codes for automated workflows.
