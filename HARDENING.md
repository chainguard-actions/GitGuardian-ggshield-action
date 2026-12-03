<!-- markdownlint-disable -->

# Hardening Report: GitGuardian--ggshield-action/v1.56.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **GitGuardian--ggshield-action/v1.56.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag instead of a SHA digest: `image: "docker://gitguardian/ggshield:v1.56.1"`. Pin to `gitguardian/ggshield@sha256:<digest> # v1.56.1`.

Locations:

- `action.yml:17`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f5405b6..95e1794 100644
--- a/action.yml
+++ b/action.yml
@@ -14,7 +14,7 @@ branding:
   color: "blue"
 runs:
   using: "docker"
-  image: "docker://gitguardian/ggshield:v1.56.1"
+  image: "docker://gitguardian/ggshield:v1.56.1@sha256:16be3720bb9ef6fc7b4768d6b8c546cf836c8e9fa19a1012556bbaf8af5c4983"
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

Pinned the image in action.yml by digest: docker://gitguardian/ggshield:v1.56.1@sha256:16be3720bb9ef6fc7b4768d6b8c546cf836c8e9fa19a1012556bbaf8af5c4983. I got the digest from the registry lookup, and it is the same one the previous harden used. The docker:// prefix and the v1.56.1 tag stay in the reference as before. I left the args as upstream wrote them, because a Docker action passes them to the container without a shell.

