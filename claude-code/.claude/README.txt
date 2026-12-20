.claude — what each subfolder does
==================================

Trimmed layout: rules + hooks + a few skills + reusable agents.


skills/
  Slash workflows you start yourself.
  Kept: /terraform-plan, /terraform-apply, /security-scan
  Example: /terraform-plan dev


agents/
  Read-only reviewers (reusable on other projects).
  Kept: terraform-reviewer, security-auditor, pipeline-reviewer, k8s-validator,
        doc-reviewer, cost-reviewer
  Example: ask Claude to run terraform-reviewer after .tf edits



rules/
  Conventions loaded automatically when Claude edits matching files.
  Example: rules/terraform.md for terraform/**/*.tf


hooks/
  Scripts around Claude’s tool use (block destroy, secrets, etc.).
  Wired in settings.json.


settings.json
  Shared project settings (hooks). Committed.


settings.local.json
  Machine-only prefs. Not for shared safety rules.
