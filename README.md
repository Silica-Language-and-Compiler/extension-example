# extension-example

The template for Silica extensions: reusable libraries, written in Silica, that a project adds
with `silica install`. Start a new extension from it with the CLI:

```bash
silica init --extension my-filters       # creates ./my-filters/, named extension-my-filters
```

Its sample library, `example_math`, is a few pure integer functions. Replace it with your own.

## What is in an extension

| Path | What it is |
|------|------------|
| [`silica.bom`](silica.bom) | The bill of materials: name, version, compilers and targets, exported modules, dependencies, and what goes into the release |
| [`SPEC.md`](SPEC.md) | The specification of the library, in the numbered style of the Silica language specification. It ships in the release, so users and their AI agents can read how to use every export |
| [`src/`](src) | The modules (`<module>.silica`), and their tests (`<module>_test.silica`), which stay out of the release |
| [`examples/`](examples) | Programs that use the extension the way its users will, through `ext/` |
| [`tools/package.sh`](tools/package.sh) | Builds the release zip from `silica.bom` |
| [`.github/workflows/release.yml`](.github/workflows/release.yml) | Tests on every platform, then releases each merge into `main` |

## Develop

```bash
silica test src                  # every *_test.silica under src/ (a test passes when main returns :ok)
tools/package.sh                 # dist/extension-example.zip, as the release builds it

cd examples/hello_extension      # try the zip the way a user would
silica install ../../dist/extension-example.zip
silica run .
```

A test sits next to the module it tests, so the build finds that module as a sibling file.

## Release

Every merge into `main` that passes the tests is released by the
[Build and release](.github/workflows/release.yml) workflow, as `vX.Y.Z`:

- **`<name>.zip`**: the modules of `src/` (keeping their paths, without tests), `SPEC.md`,
  `silica.bom` with the release version written in, and the files in `[release].include`.
  `silica install <name>` downloads it into a project's `ext/<name>/`, without the `extension-`
  prefix (which may also be left out of the name given to `silica install`).
- **`SPEC.md`**, on its own.
- **`extension-template.zip`**, in this repository only: the whole repository, for
  `silica init --extension`.

Each release bumps the patch number of the newest tag. To start a new minor or major version,
raise `version` in `silica.bom`; the next release takes it.

Before packaging, `tools/package.sh` checks that every module in `[modules].exports` exists and
is mentioned in `SPEC.md`, so a release never ships a module its users cannot read about.

## After `silica init --extension`

1. Rename `src/example_math.silica` and its test, and write your modules.
2. List the modules users may `use` in `silica.bom` under `[modules].exports`.
3. Rewrite `SPEC.md`: keep its numbered sections and delete the `TEMPLATE` comments.
4. Check `[package]` in `silica.bom`: `repository`, `description`, `authors`, `license`.
5. Push to a GitHub repository named like `[package].name`, which starts with `extension-`
   (`silica init --extension` adds the prefix). The first merge into `main` releases `v0.1.0`,
   and then `silica install <owner>/<name>` works for anyone. In the Silica-Language-and-Compiler
   organization the short name is enough: `silica install my-filters` installs
   `extension-my-filters`.

## License

Apache License 2.0. See [LICENSE](LICENSE).
