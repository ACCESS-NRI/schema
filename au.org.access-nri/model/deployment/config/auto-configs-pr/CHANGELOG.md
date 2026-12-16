# MDR `config/auto-configs-pr.json` Schema Changelog

## 1-0-2

* Allows a profile to be associated with a particular spack manifest in the MDR via `spack_manifest` (default `spack.yaml`), for MDRs with multiple manifests. The profile's configs are updated to use the latest Prerelease of that manifest.

## 1-0-1

* Allows a profile to be associated with a particular workflow manager - currently only payu (default) or rose-cylc.
* Allows a profile to be associated with a particular HPC target - currently only gadi (default).

## 1-0-0

* Initial release
* Allows a set of different model configuration *profiles* which contain model configurations to open PRs for (and optionally run repro checks against) for a given model configurations repository.
* Requires a `default` profile to be specified
