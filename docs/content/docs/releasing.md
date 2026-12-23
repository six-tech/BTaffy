---
title: Releasing
description: How BTaffy versions tags to match upstream Taffy and package.blood, runs release.yml verification, and publishes GitHub Releases for blood pkg add.
group: Project
order: 100
---

BTaffy tracks upstream Taffy version numbers directly (`v0.17.0` matches Taffy `v0.17.0`) and distributes releases as immutable Git tags backed by GitHub Releases.

## Depend on a release

Install with the Blood CLI:

```sh
blood pkg add github:six-tech/BTaffy@vX.Y.Z
```

Or add the Git dependency directly to `package.blood`:

```blood
Dep {
    name: "btaffy"
    source: .Git { url: "https://github.com/six-tech/BTaffy", tag: "v0.17.0" }
}
```

## Versioning policy

The `version` field in `package.blood` must match the Git tag without the leading `v` (for example, tag `v0.17.0` requires `version: "0.17.0"`).

- Upstream Taffy parity updates bump to match the targeted Taffy release.
- Blood-only fixes before a new upstream release use patch tags or follow-up releases; release tags are never moved or deleted once published.

## Automated release workflow (`.github/workflows/release.yml`)

Pushing a tag matching `v*.*.*` (or manually triggering `workflow_dispatch` with a `tag` input) runs the release pipeline on `ubuntu-24.04`:

1. **Validate tag format** — confirms `vX.Y.Z` syntax and extracts `X.Y.Z`.
2. **Verify `package.blood` version** — fails immediately if `package.blood` does not match the tag.
3. **Install Blood toolchain** — installs the pinned Blood version (`0.0.19`) and ensures Clang 16+ is available.
4. **Full release gate** — runs `blood check`, `blood lint`, and `blood test --release --all-reaching` (all **343** targets and **7,360** XML fixtures).
5. **Archive and checksum** — builds `btaffy-<version>.tar.gz` via `git archive` and writes `SHA256SUMS.txt`.
6. **Publish GitHub Release** — creates or updates the release with the tarball, checksums, generated notes, and copy-paste install snippets.

## Checklist for cutting a release

1. Confirm `package.blood` has the target `version: "X.Y.Z"`.
2. Verify `master` CI is green on both `ubuntu-24.04` and `macos-15`.
3. Tag and push:

```sh
git tag v0.17.0
git push origin v0.17.0
```

4. Wait for `.github/workflows/release.yml` to finish and confirm the release archive and `SHA256SUMS.txt` appear on the GitHub Releases page.

## Documentation deployments

`.github/workflows/docs.yml` builds `docs/` with `pnpm build` and runs `pnpm check:links` on every pull request touching `docs/` or the workflow, and deploys to GitHub Pages on pushes to `master`.

## Next

- [Get started](./getting-started.md) shows how to add BTaffy and run your first layout.
- [Testing](./testing.md) lists the checks that gate every release.
