<!-- markdownlint-disable -->

# Hardening Report: GitGuardian--ggshield-action/v1.57.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **GitGuardian--ggshield-action/v1.57.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a changeable tag instead of an immutable SHA256 digest: `image: "docker://gitguardian/ggshield:v1.57.0"`. Whoever controls that tag can point it at a different image. Pin it by digest, e.g. `docker://gitguardian/ggshield@sha256:<digest> # v1.57.0`.

Locations:

- `action.yml:17`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8c72d90..adcbc38 100644
--- a/action.yml
+++ b/action.yml
@@ -14,7 +14,7 @@ branding:
   color: "blue"
 runs:
   using: "docker"
-  image: "docker://gitguardian/ggshield:v1.57.0"
+  image: "docker://gitguardian/ggshield:v1.57.0@sha256:d3d524a9c4b8ec938c75f5a2517b1c53805e141d5b57eeedd42ceb402c3285ff"
   entrypoint: "/app/docker/actions-secret-entrypoint.sh"
   args:
     - ${{ inputs.args }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://gitguardian/ggshield:v1.57.0@sha256:d3d524a9c4b8ec938c75f5a2517b1c53805e141d5b57eeedd42ceb402c3285ff (digest looked up; matches prior harden). Kept docker:// scheme and inline tag; args left unchanged.

