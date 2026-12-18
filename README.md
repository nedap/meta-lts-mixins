# meta-lts-mixins mirror

Mirror of the Yocto Project [meta-lts-mixins](https://git.yoctoproject.org/meta-lts-mixins)
layers, which backport newer toolchains (Rust, Go, …) to Yocto LTS releases.

All branches and tags are synced daily from upstream by
[`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml),
including deletions and rewrites.

This `main` branch only holds this README and the sync workflow; it is not
part of upstream. Do not commit to the mirrored branches, the next sync
overwrites them.
