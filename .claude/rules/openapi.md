---
description: API documentation text — concise Korean descriptions in consistent terms and 합쇼체, with standard OpenAPI fields instead of prose.
paths:
  - "**/*{Controller,controller,Dto,dto,Request,Response,request,response}*.{kt,java,ts}"
  - "**/openapi.{json,yaml,yml}"
  - "**/swagger.{json,yaml,yml}"
---

# OpenAPI Documentation

- Keep descriptions short. Explain only the behavior that the caller must know.
- Use consistent Korean terms and sentence endings. Use short noun phrases for summaries and labels, and
  합쇼체 for full sentences.
- Use the standard OpenAPI fields for types, required properties, limits, security requirements, status
  codes and examples. Do not write prose that repeats those fields.
- Do not use em dashes, middle dots or parentheses in prose.

Adapted from team-cowork/cowork-server (MIT).
