# Release `spack.yaml` Schema Changelog

## 5-0-0

* Require `spack.repos.builtin` section, with a constant `spack.repos.builtin.git` and `spack.repos.builtin.destination`, and exactly one of `spack.repos.builtin.tag`, `branch` or `commit`

## 4-0-0

* Require reserved definition `_hpcs`: a list of the HPCs the manifest is deployed to, such as `[Gadi]` or `[Gadi, Setonix]`

## 3-1-1

* Remove references to `spack.definitions[].ROOT_*`

## 3-1-0

* Change `spack.packages.*.require[]` to only accept non-`@git.` versions for release

## 3-0-2

* Make reserved definition `_injection` optional

## 3-0-1

* Remove optional `_custom-scopes` reserved definition, being replaced by spacks own `spack.include` mechanism

## 3-0-0

* Require reserved definitions for `_spack-version`, `_provenance`, `_injection`
* Require `spack.repos.access_spack_packages` section, with a constant `spack.repos.access_spack_packages.destination`
* Optional reserved definition for `_custom-scopes`

## 2-0-0

* Require reserved definitions for `spack.definitions[]._name` and `spack.definitions[]._version`
* Relax requirements on `spack.specs` entirely

## 1-0-7

* Allow the use of `@latest` in `spack.specs[0]`. This is allowed for Prereleases, but not for Releases. This keeps continuity with local builds which can't use not-yet-existing `@git.TAG`s like Prerelease builds can.

This has full interoperability with the earlier schema/data.

## 1-0-6

* Added special case for `spack.packages.gcc-runtime.require[0]` - it does not have to be a `@VERSION` as it dynamically creates it's version. That way, we can still put compiler constraints on the package without having to specify a version as the first element. For example:

```yaml
spack:
  packages:
    gcc-runtime:
      requires:
        - '%gcc@8.5.0'  # Note, not a '@VERSION'
```

This has full interoperability with the earlier schema/data.

## 1-0-5

* Updated `spack.specs` to allow > 1 specs allowed. The first spec is still used as a basis for deployment information.
* Updated `spack.specs` pattern to allow `=VERSION` after `@git.REF`

This has full interoperability with the earlier schema/data.

## 1-0-4

* Updated `spack.definitions` to require definitions for `ROOT_PACKAGE` and `ROOT_SPEC` iff `spack.specs` contains `"$ROOT_SPEC"`.
* Updated `spack.specs` to allow `"$ROOT_SPEC"` in speclist.

This has full interoperability with the earlier schema/data.

## 1-0-3

* Updated `spack.specs` pattern to allow variants following the `@git.VERSION`. This has full interoperability with the earlier schema.

## 1-0-2

* Updated `spack.packages.*.require[0]` syntax to allow for versions that have a `/` in them. For example, `spack.packages.mypackage.require[0] == @git.user/feature` allows the `mypackage` to use the branch `user/feature` as a version. This has full interoperability with the earlier schema.

## 1-0-1

* Modified regex of `spack.packages.*.require[0]` to include `=` as a symbol. This allows versions like `@git.2024.05.28=access-esm1.5`. See [issue](https://github.com/ACCESS-NRI/spack-packages/issues/111) and related [PR](https://github.com/ACCESS-NRI/build-cd/pull/87). This has full interoperability with the earlier schema.

## 1-0-0

* Initial release
* Contains rules constraining the use of `spack.yaml` features:
  * `spack.specs`:
    * Disallowing `spack.specs.matrix`
    * Disallowing `spack.specs.*` == `null`
    * Having a single root SBD of the format `<model>@git.<version>`
  * `spack.packages`:
    * Disallowing `spack.packages.require` in it's non-`array` format
    * Package definitions in `spack.packages` having a version in the `spack.packages.require[0]` section - the others are fine
