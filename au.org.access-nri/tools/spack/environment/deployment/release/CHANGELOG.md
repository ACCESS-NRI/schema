# Release General Software `spack.yaml` Schema Changelog

## 4-0-0

* Require `spack.repos.builtin` section, with a constant `spack.repos.builtin.git` and `spack.repos.builtin.destination`, and exactly one of `spack.repos.builtin.tag`, `branch` or `commit`

## 3-0-0

* Require reserved definition `_hpcs`: a list of the HPCs the manifest is deployed to, such as `[Gadi]` or `[Gadi, Setonix]`

## 2-0-3

* Remove references to `spack.definitions[].ROOT_*`

## 2-0-2

* Make reserved definition `_injection` optional

## 2-0-1

* Remove optional `_custom-scopes` reserved definition, being replaced by spacks own `spack.include` mechanism

## 2-0-0

* Require reserved definitions for `_spack-version`, `_provenance`, `_injection`
* Require `spack.repos.access_spack_packages` section, with a constant `spack.repos.access_spack_packages.destination`
* Optional reserved definition for `_custom-scopes`

## 1-0-0

* Initial release
* Based on `au.org.access-nri/model/spack/environment/deployment/1-0-7.json`, except:
  * There is no restriction on `spack.specs` Versioning
  * There is no restriction on `spack.packages` Versioning
