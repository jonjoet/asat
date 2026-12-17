# PR #4 verification

The author used this harness on a local machine to verify
[PR #4](https://github.com/jonjoet/cc_asat/pull/4). The parser and parameter
checks covered `3d56a45`. The scaffolding integration checks covered
`d5721003e14a81e4c08f994355267c4f75acc3ea`, before the YAML wrapper was added.

The runs required a pinned Nextflow 26.04.6 JAR and Docker image, the 26.04.5
image for version checks, cached tool images, and at least 20 GiB of free
disk space. Some checks also required access to the Docker daemon socket.

This archive is not expected to run as-is. The [runner notes](tests/README.md)
use the original checkout layout. The harness checks historical file hashes
and Git history. Local paths are placeholders, and the profile list and AGAT
defaults reflect the current configuration. For the original files, see
[the tested revision](https://github.com/jonjoet/cc_asat/tree/d5721003e14a81e4c08f994355267c4f75acc3ea/tests).
