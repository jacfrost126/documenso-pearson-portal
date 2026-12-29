# Documenso portal patch

A small change to [Documenso](https://github.com/documenso/documenso) so that a company's own
web app can show Documenso inside its navigation and sign its users in without an extra click.

This repository publishes the modified source as required by Documenso's licence (AGPL-3.0): it
holds the exact patch applied on top of an unmodified upstream release, and the workflow that
builds the image from it.

## What it changes

Upstream version: **v2.10.1** (commit `36c10d1a9267d20dea90c9e2ed2d22ad89422333`).
Two files, both in Documenso's AGPL-licensed code. Nothing under `packages/ee` is touched or used.

| File | Change | Setting (off by default) |
|---|---|---|
| `apps/remix/server/security-headers.ts` | The full app may be framed by listed https origins, in addition to itself. Only exact https origins are accepted; anything else is ignored. | `NEXT_PRIVATE_FRAME_ANCESTORS` |
| `apps/remix/app/components/forms/signin.tsx` | When the sign-in page is framed, or was opened with `?sso=...`, start the configured OIDC sign-in without a click (at most once a minute). A plain direct visit is unchanged. | `NEXT_PUBLIC_OIDC_AUTO_START_IN_FRAME=true` |

With neither setting present the build behaves exactly like upstream v2.10.1.

## Get the full modified source

```bash
git clone --depth 1 --branch v2.10.1 https://github.com/documenso/documenso
cd documenso
git apply ../patches/0001-portal-framing-and-oidc-auto-start.patch
```

## Build

`.github/workflows/build.yml` does the steps above and builds upstream's own `docker/Dockerfile`,
then pushes `ghcr.io/<owner>/documenso-pearson-portal:2.10.1-portal<N>`.

## Licence

The patch is a modification of Documenso and is licensed under the GNU Affero General Public
License v3.0, the same as the files it changes. See `LICENSE`. Documenso is © Documenso, Inc.
