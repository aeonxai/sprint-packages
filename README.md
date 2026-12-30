# Packages of Sprint

The registry of [Sprint](https://sprint-lang.org) keeps its packages here. Each version is a [release](../../releases) with two files:

- `package.tar.gz`: the files of the package
- `statement.json`: name, version and hash of the files, signed by the owner of the package with Ed25519 and ML-DSA-65

Only the registry writes here. Use `sprint add` to install a package: it checks the signature and the hash, which a download by hand does not.

To publish your own packages, see [sprint-index](https://github.com/aeonxai/sprint-index).
