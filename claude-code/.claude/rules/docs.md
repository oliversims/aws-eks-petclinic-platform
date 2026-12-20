---
paths:
  - "docs/**/*.md"
---

# Documentation Rules

Day-to-day ops live in `dev-deploy.txt`, `prod-deploy.txt`, `destroy-env.txt`, and `scripts/README.txt`.
`docs/` is architecture + ADRs only. Do not recreate removed runbooks/backlog/spec files.

## Directory Structure

```
docs/
├── architecture.md
└── adr/
    ├── 0001-network-layout.md
    ├── 0002-eks-over-ecs.md
    ├── 0003-shared-rds.md
    ├── 0004-plain-yaml-over-helm.md
    ├── 0005-github-actions-oidc.md
    ├── 0006-single-az-rds.md
    ├── 0007-helm-over-plain-yaml.md
    ├── 0008-argocd-gitops.md
    ├── 0009-karpenter.md
    ├── 0010-ecr-private.md
    ├── 0011-secrets-manager.md
    ├── 0012-externaldns.md
    └── 0013-loki-over-cloudwatch.md
```

ADR numbering: **0009 Karpenter**, **0010 ECR**, **0011 Secrets Manager**, **0012 ExternalDNS**, **0013 Loki**. 0004 is superseded by ADR-0007.

## Writing Conventions

1. Audience: DevOps/Cloud engineers who know AWS + K8s.
2. Tone: Direct; prefer commands over filler.
3. Format: H1 title, Last Updated, short purpose.
4. No secrets, passwords, API keys, or personal emails.
5. Link ADRs for “why”; link `dev-deploy.txt` / `prod-deploy.txt` for deploy steps.

## What NOT to Include

- Do not recreate `technical-spec.md`, `jira-backlog.md`, `runbook.md`, `incident-playbook.md`, `dr-plan.md`, `monitoring-guide.md`, `secret-rotation.md`, `compliance-checklist.md`, or `onboarding.md`
- No `docs/helm-guide.md`, `docs/cost.md`, `docs/terraform-ops.md`
