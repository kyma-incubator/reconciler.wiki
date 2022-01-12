# Reconciler

## E2E

- [nightly-main-reconciler](https://status.build.kyma-project.io/?job=nightly-main-reconciler):
    - Creates and installs reconciler from main every night.
    - At 12:00 AM, Monday through Friday.
- [nightly-main-reconciler-e2e](https://status.build.kyma-project.io/?job=nightly-main-reconciler-e2e)
    - Executes e2e test periodically on nightly cluster for reconciler. Need to be run after `nightly-main-reconciler`.
    - Every 2 hours, between 02:00 AM and 10:59 PM, Monday through Friday

## Upgrade

- [periodic-main-kyma-incubator-reconciler-kyma1-kyma2-upgrade](https://status.build.kyma-project.io/?job=periodic-main-kyma-incubator-reconciler-kyma1-kyma2-upgrade)
    - Every 2 hours, between 01:00 AM and 10:59 PM, Monday through Friday.
    - Reconciler e2e upgrade test job from kyma1 to kyma2.

## Upgrade Images

- [reconciler-control-plane-image-bump](https://status.build.kyma-project.io/?job=reconciler-control-plane-image-bump)
    - Reconciler image bump in control-plane.
    - Every 4 hours, between 01:00 AM and 10:59 PM, Monday through Friday.

# CLI

## Publish

- [nightly-main-reconciler-publish-unstable-cli](https://status.build.kyma-project.io/?job=nightly-main-reconciler-publish-unstable-cli)
    - Bump reconciler version used by CLI and publish the unstable CLI binaries.
    - At 12:00 AM, Monday through Friday.
    - TODO: Add where the binaries are pushed
    - [History logs](https://status.build.kyma-project.io/job-history/gs/kyma-prow-logs/logs/nightly-main-reconciler-publish-unstable-cli)
- [stable-kyma-cli](https://status.build.kyma-project.io/?job=stable-kyma-cli)
    - Publish stable CLI binaries.
    - After stable tag is updated.
    - [History logs](https://status.build.kyma-project.io/job-history/gs/kyma-prow-logs/logs/stable-kyma-cli)

## Upgrade

### CLI
- [skr-kyma-to-kyma2-upgrade-aws-dev](https://status.build.kyma-project.io/?job=skr-kyma-to-kyma2-upgrade-aws-dev)
    - Upgrade kyma 1.x to Kyma 2.0 through kyma CLI
    - [History logs](https://status.build.kyma-project.io/job-history/gs/kyma-prow-logs/logs/skr-kyma-to-kyma2-upgrade-aws-dev)

### Gardener

- [kyma-upgrade-gardener-kyma-to-kyma2](https://status.build.kyma-project.io/?job=kyma-upgrade-gardener-kyma-to-kyma2)
    - Azure Kyma 1.x to Kyma 2.0 upgrade.
    - Every 2 hours, between 06:00 AM and 06:59 PM, Monday through Friday.
- [kyma-upgrade-gardener-kyma2-to-main](https://status.build.kyma-project.io/?job=kyma-upgrade-gardener-kyma2-to-main)
    - Azure Kyma 2.0 to main branch.
    - Every 2 hours, between 06:00 AM and 06:59 PM, Monday through Friday.

### k3d

- [kyma-upgrade-k3d-kyma2-to-main](https://status.build.kyma-project.io/?job=kyma-upgrade-k3d-kyma2-to-main)
    - K3d Kyma 2.0 to main branch.
    - Every 2 hours, between 06:00 AM and 06:59 PM, Monday through Friday.