---
title: "Image Pull Secrets"
description: "Analyzing the image pull secrets that are available in the cluster"
tags: ["analyze"]
---


The `imagePullSecret` analyzer passes if the [clusterResources collector](/docs/collect/cluster-resources/) finds credentials for the specified registry in any `kubernetes.io/dockerconfigjson` Secret it can read. The analyzer checks for credentials without contacting the registry or pulling an image. Preflight includes this collector by default.

Starting in Troubleshoot v0.135.0, a single Secret can satisfy checks for multiple registries. For example, if a Secret contains credentials for both `quay.io` and `ghcr.io`, a check for either registry passes. An empty entry such as `"ghcr.io": {}` does not count as credentials.

Earlier collectors recorded only one registry per Secret, so the same check could pass on one run and fail on the next. If a registry is missing from an older bundle, collect a new bundle with v0.135.0 or later.

## Parameters

**registryName** (required) must match the registry key in the Secret's `auths` object exactly, including any port or path.

```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: Preflight
metadata:
  name: preflight-sample
spec:
  analyzers:
    - imagePullSecret:
        checkName: Pull from Quay
        registryName: quay.io
        outcomes:
          - fail:
              message: Did not find credentials to pull from Quay
          - pass:
              message: Found credentials to pull from Quay
```
