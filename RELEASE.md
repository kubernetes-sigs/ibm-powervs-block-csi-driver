# IBM PowerVS Block CSI Driver Release Process

## Choose the release version and release branch

1. Find the [latest release](https://github.com/kubernetes-sigs/ibm-powervs-block-csi-driver/releases/latest). For example, `v3.5.0`.
1. Increment the version according to semantic versioning https://semver.org/. For example, `v3.5.1` for bug fixes or updated images, `v3.6.0` for minor changes, `v4.0.0` for major changes.
1. Find or create the corresponding release branch that corresponds to a minor version. For example, for `v3.5.1`, the release branch would be `release-3.5` and it would already exist. For `v3.6.0`, it would be `release-3.6` and the branch needs to be created. If you do not have permission to create the branch, ask the [OWNERS](OWNERS).

## Create the release commit

Checkout the release branch you chose above, for example, `git checkout release-3.5`.

### Update README.md

1. Search for any references to the previous version on the README and update them if necessary.
2. Update the [CSI Specification Compatibility Matrix](README.md#csi-specification-compatibility-matrix) section with the new version.

### Update Kustomization Manifests

1. Edit the driver version in [`deploy/kubernetes/overlays/stable/kustomization.yaml`](deploy/kubernetes/overlays/stable/kustomization.yaml) with the release version. Remove the image digest, if present, because the release image has not been published yet.
2. Update any sidecar container versions and image digests in [`deploy/kubernetes/components/sidecars/kustomization.yaml`](deploy/kubernetes/components/sidecars/kustomization.yaml) if required.

### Send a release PR to the release branch

At this point, you should have all the changes required for the release commit. Verify the changes via git diff and send a new [PR](https://github.com/kubernetes-sigs/ibm-powervs-block-csi-driver/pulls) with the commit against the release branch.


## Tag the release

Once the PR is merged, tag the release commit with the release tag. You can do this locally to push the tag or use GitHub to create the release tag. You'll need push privileges for this step.

## Promote the new image on registry.k8s.io

1. Once you create a release, the new image will appear at the [Google Artifact Registry](https://console.cloud.google.com/artifacts/docker/k8s-staging-cloud-provider-ibm/us/gcr.io/ibm-powervs-block-csi-driver). You can monitor the [post-submit job](https://prow.k8s.io/?repo=kubernetes-sigs%2Fibm-powervs-block-csi-driver&type=postsubmit) triggered by the new tag.
2. Click on the release image and capture the `Digest` from the overview tab. For example, `sha256:e9a1de089253f137c19d7414ac17c99ff7cc508473a8f12e0910c580dcc70a57`. You can also get it with the `gcrane` CLI. For example, `gcrane digest gcr.io/k8s-staging-cloud-provider-ibm/ibm-powervs-block-csi-driver:<tag>`.
3. Create a PR to add the new release version with the above image digest to the [registry.k8s.io/images/k8s-staging-cloud-provider-ibm/images.yaml](https://github.com/kubernetes/k8s.io/blob/main/registry.k8s.io/images/k8s-staging-cloud-provider-ibm/images.yaml) file.
4. Once the PR is merged, verify that the new image is listed at the [registry.k8s.io Container Registry](https://explore.ggcr.dev/?repo=registry.k8s.io%2Fcloud-provider-ibm%2Fibm-powervs-block-csi-driver).


## Create the post-release commit

Checkout the main branch `git checkout main`.

### Update README.md

Update the [CSI Specification Compatibility Matrix](README.md#csi-specification-compatibility-matrix) section with the new version.

### Update Kustomization Manifests

1. Edit the driver version and image digest in [`deploy/kubernetes/overlays/stable/kustomization.yaml`](deploy/kubernetes/overlays/stable/kustomization.yaml) with the new release version and SHA-256 digest.
2. Update any sidecar container versions and image digests in [`deploy/kubernetes/components/sidecars/kustomization.yaml`](deploy/kubernetes/components/sidecars/kustomization.yaml) if required.

### Send a post-release PR to the main branch

Create a new [PR](https://github.com/kubernetes-sigs/ibm-powervs-block-csi-driver/pulls) with the commit against the main branch.

Note: The README and kustomize deployment files must not be updated to refer to the new image until the image has been verified and is available. It is necessary to make these changes in a post-release PR rather than the original release PR.
