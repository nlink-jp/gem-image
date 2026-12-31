# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.5.3] - 2026-12-31

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- `golang.org/x/net` is v0.64.0, which fixes GO-2026-7051 (excessive CPU use while
  processing internationalized host names). `govulncheck` reports the call as
  reachable from this tool.
- Built with Go 1.27.5, which `go.mod` now requires. The published binaries
  were built with Go 1.27.4, whose standard library has GO-2026-7037,
  GO-2026-7038, GO-2026-7039, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [0.5.2] - 2026-11-24

### Changed

- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Security

- **OpenTelemetry is updated from v1.44.0 to v1.47.0** (`go.opentelemetry.io/otel`,
  `otel/trace`, `otel/metric`; they come in through the Vertex AI SDK).
  `govulncheck` found GO-2026-6974 (CVE-2026-128085, published 2026-11-23:
  attribute value length limits could be bypassed with U+FFFD runes) on the SDK's tracing path, which gem-image reaches whenever it calls
  Gemini.
  The same update fixes GO-2026-6975 (memory allocation amplification in W3C
  baggage parsing in `go.opentelemetry.io/otel`), whose package gem-image imports
  but whose affected code it does not call.
  Two advisories remain that gem-image does not call: GO-2026-6278 in
  `github.com/gorilla/websocket` (imported by the SDK; fixed only in an
  untagged commit) and GO-2026-5932 against `x/crypto/openpgp`
  (unmaintained, no fixed release).

## [0.5.1] - 2026-11-14

### Security

- **`golang.org/x/net` is updated from v0.38.0 to v0.62.0.** The connection
  to Vertex AI ran on x/net's own HTTP/2, not the standard library's: the
  SDK's default client configures it that way when a tool does not supply a
  transport of its own. Measured — a request through the same client
  against a local server was handled by `golang.org/x/net/http2`. Three
  advisories apply to an HTTP/2 client there (GO-2026-4918, -6610, -6611);
  each needs the server end of the connection, which is Google's endpoint
  under TLS. With v0.62.0 built by Go 1.27 the same request is handled by
  the standard library, where they are fixed from Go 1.27.2.
- `grpc` moves from v1.66.2 to v1.83.2, `x/text` to v0.43.0 and `x/crypto`
  to v0.58.0, for advisories `govulncheck` traced through code this build
  does not run (the gRPC path is taken only when S2A is switched on).
  `grpc` v1.83.2 requires `cloud.google.com/go/auth` v0.18.2, so that
  moves from v0.9.3 with it. The Vertex AI SDK is unchanged (v1.70.0).
  The new set was checked against a local server, not against the live
  endpoint.

### Changed

- **Building from source needs Go 1.27.4 or later** (`go.mod`; it was
  1.26.2), so that no build uses a standard library with the HTTP/2
  advisories above.
- **`make package` runs the vulnerability check first** (`make vuln`), so a
  release cannot be built past a finding.

## [0.5.0] - 2026-11-04

### Changed

- **An unknown key in `config.toml` is now an error** that names the key,
  where it used to be skipped without a word. A typo such as `nmae`
  no longer leaves a setting that seems to do nothing. Remove or correct
  the key the message names.
- **The config file is read by nlink-jp/toml** (v0.1.1) instead of the
  third-party `BurntSushi/toml`, so the tool carries no TOML code from
  outside the organization.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).
- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md` and `LICENSE`, compared
  in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [0.4.0] - 2026-08-30

### Changed

- **Default model is now `gemini-3.1-flash-image`** (Nano Banana 2, was
  `gemini-2.5-flash-image`), ahead of the Vertex AI Gemini 2.5 retirement
  from 2026-10-16. Gemini 2.5 still works when set explicitly via config,
  `GEMIMAGE_MODEL`, or `-m`.
- **Default location is now `global`** (was `us-central1`): Vertex AI serves
  the Gemini 3 family only from the global endpoint — regional endpoints
  return 404 for them. Pin a regional location explicitly when going back to
  `gemini-2.5-flash-image`.
- Updated google.golang.org/genai to v1.70.0.

### Added

- Actionable error hint: requesting a Gemini 3 model from a regional endpoint
  used to fail with a bare `404 NOT_FOUND`; the error now explains that
  Gemini 3 models require `location = "global"`.
- ADR-009 in `docs/{en,ja}/architecture*.md` records the migration and the
  global-endpoint constraint.

### Fixed

- **Output format is now honoured for every model.** Conversion only ran
  PNG to JPEG, so a model that returns JPEG (`gemini-3.1-flash-lite-image`)
  wrote JPEG bytes into a `.png` file. Both directions are converted now, and
  JPEG-to-PNG is written at 8 bits per channel instead of being widened to 16.

## [0.3.0] - 2026-07-12

### Removed

- **darwin/amd64 (Intel) pre-built binary.** macOS releases now ship
  **arm64 only**, per the org-wide policy (darwin is Apple-Silicon only; no
  universal binaries). Intel Mac users can build from source.

### Changed

- **Linux release archives are now `.tar.gz`** (darwin/windows remain `.zip`),
  per `nlink-jp/.github` CONVENTIONS.md §Release Archive Standard.
- **`LICENSE` is now bundled** in every release archive alongside `README.md`.
- **darwin code-signature identifier** is now the canonical `gem-image`.

No change to the binary's behaviour — a packaging / build-config release.

## [0.2.1] - 2026-05-22

### Changed

- **Darwin releases are now Developer ID signed and Apple-notarized.**
  `gem-image-v0.2.1-darwin-{amd64,arm64}.zip` carry full Apple
  Developer ID Application signatures and notarization tickets from
  Apple. End users on macOS no longer need to bypass Gatekeeper
  with right-click → Open or `xattr -d com.apple.quarantine` on
  first launch; local users who place `gem-image` under
  Dropbox-synced (or any other FileProvider-managed) paths are no
  longer killed by macOS's ad-hoc + provenance distrust policy.
  Pipeline: `scripts/codesign-darwin.sh` +
  `scripts/notarize-darwin.sh`, driven by `make package`. Adopts
  the org-wide convention in `nlink-jp/.github` CONVENTIONS.md
  §Code Signing.
- **Release zip filenames now embed the version**
  (`gem-image-vX.Y.Z-<os>-<arch>.zip`), aligning with the
  sibling util-series tools (json-filter, gem-search, gem-summary).
  Previous v0.2.0 assets used a version-less name.

No behaviour change to the binary itself — feature-wise this is
identical to v0.2.0.

## [0.2.0] - 2026-04-12

### Added

- Automatic retry with exponential backoff (max 3 retries) for transient API errors (429/500/503)
- Progress feedback on stderr (`Generating image... done.`) during API calls
- `Generator` interface for testable client design

### Security

- Prevent accidental overwrite of existing files; require `--force` to overwrite
- Add Image Bomb prevention: check PNG dimensions before decoding to prevent OOM attacks

## [0.1.0] - 2026-04-12

### Added

- Text-to-image generation via Vertex AI Gemini 2.5 Flash
- Image editing with input images (`-i`, repeatable)
- PNG and JPEG output with automatic format detection from file extension
- PNG-to-JPEG conversion when model returns PNG but JPEG is requested
- Prompt injection protection using nlk/guard nonce-tagged XML wrapping
- Input image validation (magic bytes, file size, path traversal prevention)
- Token usage display on stderr
- Configuration via environment variables (`GEMIMAGE_*`) and TOML config file
- gem-cli compatible configuration pattern (env > config file > defaults)
