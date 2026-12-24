# Releasing busystack_graph

1. Update the package version, changelog and installation instructions on a release branch. Open a pull request against `main`.
2. With Dart 3.14.0, run the locked online and offline resolution, formatting check, analysis, full tests and public API example documented in the README.
3. Wait for CI on the pull request and the merged `main` commit. Confirm GitHub immutable releases are enabled.
4. Create an annotated `v<version>` tag at the verified merge commit and publish the GitHub release. Verify GitHub reports the release immutable. Published tags are permanent.
5. Resolve the version from its canonical Git URL in a clean consumer and compare the lockfile's `resolved-ref` with the commit the tag points to. Reproduce the lockfile offline using the populated Pub cache.
