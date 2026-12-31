# MaxLogic Renovate preset

Group compatible minor and patch dependency updates into one pull request per
ecosystem. Automatic merging is off.

## Use the preset

Add the shared preset after Renovate's recommended defaults in `renovate.json`.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended", "github>MaxLogic/renovate-config"]
}
```

Keep repository-specific rules in the consuming repository. They take
precedence over the preset. The shared reference follows the default branch.

## What gets grouped

[The rules](default.json) cover Rust crates, npm packages, Dart and Flutter
packages, Python packages, Go modules, Composer packages, NuGet packages,
JVM libraries and GitHub Actions. Maven and Gradle share the JVM group.

Each rule requires a minor or patch update that Renovate classifies as
non-breaking. Vulnerability alerts and remediations bypass these groups.
Major upgrades, breaking updates, runtime and SDK pins, runner images,
digest changes and lockfile maintenance keep their existing handling.
Repository-specific groups and Renovate's recommended groups can still apply.

Review the resolved lockfile for unrelated changes. Test the group locally
and run the repository's required checks on the combined change. If a
dependency causes a failure, isolate it and verify the rest of the group.

## Check a change

Run `renovate-config-validator --strict --no-global default.json` with
Renovate 45.60.5 or a compatible version. Check a representative consumer
with Renovate's [local platform](https://docs.renovatebot.com/modules/platform/local/).
Confirm two compatible updates share a branch and that a breaking update,
security alert and runner image stay out of that branch.

See [Renovate's preset documentation](https://docs.renovatebot.com/config-presets/)
for custom preset names and version pinning.
