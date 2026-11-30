---
description: Keep each README in its established format, and write separate docs only for lasting knowledge the code cannot show.
paths:
  - "**/README.{md,adoc}"
  - "**/docs/**/*.md"
---

# Documentation

- Preserve the established README format: section order, headings and table layouts. Read the peer
  READMEs before you edit one. Do not add one-off sections or widen a README's scope.
- When modules share a README structure, keep every update inside that structure. Root and nested
  documentation READMEs keep their own formats.
- Document important, lasting knowledge separately only when nobody can find or infer it by exploring the
  code. Update a suitable existing document, or add a focused file in the relevant `docs/` directory. Do
  not add it as a new README section.
- Read the source code, configuration and scripts before you decide that something needs a document. Do
  not write documents that only restate what those files already show.

Adapted from team-cowork/cowork-server (MIT).
