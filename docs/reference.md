# Reference

Full option tables and API documentation for go-overlay.

- [Selecting a Go Version](#selecting-a-go-version)
- [Go Tools](#go-tools)
  - [`withDefaultTools`](#withdefaulttools)
  - [`withTools`](#withtools)
  - [Individual Tool Access](#individual-tool-access)
- [Builder Functions](#builder-functions)
  - [`buildGoApplication`](#buildgoapplication)
  - [`buildGoWorkspace`](#buildgoworkspace)
  - [`buildGoVendoredApplication`](#buildgovendoredapplication)
  - [`buildGoVendoredWorkspace`](#buildgovendoredworkspace)
  - [`mkVendorEnv`](#mkvendorenv)
- [Go Module Tool Directives](#go-module-tool-directives)
- [Cross-Compilation](#cross-compilation)
- [Using with devenv](#using-with-devenv)
- [Traditional Nix Installation](#traditional-nix-installation)

## Selecting a Go Version

### `go-bin.latest`

The absolute latest version, including release candidates.

### `go-bin.latestStable`

The latest stable version, excluding release candidates.

### `go-bin.versions.<version>`

Pin to an exact version. Example: `go-bin.versions."1.22.3"`.

### `go-bin.hasVersion <version>`

Returns `true` if the version exists in the overlay.

```nix
if go-bin.hasVersion "1.22.0"
then go-bin.versions."1.22.0"
else go-bin.latestStable
```

### `go-bin.isDeprecated <version>`

Returns `true` if the version is EOL according to [Go's release policy](https://go.dev/doc/devel/release#policy). Go supports the current and previous minor versions.

### `go-bin.fromGoMod <path>`

Auto-select Go version from `go.mod`. Uses the `toolchain` directive if present, otherwise resolves the latest patch of the `go` directive.

### `go-bin.fromGoModStrict <path>`

Strict version matching from `go.mod`. No automatic patch version selection; fails if the exact version is unavailable.

| go.mod Declaration               | `fromGoMod`   | `fromGoModStrict` |
| :------------------------------- | :------------ | :---------------- |
| `go 1.21`                        | Latest 1.21.x | Error             |
| `go 1.21.6`                      | 1.21.6        | 1.21.6            |
| `go 1.21` + `toolchain go1.21.6` | 1.21.6        | 1.21.6            |

## Go Tools

Tools are accessed from a Go toolchain derivation. Three access patterns are available:

### `withDefaultTools`

Bundles the toolchain with a curated set of essential tools:

| Tool            | Role                  |
| :-------------- | :-------------------- |
| `delve`         | Debugger              |
| `gofumpt`       | Formatter             |
| `golangci-lint` | Linter                |
| `gopls`         | Language server       |
| `govulncheck`   | Vulnerability scanner |
| `staticcheck`   | Static analysis       |

### `withTools`

Select specific tools by name or pin versions:

```nix
go.withTools [
  "govulncheck"                              # latest compatible
  { name = "gofumpt"; version = "0.7.0"; }   # pinned version
]
```

### Individual Tool Access

```nix
go.tools.govulncheck.latest      # latest compatible
go.tools.govulncheck."1.1.3"     # pinned version
```

Incompatible versions evaluate to a `throw` with a clear error message:

```text
go-overlay: govulncheck 1.1.4 requires Go >= 1.22.0,
but the selected toolchain is Go 1.21.4.

Latest compatible version: 1.1.3
```

### From the flake

Every tool has a flake package for its latest version, built with `go-bin.latest`:

```bash
nix run github:purpleclay/go-overlay#gopls -- version
```

| Package         | Same as                                    | Runs            |
| :-------------- | :----------------------------------------- | :-------------- |
| `delve`         | `go-bin.latest.tools.delve.latest`         | `dlv`           |
| `gofumpt`       | `go-bin.latest.tools.gofumpt.latest`       | `gofumpt`       |
| `golangci-lint` | `go-bin.latest.tools.golangci-lint.latest` | `golangci-lint` |
| `gopls`         | `go-bin.latest.tools.gopls.latest`         | `gopls`         |
| `govulncheck`   | `go-bin.latest.tools.govulncheck.latest`   | `govulncheck`   |
| `staticcheck`   | `go-bin.latest.tools.staticcheck.latest`   | `staticcheck`   |

The attribute paths above also work as flake references, for pinning a tool version or the Go that builds it. Quote a pinned version, since it contains dots:

```bash
nix shell 'github:purpleclay/go-overlay#go.tools.golangci-lint."2.14.0"'   # pinned tool, latest Go
nix shell github:purpleclay/go-overlay#go_1_26_10.tools.gopls.latest       # latest tool compatible with Go 1.26.10
```

Choosing the Go matters for gopls and golangci-lint, which only understand code up to the Go version they were built with.

To find a version, `goversions` lists every tool or every version of one. The PACKAGE column is the attribute path to use, and `--go` keeps only versions that work with a given Go, so the first row is what `go.tools.<name>.latest` resolves to for it:

```bash
$ nix run github:purpleclay/go-overlay#goversions -- gopls --go 1.26
VERSION  RELEASED    MIN GO  PACKAGE
0.23.0   2026-07-07  1.26.0  go.tools.gopls."0.23.0"
0.22.0   2026-05-15  1.26.0  go.tools.gopls."0.22.0"
0.21.1   2026-02-10  1.25    go.tools.gopls."0.21.1"
...
```

`goversions --tools` lists every tool and its latest version (`--tools --go 1.26` shows what `go.withTools` picks for each on Go 1.26), and `--json` works with every form.

Most tools call the `go` command, so they need a Go on your `PATH` too. In CI, pin the tool so a new release can't change your results, and bring in a Go alongside it:

```yaml
- name: lint
  run: |
    nix shell github:purpleclay/go-overlay#go \
      'github:purpleclay/go-overlay#go.tools.golangci-lint."2.14.0"' \
      -c golangci-lint run ./...
```

## Builder Functions

All builders apply environment variables in three tiers: builder defaults, then `attrs.env`, then required invariants. User-provided `attrs.env` values override defaults such as `GOFLAGS`. A `GODEBUG` value is appended to the builder's own: on Go 1.25 and later that is `embedfollowsymlinks=1`, which `//go:embed` needs to read the symlinked vendor tree. The following vars are always enforced and cannot be overridden:

| Variable      | Value              | Reason                                                                                   |
| :------------ | :----------------- | :--------------------------------------------------------------------------------------- |
| `GO111MODULE` | `"on"`             | Module mode required for vendoring                                                       |
| `GOTOOLCHAIN` | `"local"`          | Prevents toolchain downloads in the Nix sandbox                                          |
| `GOPROXY`     | `"off"`            | Network access is disabled in the Nix sandbox                                            |
| `GOOS`        | from `go` or param | Set via the top-level parameter, not `attrs.env`                                         |
| `GOARCH`      | from `go` or param | Set via the top-level parameter, not `attrs.env`                                         |
| `CGO_ENABLED` | from `go` or param | Set via the top-level parameter, not `attrs.env`                                         |
| `GOWORK`      | `"off"`            | `buildGoApplication` and `buildGoVendoredApplication` only — enforces single-module mode |

Use `extraGoFlags` to append flags to `GOFLAGS` without losing `-mod=vendor` or `-trimpath`.

### `buildGoApplication`

Build a single-module Go application using vendored dependencies.

| Option             | Default                  | Description                                                                      |
| :----------------- | :----------------------- | :------------------------------------------------------------------------------- |
| `pname`            | required                 | Package name                                                                     |
| `version`          | required                 | Package version                                                                  |
| `src`              | required                 | Source directory                                                                 |
| `go`               | required                 | Go derivation from go-overlay                                                    |
| `modules`          | `src + "/govendor.toml"` | Path to govendor.toml manifest                                                   |
| `vendorEnv`        | `null`                   | `mkVendorEnv` result for `modules` and `go`; built from them when `null`         |
| `subPackages`      | `["."]`                  | Packages to build (relative to src). Does not affect test scope.                 |
| `ldflags`          | `[]`                     | Linker flags                                                                     |
| `tags`             | `[]`                     | Build tags                                                                       |
| `allowGoReference` | `false`                  | Allow Go toolchain in runtime closure                                            |
| `localReplaces`    | `{}`                     | Map of module path to Nix path for external local replaces                       |
| `netrcFile`        | `null`                   | Path to a `.netrc` file for private module authentication                        |
| `GOPRIVATE`        | `""`                     | Module path prefixes to bypass the proxy and checksum DB                         |
| `GONOSUMDB`        | `""`                     | Module path prefixes to bypass the checksum DB only                              |
| `GONOPROXY`        | `""`                     | Module path prefixes to bypass the proxy only                                    |
| `doCheck`          | `true`                   | Run tests during the build                                                       |
| `checkFlags`       | `[]`                     | Additional flags passed to `go test`                                             |
| `extraGoFlags`     | `[]`                     | Additional flags appended to `GOFLAGS` for all `go` commands (e.g. `["-cover"]`) |
| `excludedPackages` | `[]`                     | Packages to exclude from `go test` (the default test scope is `./...`)           |
| `CGO_ENABLED`      | inherited from `go`      | Enable CGO                                                                       |
| `GOOS`             | inherited from `go`      | Target operating system                                                          |
| `GOARCH`           | inherited from `go`      | Target architecture                                                              |

### `buildGoWorkspace`

Build applications from a Go workspace (`go.work`).

| Option             | Default                  | Description                                                                                    |
| :----------------- | :----------------------- | :--------------------------------------------------------------------------------------------- |
| `pname`            | required                 | Package name                                                                                   |
| `version`          | required                 | Package version                                                                                |
| `src`              | required                 | Source directory (workspace root)                                                              |
| `go`               | required                 | Go derivation from go-overlay                                                                  |
| `modules`          | `src + "/govendor.toml"` | Path to govendor.toml manifest                                                                 |
| `subPackages`      | `["."]`                  | Packages to build (relative to workspace root). Does not affect test scope.                    |
| `ldflags`          | `[]`                     | Linker flags                                                                                   |
| `tags`             | `[]`                     | Build tags                                                                                     |
| `allowGoReference` | `false`                  | Allow Go toolchain in runtime closure                                                          |
| `localReplaces`    | `{}`                     | Map of module path to Nix path for external local replaces                                     |
| `netrcFile`        | `null`                   | Path to a `.netrc` file for private module authentication                                      |
| `GOPRIVATE`        | `""`                     | Module path prefixes to bypass the proxy and checksum DB                                       |
| `GONOSUMDB`        | `""`                     | Module path prefixes to bypass the checksum DB only                                            |
| `GONOPROXY`        | `""`                     | Module path prefixes to bypass the proxy only                                                  |
| `doCheck`          | `true`                   | Run tests during the build                                                                     |
| `checkFlags`       | `[]`                     | Additional flags passed to `go test`                                                           |
| `extraGoFlags`     | `[]`                     | Additional flags appended to `GOFLAGS` for all `go` commands (e.g. `["-cover"]`)               |
| `excludedPackages` | `[]`                     | Packages to exclude from `go test` (default test scope is each workspace member's `./mod/...`) |
| `CGO_ENABLED`      | inherited from `go`      | Enable CGO                                                                                     |
| `GOOS`             | inherited from `go`      | Target operating system                                                                        |
| `GOARCH`           | inherited from `go`      | Target architecture                                                                            |

### `buildGoVendoredApplication`

Build a single-module Go application using a `vendor/` directory committed via `go mod vendor`. No `govendor.toml` is required.

> [!NOTE]
> Unlike `buildGoApplication`, this builder does not provide drift detection, per-dependency hash verification, or Go module tool directive injection. Reproducibility is guaranteed by the Nix store hash of `src` rather than per-dependency hashing.

| Option             | Default             | Description                                                                      |
| :----------------- | :------------------ | :------------------------------------------------------------------------------- |
| `pname`            | required            | Package name                                                                     |
| `version`          | required            | Package version                                                                  |
| `src`              | required            | Source directory (must contain a `vendor/` directory)                            |
| `go`               | required            | Go derivation from go-overlay                                                    |
| `subPackages`      | `["."]`             | Packages to build (relative to src). Does not affect test scope.                 |
| `ldflags`          | `[]`                | Linker flags                                                                     |
| `tags`             | `[]`                | Build tags                                                                       |
| `allowGoReference` | `false`             | Allow Go toolchain in runtime closure                                            |
| `doCheck`          | `true`              | Run tests during the build                                                       |
| `checkFlags`       | `[]`                | Additional flags passed to `go test`                                             |
| `extraGoFlags`     | `[]`                | Additional flags appended to `GOFLAGS` for all `go` commands (e.g. `["-cover"]`) |
| `excludedPackages` | `[]`                | Packages to exclude from `go test` (the default test scope is `./...`)           |
| `CGO_ENABLED`      | inherited from `go` | Enable CGO                                                                       |
| `GOOS`             | inherited from `go` | Target operating system                                                          |
| `GOARCH`           | inherited from `go` | Target architecture                                                              |

### `buildGoVendoredWorkspace`

Build applications from a Go workspace using a `vendor/` directory committed via `go work vendor`. No `govendor.toml` is required. Requires Go 1.22 or later.

> [!NOTE]
> Unlike `buildGoWorkspace`, this builder does not provide drift detection, per-dependency hash verification, or Go module tool directive injection. Reproducibility is guaranteed by the Nix store hash of `src` rather than per-dependency hashing.

| Option             | Default             | Description                                                                                    |
| :----------------- | :------------------ | :--------------------------------------------------------------------------------------------- |
| `pname`            | required            | Package name                                                                                   |
| `version`          | required            | Package version                                                                                |
| `src`              | required            | Source directory (workspace root, must contain `vendor/` and `go.work`)                        |
| `go`               | required            | Go derivation from go-overlay (must be 1.22 or later)                                          |
| `subPackages`      | `["."]`             | Packages to build (relative to workspace root). Does not affect test scope.                    |
| `ldflags`          | `[]`                | Linker flags                                                                                   |
| `tags`             | `[]`                | Build tags                                                                                     |
| `allowGoReference` | `false`             | Allow Go toolchain in runtime closure                                                          |
| `doCheck`          | `true`              | Run tests during the build                                                                     |
| `checkFlags`       | `[]`                | Additional flags passed to `go test`                                                           |
| `extraGoFlags`     | `[]`                | Additional flags appended to `GOFLAGS` for all `go` commands (e.g. `["-cover"]`)               |
| `excludedPackages` | `[]`                | Packages to exclude from `go test` (default test scope is each workspace member's `./mod/...`) |
| `CGO_ENABLED`      | inherited from `go` | Enable CGO                                                                                     |
| `GOOS`             | inherited from `go` | Target operating system                                                                        |
| `GOARCH`           | inherited from `go` | Target architecture                                                                            |

### `mkVendorEnv`

Create a vendor directory with `modules.txt` from a parsed `govendor.toml` manifest. This is the lower-level function used internally by `buildGoApplication`.

| Option          | Default  | Description                                                |
| :-------------- | :------- | :--------------------------------------------------------- |
| `go`            | required | Go derivation from go-overlay                              |
| `manifest`      | required | Parsed govendor.toml (via `builtins.fromTOML`)             |
| `src`           | `null`   | Source tree (required if manifest has local modules)       |
| `localReplaces` | `{}`     | Map of module path to Nix path for external local replaces |
| `netrcFile`     | `null`   | Path to a `.netrc` file for private module authentication  |
| `GOPRIVATE`     | `""`     | Module path prefixes to bypass the proxy and checksum DB   |
| `GONOSUMDB`     | `""`     | Module path prefixes to bypass the checksum DB only        |
| `GONOPROXY`     | `""`     | Module path prefixes to bypass the proxy only              |

Builds of one manifest and `go` can share a single environment. Pass the result to each build as `buildGoApplication`'s `vendorEnv`, and evaluation assembles it once instead of once per build:

```nix
let
  vendorEnv = pkgs.mkVendorEnv {
    inherit go;
    src = ./.;
    manifest = builtins.fromTOML (builtins.readFile ./govendor.toml);
  };
in {
  api = pkgs.buildGoApplication {
    inherit go vendorEnv;
    pname = "api";
    version = "0.1.0";
    src = ./.;
    subPackages = ["cmd/api"];
  };
  worker = pkgs.buildGoApplication {
    inherit go vendorEnv;
    pname = "worker";
    version = "0.1.0";
    src = ./.;
    subPackages = ["cmd/worker"];
  };
}
```

A build's environment is its `vendorEnv` attribute, so a second build can also take the first one's: `vendorEnv = api.vendorEnv`.

A build given `vendorEnv` refuses `localReplaces`, `netrcFile`, `GOPRIVATE`, `GONOSUMDB` and `GONOPROXY` set to anything but their defaults, because they only shape the environment. Pass them to `mkVendorEnv` instead.

The environment and the build must use Go toolchains with the same vendoring mode: copies before Go 1.25, symlinks from Go 1.25 onward. The builder rejects a shared environment with a different mode.

## Go Module Tool Directives

Go 1.24+ `tool` directives in `go.mod` are first-class citizens in go-overlay. When `govendor` generates a manifest it records declared tools in a `[tool]` section:

```toml
[tool]
  [tool."github.com/a-h/templ/cmd/templ"]
    version = "v0.3.960"
```

Both `buildGoApplication` and `buildGoWorkspace` read this section and compile each tool for the **host** platform, injecting the resulting binaries into `nativeBuildInputs`. Tools are available in `$PATH` during `preBuild` without any extra configuration:

```nix
preBuild = ''
  templ generate ./...
'';
```

For workspace projects, tools are aggregated across all member `go.mod` files.

See [Go Module Tool Directives](./go-module-tools.md) for a full explanation of invocation patterns and cross-compilation nuances.

## Cross-Compilation

Build binaries for different platforms by overriding `GOOS` and `GOARCH`. Works with both `buildGoApplication` and `buildGoWorkspace`.

Dependency resolution is platform-independent: the manifest attributes packages for every `GOOS`/`GOARCH` pair and build tag Go recognises, so targeting a new platform requires no flags and no regeneration — override `GOOS`/`GOARCH` on the builder and build. Packages guarded by constraints like `//go:build windows` or `//go:build js && wasm` are already in the manifest. See [How go-overlay Works](how-it-works.md#how-resolution-works) for the mechanism, and the [cross-compile example](../examples/cross-compile/) for a complete multi-target setup.

## Using with devenv

When pulling go-overlay into a [devenv](https://devenv.sh) project, two things keep store paths stable so tools are cache hits from a pre-built image:

- **Match the Go version** between devenv and go-overlay:

  > [!NOTE]
  > `go-bin` comes from the go-overlay flake input — make sure it's added to
  > your flake's `inputs` and passed through to your devenv modules.

  ```nix
  let
    goVersion = "1.22.3";
    goToolchain = go-bin.versions.${goVersion};
  in {
    languages.go.version = goVersion;

    packages = [
      goToolchain.tools.gopls.latest
      goToolchain.tools.golangci-lint.latest
    ];
  }
  ```

  A mismatch produces different toolchain derivations for devenv (`languages.go.version`) and go-overlay (`goToolchain.tools.*`), so tools won't be cache hits even with identical content.

- **Pin the flake input to a commit, not `main`:**

  ```nix
  inputs.go-overlay.url = "github:purpleclay/go-overlay/<commit-sha>";
  ```

  Pinning to `main` ties the input to the branch HEAD at evaluation time, which moves whenever go-overlay merges new commits and produces unstable store paths across builds.

## Traditional Nix Installation

For users not using flakes, go-overlay can be imported directly as an overlay.

> [!TIP]
> For reproducible builds, pin to a specific commit instead of `main`:
>
> ```nix
> builtins.fetchTarball "https://github.com/purpleclay/go-overlay/archive/<commit-sha>.tar.gz"
> ```
>
> Find commit SHAs in the [go-overlay commit history](https://github.com/purpleclay/go-overlay/commits/main).

### Using fetchTarball

```nix
let
  go-overlay = import (builtins.fetchTarball
    "https://github.com/purpleclay/go-overlay/archive/main.tar.gz");

  pkgs = import <nixpkgs> {
    overlays = [ go-overlay ];
  };
in
pkgs.mkShell {
  buildInputs = [ pkgs.go-bin.latest ];
}
```

### User Overlays

Add to `~/.config/nixpkgs/overlays.nix`:

```nix
[
  (import (builtins.fetchTarball
    "https://github.com/purpleclay/go-overlay/archive/main.tar.gz"))
]
```

### Nix Channels

```bash
nix-channel --add https://github.com/purpleclay/go-overlay/archive/main.tar.gz go-overlay
nix-channel --update
```

```nix
let
  go-overlay = import <go-overlay>;
  pkgs = import <nixpkgs> { overlays = [ go-overlay ]; };
in
pkgs.go-bin.latest
```
