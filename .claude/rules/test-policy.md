---
description: Unit tests for core business logic stay; regression and integration tests are written only while developing and deleted before commit. CI and coverage discovery are left alone.
---

# Test Policy

- Write and run unit tests for core business logic.
- Avoid regression and integration tests. When one is necessary during development, write it, run it,
  then delete it before committing, so that it is not part of the final deliverable.
- This test-authoring policy does not restrict CI or coverage discovery. Keep each module's normal test
  command; do not add test allowlists.
- Tests of these kinds that the repository already has are not affected by this policy. Do not delete
  them only because of their kind.
