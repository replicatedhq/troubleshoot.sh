---
title: "Image Pull Secrets"
description: "Analyzing the image pull secrets that are available in the cluster"
tags: ["analyze"]
---


The `imagePullSecret` analyzer checks that a secret exists with credentials to pull images from a registry.
It does not verify that the credentials in the secret are valid.

The `imagePullSecret` analyzer uses data from the [clusterResources collector](https://troubleshoot.sh/collect/cluster-resources).
The `clusterResources` collector is automatically added and will always be present.

Starting in Troubleshoot v0.135.0, a single `kubernetes.io/dockerconfigjson` Secret can satisfy checks for multiple registries. For example, if a Secret contains credentials for both `quay.io` and `ghcr.io`, a check for either registry passes. An empty entry such as `"ghcr.io": {}` does not count as credentials.

Earlier collectors recorded only one registry per Secret, so the same check could pass on one run and fail on the next. If a registry is missing from an older bundle, collect a new bundle with v0.135.0 or later.

## Parameters

**registryName**: (Required) The name of the registry to check

Use the exact registry key from the Secret's `auths` object, including any port or path.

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
