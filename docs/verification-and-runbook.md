# Verification evidence and troubleshooting

Reviewed 2026-11-28. Source revision: `5c4f876`.

## Observed successful GitHub Actions runs

- https://github.com/egekarabey35/compliance-as-code-pipeline/actions/runs/41742162501

## Review and operating notes

- Local audit generator tests: 3/3 passed, including missing evidence and multiple scanner findings.
- The active root CI runs Conftest on a safe deployment and negative Kubernetes/Terraform fixtures, plus Python audit tests.
- Troubleshooting: distinguish a scanner crash or missing report from a clean scan. Reproduce a failed rule with a fixture, fix the workload and re-run checks.
- This is a policy and evidence demonstration, not an external audit. The nested full pipeline still requires cloud configuration; do not invent scanner results.

AI-assisted documentation update. The cited workflow runs predate this documentation commit; check current Actions status separately.
