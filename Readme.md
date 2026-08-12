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

This is upstream's exact source with **only** the two unguarded loops fixed (the `findBox` loop that HEIF
relies on was already guarded upstream):

- `lib/types/icns.ts` — bail out of the entry loop when the entry length is `<= 0`.
- `lib/types/jxl.ts` — require the `jxlp` scan offset to move strictly forward each iteration.

Both guards only change behaviour on the malformed inputs that previously hung the process; dimensions
returned for all well-formed images are unchanged. Nothing else is modified.

## Which version to install

The fork keeps **the same version numbers as upstream** (it's a different package name, so there is no
clash) — pick the one that matches whatever your tree already resolves:

| Install | Mirrors | API |
|---------|---------|-----|
| `safe-image-size@2.0.2` | `image-size@2.0.2` | ESM + CJS (dual), `image-size` v2 API |
| `safe-image-size@1.2.1` | `image-size@1.2.1` | CommonJS, `image-size` v1 API (this is what **metro** needs) |

Check your tree with `npm ls image-size` and pick the major that matches. The `main` branch builds the
`2.0.2` (dual ESM/CJS) line; the `safe/1.x` branch builds the `1.2.1` (CommonJS) line.

## Usage — override the transitive dependency

Add an [npm `overrides`](https://docs.npmjs.com/cli/v10/configuring-npm/package-json#overrides) alias so
every copy of `image-size` in your tree resolves to this fork, then regenerate the lockfile:

```jsonc
// package.json  (metro / React Native / most 1.x consumers)
"overrides": {
  "image-size": "npm:safe-image-size@1.2.1"
}
```

```jsonc
// package.json  (projects on image-size v2)
"overrides": {
  "image-size": "npm:safe-image-size@2.0.2"
}
```

```bash
npm install   # regenerate package-lock.json — SCA scanners read the lockfile
```

`require('image-size')` / `import` keep working unchanged: npm installs the fork at `node_modules/image-size`,
so it is a true drop-in.

> **Yarn / pnpm:** use `resolutions` (`"image-size": "npm:safe-image-size@1.2.1"`) or pnpm
> `overrides` respectively.

## Relationship to upstream

Tracking `image-size` — see the original project for full API docs and license. This fork carries the
upstream MIT license unchanged and adds only the security patches described above. If upstream is ever
un-archived and fixes these CVEs, prefer migrating back.
