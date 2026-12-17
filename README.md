# stylebi-ci

Runs the CI build of `inetsoft-technology/stylebi` pull requests on GitHub-hosted runners while the upstream PR build workflow is disabled. It holds no source: each run checks out the upstream PR's merge commit (`refs/pull/<n>/merge`).

The workflows are generated from upstream's `pr-build.yml` and `pr-build-cache.yml`; do not edit them by hand.
