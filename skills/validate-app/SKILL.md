---
name: validate-app
description: >-
  Use when the user asks to validate, review, audit, or check a Cribl app, or
  provides an app's `.tgz` package or project folder for review.
argument-hint: "[file-or-folder-path]"
---

# Cribl App Validator

Check the app in `$ARGUMENTS` against Cribl's own guides. Report what passes,
what needs to change, and why.

- [Builder Guide][guide]: packaging, permissions, external hosts, secrets and
  storage
- [Hello Cribl App][hello]: Cribl's reference app

To check an app's brief or a pull request, use the `app-validate` and
`review-pr` skills in the [Cribl app plugins][plugins].

[guide]: https://docs.cribl.io/apps/builder-guide/
[hello]: https://github.com/criblapps/cribl-hello-apps
[plugins]: https://github.com/Cribl-Community/claude-cribl-app-plugins
