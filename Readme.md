# safe-image-size

A **security fork of [`image-size`](https://www.npmjs.com/package/image-size)** that patches two
Denial-of-Service vulnerabilities the upstream project will not fix.

Upstream `image-size` is **archived and unmaintained**, and *every* published version — including the
latest, `2.0.2` — is flagged for two high-severity DoS advisories with **no fixed release available**:

| Advisory | CVE | Parser | Root cause |
|----------|-----|--------|------------|
| [GHSA-w3rx-r6r6-pgpr](https://github.com/advisories/GHSA-w3rx-r6r6-pgpr) | CVE-2025-71330 | ICNS | An entry-length field of `0` never advances the read offset → infinite loop + unbounded memory growth. |
| [GHSA-5p2g-fcmc-qvqq](https://github.com/advisories/GHSA-5p2g-fcmc-qvqq) | CVE-2025-71329 | JXL (+ HEIF) | A zero-size `jxlp` box never advances the scan offset → infinite loop. |

Because there is no patched upstream version, SCA scanners such as **Checkmarx**, Snyk, and GitHub/Azure
Advanced Security keep reporting the advisory on any project that (often transitively, e.g. via **metro** /
React Native) pulls in `image-size`. This fork exists so you can **override that transitive dependency with a
patched, differently-named package** — which removes the vulnerable `image-size` coordinate from your
lockfile and clears the finding, while keeping identical behaviour for every valid image.

## What changed vs. upstream

Upstream's exact source with **only** the unguarded loops fixed:

- `lib/types/icns.ts` — bail out of the entry loop when the entry length is `<= 0` (CVE-2025-71330).
- `lib/types/jxl.ts` — require the `jxlp` scan offset to move strictly forward each iteration (CVE-2025-71329).
  *(1.x / 2.x only — the `0.x` line has no JXL/HEIF parser, so that CVE does not apply there.)*

Both guards only change behaviour on the malformed inputs that previously hung the process; dimensions
returned for all well-formed images are unchanged. Nothing else is modified.

## Which version to install

The fork keeps **the same version numbers as upstream** (it's a different package name, so there is no
clash) — pick the one that matches whatever your tree already resolves (`npm ls image-size`):

| Install | Mirrors | API |
|---------|---------|-----|
| `safe-image-size@2.0.2` | `image-size@2.0.2` | ESM + CJS (dual), v2 API |
| `safe-image-size@1.2.1` | `image-size@1.2.1` | CommonJS, v1 API (this is what **metro** needs) |
| `safe-image-size@0.9.7` | `image-size@0.9.7` | CommonJS, v0 API (legacy consumers) |

Branches: `main` → `2.0.2`, `safe/1.x` / `v1.2.1` → `1.2.1`, `safe/0.x` / `v0.9.7` → `0.9.7`.

## Usage — override the transitive dependency

Add an [npm `overrides`](https://docs.npmjs.com/cli/v10/configuring-npm/package-json#overrides) alias so
every copy of `image-size` in your tree resolves to this fork, then regenerate the lockfile:

```jsonc
// package.json  (metro / React Native / most 1.x consumers)
"overrides": { "image-size": "npm:safe-image-size@1.2.1" }
```
```jsonc
// image-size v2 consumers
"overrides": { "image-size": "npm:safe-image-size@2.0.2" }
```
```jsonc
// legacy image-size v0.x consumers
"overrides": { "image-size": "npm:safe-image-size@0.9.7" }
```

```bash
npm install   # regenerate package-lock.json — SCA scanners read the lockfile
```

`require('image-size')` / `import` keep working unchanged: npm installs the fork at `node_modules/image-size`,
so it is a true drop-in.

> **Yarn / pnpm:** use `resolutions` or pnpm `overrides` with the same `npm:safe-image-size@<version>` target.
> On npm the non-latest lines are also reachable by dist-tag (`@legacy` → 1.2.1, `@legacy-0x` → 0.9.7).

## Relationship to upstream

Tracking `image-size` — see the original project for full API docs and license. This fork carries the
upstream MIT license unchanged and adds only the security patches described above. If upstream is ever
un-archived and fixes these CVEs, prefer migrating back.
