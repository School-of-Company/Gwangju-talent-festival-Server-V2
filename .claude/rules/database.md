---
description: Database changes — never edit a committed migration, follow the project's migration and naming patterns, and reference other services by ID without foreign keys.
paths:
  - "**/db/migration/**"
  - "**/migrations/**"
  - "**/*{Entity,Repository,entity,repository}.{kt,java,ts}"
  - "**/{entity,entities,repository,repositories}/**"
  - "**/*.schema.ts"
---

# Database

- Do not edit a migration that is already committed. Add a new one.
- Name a new migration with the pattern the existing migrations use, and give it the next version in that
  service.
- Name new tables and constraints with the pattern the existing schema uses. Do not rename existing
  tables to match a new pattern.
- A reference to another service's data is a scalar ID without a database foreign key. Record the source
  service, table and column in the column comment.

Adapted from team-cowork/cowork-server (MIT).
