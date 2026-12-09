# Image provenance (recorded 2026-12-09)

| Release | Tags | Digest | Version reported by image | Branch tip when recorded |
|---|---|---|---|---|
| blue | `blue`, `1.0.0-blue` | `sha256:2577629886c3f8e85400c83e7a23af2a18e9df440e7334356548d32f4fc64343` | blue | `blue` @ 07b21d5 |
| green | `green`, `1.0.0-green` | `sha256:c05a1bd2b43a15a7c1f2321ecb23667fa561a6c1ffc733b3482f4c76a5e43995` | green | `green` @ 1bb9950 |

- The Deployments pin these digests, so a re-pushed `blue` or `green` tag cannot change what runs.
- Version was verified with `docker run --rm <image> cat /app/version.json`.
- The images were built in an earlier session. The branch tips above are the current commits; the exact build commit was not recorded at the time and is not claimed here.
- The `blue` and `green` branches differ only in `app/version.json` (`git diff --stat blue green -- app k8s scripts`).
- From now on, build with `docker build -t kaj1/bluegreen-app:<version>-<color> --label git.commit=$(git rev-parse --short HEAD) app`.
