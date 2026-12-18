<!-- markdownlint-disable -->

# Hardening Report: super-linter--super-linter/v8.6.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **super-linter--super-linter/v8.6.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/super-linter/super-linter:v8.6.0"`. Whoever controls that tag can repoint it to a different image. Pin it to a digest, e.g. `docker://ghcr.io/super-linter/super-linter@sha256:<digest> # v8.6.0`.

Locations:

- `action.yml:7`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/super-linter/super-linter:v8.6.0@sha256:35955a2af8395c8224c7072732b91350f7f02c2ae9ee751842776ef29092a6cc. I looked up the digest with lookup_container_digest rather than guessing it. The docker:// scheme and the v8.6.0 tag are still in the reference. Nothing was run to test the change.

