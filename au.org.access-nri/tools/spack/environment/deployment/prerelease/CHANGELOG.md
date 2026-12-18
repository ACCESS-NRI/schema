# Prerelease General Software `spack.yaml` Schema Changelog

## 3-0-0

* Require `spack.repos.builtin` section, with a constant `spack.repos.builtin.git` and `spack.repos.builtin.destination`, and exactly one of `spack.repos.builtin.tag`, `branch` or `commit`

## 2-0-0

* Require reserved definition `_hpcs`: a list of the HPCs the manifest is deployed to, such as `[Gadi]` or `[Gadi, Setonix]`

## 1-0-1

* Remove references to `spack.definitions[].ROOT_*`

## 1-0-0

* Initial Schema for Prerelease `spack.yaml`, taken from `au.org.access-nri/tools/spack/environment/deployment/release/2-0-2.json`
* Make reserved definition `_injection` optional
