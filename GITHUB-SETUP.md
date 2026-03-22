# GitHub Setup for Hat Registry Sandbox

This repo is ready to be pushed to GitHub as the first real sandbox for validating the Hat Registry end to end.

Recommended repo name:
- hat-registry-sandbox

Suggested GitHub owner:
- mikeyobrien

## What is already prepared
- three collection packages under `collections/`
- a local canonical sandbox index under `hat-registry-index/collections.v1.json`
- local git history initialized
- tags created:
  - `v1.2.0`
  - `v1.3.0`
  - `v0.1.0`
  - `sandbox-initial`

## Suggested GitHub steps

1. Create the repo on GitHub:
- `mikeyobrien/hat-registry-sandbox`

2. Add the remote locally:
```bash
cd hat-registry-sandbox
git branch -M main
git remote add origin git@github.com:mikeyobrien/hat-registry-sandbox.git
```

3. Push branch and tags:
```bash
git push -u origin main
git push --tags
```

4. Optional: create GitHub Releases for:
- `v1.2.0`
- `v1.3.0`
- `v0.1.0`

## After pushing
Update the main canonical registry index if needed so source URLs point at the real repo/tag URLs instead of placeholders.

The Astro app already expects this style of provenance model:
- repo URL
- source ref type
- source ref
- source URL
- manifest URL
- docs URL
- artifact URL
- lineage metadata
