<!-- markdownlint-disable -->

# Hardening Report: GitGuardian--ggshield-action/v1.56.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **GitGuardian--ggshield-action/v1.56.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not a SHA256 digest: `image: "docker://gitguardian/ggshield:v1.56.0"`. Pin it by digest, e.g. `docker://gitguardian/ggshield@sha256:<digest> # v1.56.0`.

Locations:

- `action.yml:17`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 330b9c4..84e0bf8 100644
--- a/action.yml
+++ b/action.yml
@@ -14,7 +14,7 @@ branding:
   color: "blue"
 runs:
   using: "docker"
-  image: "docker://gitguardian/ggshield:v1.56.0"
+  image: "docker://gitguardian/ggshield:v1.56.0@sha256:0b016c9530c3df9700ef5703322195c3d53fc1653505a811a59218f1f811bc4a"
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

Pinned runs.image to docker://gitguardian/ggshield:v1.56.0@sha256:0b016c9530c3df9700ef5703322195c3d53fc1653505a811a59218f1f811bc4a (digest looked up; same as prior harden), keeping docker:// scheme and tag inline. Docker args left untouched.

