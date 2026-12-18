<!-- markdownlint-disable -->

# Hardening Report: super-linter--super-linter/v8.7.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **super-linter--super-linter/v8.7.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a tag that can change instead of a SHA digest: `image: "docker://ghcr.io/super-linter/super-linter:v8.7.0"`. Pin it to a digest, e.g. `docker://ghcr.io/super-linter/super-linter@sha256:<digest> # v8.7.0`.

Locations:

- `action.yml:7`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/super-linter/super-linter:v8.7.0@sha256:c05768164eed53bac7c82aade7a14a76955206d4962cd41be97118db96fa5996, keeping the docker:// scheme and the inline tag.

