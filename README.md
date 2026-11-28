# Compliance-as-Code Pipeline

This repository contains a policy-as-code and audit-evidence demonstration using Checkov, OPA/Conftest, Trivy, Gitleaks, Terraform, GitHub Actions workflow definitions, and Cosign.

## Project location

The main project and its detailed documentation are located in the [compliance-as-code-pipeline subdirectory](./compliance-as-code-pipeline/).

- [Project README](./compliance-as-code-pipeline/README.md)
- [Workflow definition](./compliance-as-code-pipeline/.github/workflows/compliance.yaml)
- [Policy files](./compliance-as-code-pipeline/policies/)
- [Infrastructure examples](./compliance-as-code-pipeline/infrastructure/)
- [Audit pack generator](./compliance-as-code-pipeline/scripts/generate-audit-pack.py)
- [Test fixtures](./compliance-as-code-pipeline/test-workloads/)

## Notes for reviewers

The full cloud pipeline is stored in the subdirectory and is not automatically triggered from there. A separate [root offline policy-test workflow](.github/workflows/policy-tests.yml) runs Conftest positive and negative fixtures plus audit-generator unit tests on pushes and pull requests.

The workflow configuration refers to example cloud resources that require configuration before end-to-end execution. This is an educational implementation and does not constitute an independently verified compliance audit.

Other top-level folders contain runtime-security examples; the [separate Falco repository](https://github.com/egekarabey35/falco-runtime-security) documents that work.

Please inspect the linked subdirectory for the compliance implementation.

## Verification evidence and troubleshooting

See the [verification and runbook](docs/verification-and-runbook.md) for successful CI links, reviewed checks, limitations and diagnostic steps.
