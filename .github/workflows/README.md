# HCU CI for v0.4.0

## Running the tests

Pushes still run the static checks and package smoke test.

- For a mergeable, non-draft PR targeting `v0.4.0`, review the changes and add
  the `run-ci` label. This starts both **PR Test (HCU)** and **Upstream Core
  Tests (HCU)** against the PR merge commit. No file path filter is applied.
- To test a new revision, remove and reapply `run-ci` after reviewing it.
  Opening a PR, pushing commits or marking it ready does not start HCU tests.
  Other labels skip both wheel preparation and the dependent HCU jobs.
- To test the branch itself, select `v0.4.0` in Actions and run either workflow
  manually. This checks out the selected revision without a PR label.

The workflows use `pull_request` with read-only repository permissions and no
persisted checkout credentials. Fork runs may require GitHub Actions approval.
Review workflow changes before approving them. Use isolated runners for PR code.

## Environment and coverage

Both workflows use the isolated `hygon-bw1100-4card` pool and the repository
variables `HCU_BASE_IMAGE` and `CI_MODEL_PATH`. The jobs apply the HCU overrides
to the pinned Slime checkout before starting Ray. The image provides Megatron
and the test datasets.

The smoke test runs one Qwen rollout and training step. The six core scenarios
cover fully asynchronous rollout, disaggregated and colocated PPO, checkpoint
round trips, extended checkpoint and optimizer compatibility, and streaming
partial rollout. Each job uploads its logs separately. Keep credentials and
private data out of the test fixtures and logs.

The hosted dependency job verifies the pinned straw-queue wheels for Python
3.10 and 3.12. Each HCU pod imports the matching wheel from an isolated job
directory before starting Ray. This keeps the image's PyTorch installation
intact and does not require PyPI access from the HCU pool.
