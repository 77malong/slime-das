# HCU CI for v0.4.0

## Running the tests

Pushes still run the static checks and package smoke test.

For pull requests, the default branch owns the `run-ci` label handler. Once
the router is installed there, a maintainer can review a mergeable, non-draft
PR and add `run-ci` to test that exact merge commit. Review new commits before
removing and reapplying the label. Follow **HCU / run-ci** on the PR head.
The release workflows have no label trigger, so they cannot start a second
run with missing fork variables.

To test this branch manually, select `v0.4.0` in **PR Test (HCU)** or
**Upstream Core Tests (HCU)** and use **Run workflow**. The hosted job checks
the image and model settings before allocating an HCU runner. Checkouts use
read-only permissions and discard credentials. Keep all PR runners isolated.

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
