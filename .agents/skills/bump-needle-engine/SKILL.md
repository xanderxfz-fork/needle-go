---
name: bump-needle-engine
description: Bump the pinned Cactus Needle engine artifacts for needle-go. Use when asked to "bump the engine/lib to the latest version", update pinned wheel checksums/filenames, refresh the Hugging Face revision, or verify the needle3.cact base-weight checksum. Covers both generation 2 (needle2) and generation 3 (needle3).
---

# Bump the pinned Needle engine artifacts

This repo pins native engine libraries and base weights by version + SHA-256 so
downloads are reproducible and verified. Everything lives in `fetch.go`:

- `EngineVersion` — pinned Generation 3 version (const block at the top).
- `huggingFaceRepo` / `huggingFaceRevision` — HF repo + pinned commit.
- `artifacts` — map of `Platform` → `engineArtifact{filename, checksum, archivePath, libraryName}` for Generation 3.
- `artifactsV2` — same shape for Generation 2 (repo `Cactus-Compute/needle2`).
- `baseWeights` — the `needle3.cact` model weights (`filename` == `libraryName`, no `archivePath`).

`README.md` also mentions the pinned version in prose (search for the old version string).

## Key fact: checksums come from HF LFS oids

Hugging Face stores binaries as Git-LFS objects. The `oid sha256:...` in an LFS
pointer **is the SHA-256 of the file's contents** — exactly the value this repo
puts in `checksum`. Do NOT download the file just to hash it; read the pointer:

- Raw file (returns the pointer text): `https://huggingface.co/<repo>/raw/<revision>/<path>`
- Or the tree API with LFS metadata: `https://huggingface.co/api/models/<repo>/tree/main/<dir>?expand=true`

A checksum only changes when the file's bytes change. Engine wheels are rebuilt
on every production build, so their checksums usually change. The base weights
(`needle3.cact`) are content-addressed and typically unchanged across a version
bump — leave `baseWeights` alone unless its pointer sha actually changes.

## Procedure

1. **Find the latest release version and revision.**
   Fetch `https://huggingface.co/api/models/Cactus-Compute/needle3`.
   - Latest revision = the top-level `sha`.
   - Latest version = the highest `python/cactus_needle-<ver>-*.whl` in `siblings`.
   Read `fetch.go` first to see the currently pinned values.

2. **Update the Python wheel filenames + checksums for each platform.**
   Fetch the `python` directory with LFS metadata:
   `https://huggingface.co/api/models/Cactus-Compute/needle3/tree/main/python?expand=true`
   Each entry's `path` has the filename and `lfs.oid` has the sha256. (The
   response can be large/truncated; if the needed entries are missing, fetch
   individual raw pointers.) Platform → wheel suffix mapping:

   | Platform const              | wheel filename suffix                    | archivePath / libraryName        |
   |-----------------------------|------------------------------------------|----------------------------------|
   | `PlatformDarwinARM64`       | `macosx_11_0_arm64.whl`                  | `needle/libneedle3.dylib`        |
   | `PlatformDarwinAMD64`       | `macosx_11_0_x86_64.whl`                 | `needle/libneedle3.dylib`        |
   | `PlatformLinuxARM64`        | `manylinux2014_aarch64.whl`              | `needle/libneedle3.so`           |
   | `PlatformLinuxAMD64`        | `manylinux2014_x86_64.whl`               | `needle/libneedle3.so`           |
   | `PlatformLinuxARM64Musl`    | `musllinux_1_2_aarch64.whl`              | `needle/libneedle3.so`           |
   | `PlatformLinuxAMD64Musl`    | `musllinux_1_2_x86_64.whl`               | `needle/libneedle3.so`           |
   | `PlatformWindowsAMD64`      | `win_amd64.whl`                          | `needle/libneedle3.dll`          |
   | `PlatformWindowsARM64`      | `win_arm64.whl`                          | `needle/libneedle3.dll`          |

   Prefix is always `cactus_needle-<version>-py3-none-`. `archivePath` and
   `libraryName` do not change between versions.

3. **Update `EngineVersion`** to the new version in the const block.

4. **Update `huggingFaceRevision`** if the repo `sha` changed from the pinned value.

5. **Check `baseWeights`.** Fetch
   `https://huggingface.co/Cactus-Compute/needle3/raw/<revision>/needle3.cact`
   and compare its `oid sha256:` to the existing `checksum`. Update only if it
   differs; otherwise leave the whole `baseWeights` block unchanged.

6. **Update docs.** Change the version referenced in `README.md` (e.g. the
   "downloads and caches the pinned Needle 3 engine (x.y.z)" line).

7. **Verify.** Run `go build ./...` and `go test ./...`. Tests derive the wheel
   filename prefix from `EngineVersion` (see `fetch_test.go`), so a stale
   filename/version mismatch will fail loudly.

## Generation 2 (legacy)

Generation 2 is pinned separately via `artifactsV2` and the `releaseFor(2)`
block (`version`, `repo: "Cactus-Compute/needle2"`, `revision`). It does not use
`baseWeights`. Use the same procedure against `Cactus-Compute/needle2`, but
note its wheel prefix and `archivePath`/`libraryName`
(`needle/libneedle.dylib|so|dll`).

## Guardrails

- Never invent or guess a checksum; always read it from the HF LFS pointer/API.
- Keep the pinned revision fixed to a commit SHA (not `main`) so downloads are reproducible.
- If the file content didn't change, do not touch its checksum — a no-op "bump" is correct.
