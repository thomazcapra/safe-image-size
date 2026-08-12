# safe-image-size

A **security fork of [`image-size`](https://www.npmjs.com/package/image-size)** that patches two
Denial-of-Service vulnerabilities the upstream project will not fix.

Upstream `image-size` is **archived and unmaintained**, and *every* published version — including the
latest, `2.0.2` — is flagged for two high-severity DoS advisories with **no fixed release available**:

| Advisory | CVE | Parser | Root cause |
|----------|-----|--------|------------|
| [GHSA-w3rx-r6r6-pgpr](https://github.com/advisories/GHSA-w3rx-r6r6-pgpr) | CVE-2025-71330 | ICNS | An entry-length field of `0` never advances the read offset → infinite loop + unbounded memory growth. |
| [GHSA-5p2g-fcmc-qvqq](https://github.com/advisories/GHSA-5p2g-fcmc-qvqq) | CVE-2025-71329 | JXL (+ HEIF) | A zero-size `jxlp` box never advances the scan offset → infinite loop. |

## ⚠️ Read this before picking a version

`3.0.0` is **not a new API**. It contains exactly the same code as `safe-image-size@1.2.1` —
the patched **v1 CommonJS** build (`require('image-size')` returns the sizing function directly),
which is what **metro / React Native** needs.

The only reason the major was raised to `3.x` is **SCA scanner behaviour**:

> npm installs an aliased override (`"image-size": "npm:safe-image-size@..."`) at the path
> `node_modules/image-size`. Some SCA scanners — Checkmarx among them — derive package identity from
> that **path**, ignore the `name` field that says `safe-image-size`, and therefore re-create the
> vulnerable coordinate `image-size@<version>`. Since the advisories affect everything **through
> `2.0.2`**, a fork version **above `2.0.2`** falls outside the affected range and stops matching.

So `3.0.0` exists purely so the alias resolves to a version number outside the advisory range, while
still shipping the patched 1.x code. If your scanner isn't confused by npm aliases, `1.2.1` is the
semantically honest choice and is functionally identical.

## Which version to install

| Install | Code | API | Use when |
|---|---|---|---|
| `safe-image-size@3.0.0` | patched `image-size@1.2.1` | **v1** CommonJS | You override via an npm alias **and** your SCA scanner mis-attributes it to `image-size` |
| `safe-image-size@1.2.1` | patched `image-size@1.2.1` | **v1** CommonJS | Normal use — same code, honest version number |
| `safe-image-size@2.0.2` | patched `image-size@2.0.2` | **v2** ESM + CJS | You were already on `image-size` v2 |
| `safe-image-size@0.9.7` | patched `image-size@0.9.7` | **v0** CommonJS | Legacy v0 consumers (no JXL/HEIF parser, so CVE-2025-71329 is N/A) |

Check what your tree resolves with `npm ls image-size`.

## What changed vs. upstream

Upstream's exact source with **only** the unguarded loops fixed:

- `lib/types/icns.ts` — bail out of the entry loop when the entry length is `<= 0` (CVE-2025-71330).
- `lib/types/jxl.ts` — require the `jxlp` scan offset to move strictly forward (CVE-2025-71329).

Both guards only change behaviour on the malformed inputs that previously hung the process; dimensions
returned for all well-formed images are unchanged. Nothing else is modified.

## Usage — override the transitive dependency

```jsonc
// package.json
"overrides": { "image-size": "npm:safe-image-size@3.0.0" }
```

```bash
npm install   # regenerate package-lock.json — SCA scanners read the lockfile
```

`require('image-size')` keeps working unchanged: npm installs the fork at `node_modules/image-size`,
so it is a true drop-in.

> **Yarn / pnpm:** use `resolutions` or pnpm `overrides` with the same `npm:safe-image-size@<version>` target.

## Branches

`main` → `2.0.2` · `v1.2.1` → `1.2.1` · `v3.0.0` → `3.0.0` (same code as `1.2.1`) · `v0.9.7` → `0.9.7`

## Relationship to upstream

Tracking `image-size` — see the original project for full API docs and license. This fork carries the
upstream MIT license unchanged and adds only the security patches described above. If upstream is ever
un-archived and fixes these CVEs, prefer migrating back.
