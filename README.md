# push-rpms-to-pulp

Lightweight Konflux tenant release pipeline that publishes built RPMs to a
Pulp YUM repository. Runs entirely in the tenant namespace — no signing,
advisories, or Enterprise Contract validation.

This is a simpler alternative to the full
[managed push-rpms-to-pulp pipeline](https://github.com/konflux-ci/release-service-catalog/tree/main/pipelines/managed/push-rpms-to-pulp).
When signing is needed, switch to the managed pipeline pattern instead.

## How it works

1. **collect-snapshot-data** — reads the Konflux Snapshot CR and writes the
   snapshot spec to a Trusted Artifact.
2. **push-rpms-to-pulp** (from
   [release-service-catalog](https://github.com/konflux-ci/release-service-catalog))
   — extracts RPMs from OCI images and uploads them to the specified Pulp
   domain. Idempotent (checks SHA256 before uploading).

## Required pipeline params

| Parameter | Description |
|---|---|
| `snapshot` | Auto-populated by the Release Service |
| `ociStorage` | OCI repo for Trusted Artifact storage |
| `pulpDomain` | Pulp domain to publish RPMs to |
| `pulpSecretName` | Name of the Secret containing Pulp `cli.toml` credentials |

## Usage

Reference this pipeline in a ReleasePlan:

```yaml
apiVersion: appstudio.redhat.com/v1alpha1
kind: ReleasePlan
metadata:
  labels:
    release.appstudio.openshift.io/auto-release: "true"
    release.appstudio.openshift.io/standing-attribution: "true"
  name: my-rpm-release
  namespace: my-tenant
spec:
  application: my-app
  tenantPipeline:
    pipelineRef:
      resolver: git
      params:
        - name: url
          value: https://github.com/jlebon/push-rpms-to-pulp.git
        - name: revision
          value: main
        - name: pathInRepo
          value: push-rpms-to-pulp.yaml
      useEmptyDir: true
    params:
      - name: ociStorage
        value: quay.io/redhat-user-workloads/my-tenant/release-artifacts
      - name: pulpDomain
        value: my-pulp-domain
      - name: pulpSecretName
        value: my-pulp-credentials
    serviceAccountName: my-release-sa
```
