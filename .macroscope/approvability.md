---
neverApprove:
  - ".macroscope/**"
  - ".github/**"
waitsFor: ["*"]
---

Approve a pull request only if every CI check on it passed. If any check failed or its result is unknown, a person has to review the pull request.
