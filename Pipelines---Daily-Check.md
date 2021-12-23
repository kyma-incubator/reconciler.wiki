# Reconciler

## E2E

- [nightly-main-reconciler](https://status.build.kyma-project.io/?job=nightly-main-reconciler):
    - Creates and installs reconciler from main every night.
- [nightly-main-reconciler-e2e](https://status.build.kyma-project.io/?job=nightly-main-reconciler-e2e)
    - Executes e2e test periodically on nightly cluster for reconciler. Need to be run after `nightly-main-reconciler`.

## Upgrade

- [periodic-main-kyma-incubator-reconciler-kyma1-kyma2-upgrade](https://status.build.kyma-project.io/?job=periodic-main-kyma-incubator-reconciler-kyma1-kyma2-upgrade)
    - Every 2 hours, between 01:00 AM and 10:59 PM, Monday through Friday.
    - Reconciler e2e upgrade test job from kyma1 to kyma2.

## Upgrade Images

- [reconciler-control-plane-image-bump](https://status.build.kyma-project.io/?job=reconciler-control-plane-image-bump)

# CLI

## Publish

- [CLI Publish unstable](https://status.build.kyma-project.io/?job=nightly-main-reconciler-publish-unstable-cli)
- [stable-kyma-cli](https://status.build.kyma-project.io/?job=stable-kyma-cli)

## Upgrade

### Gardener

- [kyma-upgrade-gardener-kyma-to-kyma2](https://status.build.kyma-project.io/?job=kyma-upgrade-gardener-kyma-to-kyma2)
- [kyma-upgrade-gardener-kyma2-to-main](https://status.build.kyma-project.io/?job=kyma-upgrade-gardener-kyma2-to-main)

### k3d

- [kyma-upgrade-k3d-kyma-to-kyma2](https://status.build.kyma-project.io/?job=kyma-upgrade-k3d-kyma-to-kyma2)
- [kyma-upgrade-k3d-kyma2-to-main](https://status.build.kyma-project.io/?job=kyma-upgrade-k3d-kyma2-to-main)