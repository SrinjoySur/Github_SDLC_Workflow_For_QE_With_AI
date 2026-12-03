---
description: "Use when creating or modifying Git ignore rules and protecting secret-bearing files."
applyTo: "**/.gitignore"
---

# Git Ignore Safety

- Create a repository-root `.gitignore` when absent; otherwise preserve existing rules and append the required protections without overwriting user content.
- Cover environment files, secret-bearing configuration such as `config.json`, credentials, private key material, and local workflow state. Prefer narrowly scoped project-specific patterns when possible. Allow example or template files only when they contain nonsecret placeholders and have been confirmed safe.
- Verify ignore behavior with `git check-ignore --no-index` against synthetic path names. Check tracked and staged path names separately: ignore rules do not untrack files or remove historical commits. Do not open sensitive files to validate patterns.
- If patterns hide a legitimate nonsecret file, discuss a narrow exception with the user; never use an exception or force-add to commit secrets. If a protected path is already tracked or staged, stop and report the path without reading its contents or changing its Git status without authorization.