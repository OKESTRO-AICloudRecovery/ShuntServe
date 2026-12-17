# Contributing to ShuntServe

## Reporting a problem

Search [ShuntServe issues](https://github.com/OKESTRO-AICloudRecovery/ShuntServe/issues)
before opening a new report. Use this tracker for problems with ShuntServe,
including its [modified vLLM engine](submodules/vLLM/). The
[vLLM contribution guide](submodules/vLLM/CONTRIBUTING.md) covers upstream vLLM.

To help others reproduce the problem, include the following details.

- The commit (`git rev-parse HEAD`) and a minimal command or script that
  reproduces the problem.
- What you expected, what happened, and the relevant error output.
- For GPU runs, the model, the GPU types and counts per node, and the CUDA
  and NCCL versions.

Remove credentials, private IP addresses, and sensitive prompts from logs and
configuration files before sharing them.

## Opening a pull request

Create a branch from `main` in your fork. Keep the pull request focused on
one change. Describe what changed, why, and how you verified it. If a check
required hardware you didn't have, mention which check you skipped.

You can check [reference figures](ArtifactEvaluation/ReferenceData/) with
`pytest tests/test_figures.py` from the repository root. Add `-k interruption`
to run only the interruption notebooks. The [test](tests/test_figures.py)
executes notebooks in place, so review `git diff` for generated output before
committing.
