---
title: "Cluster Resource"
description: "Analyze any attribute collected by the `ClusterResources` Collector"
tags: ["analyze"]
---


The `clusterResource` analyzer can be used to check any attribute of any known resources in the cluster in a generic manner.

The `clusterResource` analyzer uses data from the [clusterResources collector](/docs/collect/cluster-resources/).
The `clusterResources` collector is automatically added and is always present.

You must specify the `kind` and `name` attributes. For namespaced resources, use `namespace` to target the Kubernetes resource. For cluster-scoped resources, set `clusterScoped: true`.

Starting in Troubleshoot v0.135.0, you can omit `clusterScoped`. The analyzer infers the scope from `kind`. For example, it looks up a `node` across the cluster and a `cronjob` in the specified namespace or `default`.

The `yamlPath` attribute is used to specify a dot-delimited YAML path of a property on the Kubernetes resource referenced in `name`.
The `when` attribute supports standard arithmetic comparison operators.

The outcomes on this analyzer are processed in order, and execution stops after the first outcome that is truthy.

If the resource doesn't exist, the analyzer fails with a built-in message, such as `namespace my-app does not exist`, and your outcomes are not evaluated. A custom message or a `warn` outcome is not shown for a missing resource. This message requires Troubleshoot v0.119.0 or later. In earlier versions, a missing resource fails with `YAML path provided is invalid`.

The same message appears when the analyzer can't look up the resource for other reasons, even if the resource exists. For example, if `kind` is misspelled or not supported, if the `clusterResources` collector didn't collect the resource's namespace because of RBAC or a `namespaces` filter, or if the collected file can't be parsed. Before assuming the resource is missing, check `kind` and the collector's scope.

## Parameters

**checkName**: (Optional) Analyzer name.
Used for uniqueness if multiple analyzers are defined with similar parameters.

**kind**: (Required) The type of Kubernetes resource being targeted by `name`. Values are case-insensitive.

The following lists show the kinds supported in v0.135.0.

Supported namespaced values:
- `configmap`
- `cronjob`
- `daemonset`
- `deployment`
- `endpoints`
- `endpointslice`
- `event`
- `ingress`
- `job`
- `lease`
- `limitrange`
- `networkpolicy`
- `persistentvolumeclaim` or `pvc`
- `pod`
- `poddisruptionbudget`
- `replicaset`
- `resourcequota`
- `role`
- `rolebinding`
- `service`
- `serviceaccount`
- `statefulset`

Supported cluster-scoped values (require `clusterScoped: true` before v0.135.0):
- `certificatesigningrequest`
- `clusterrole`
- `clusterrolebinding`
- `customresourcedefinition`
- `ingressclass`
- `mutatingwebhookconfiguration`
- `namespace`
- `node`
- `persistentvolume` or `pv`
- `priorityclass`
- `storageclass`
- `validatingwebhookconfiguration`
- `volumeattachment`

Use `customresourcedefinition` to check the definition itself. The analyzer does not support individual instances of a custom resource.

**name**: (Required) The name of the resource to check.

**namespace**: (Optional) The namespace to look in for a namespaced resource.
Defaults to `default`. Ignored when `clusterScoped` is `true`.

**clusterScoped**: (Optional) In v0.135.0 and later, set this field to override the inferred scope. Use `true` for a cluster-wide lookup or `false` for a namespaced lookup. If you omit this field, a check that previously reported a missing cluster-scoped resource can now pass, warn, or fail based on your outcomes.

:::note[Before v0.135.0]
**clusterScoped**: (Optional) Set to `true` when `kind` is a cluster-scoped resource. Defaults to `false`.
If a cluster-scoped `kind` is used without `clusterScoped: true`, the analyzer looks for the resource in a namespace, does not find it, and reports that the resource does not exist.
:::

**yamlPath**: (Required) The dot-delimited YAML path of a property on the Kubernetes resource.

**regex**: (Optional) See [Regular Expression](/docs/analyze/regex/) documentation.
**Note:** This is not supported when using arithmetic comparison in `when`.

**regexGroups**: (Optional) See [Regular Expression](/docs/analyze/regex/) documentation.
**Note:** This is not supported when using arithmetic comparison in `when`.

## Outcomes

The `when` value in an outcome of this analyzer can accept a few variations.

If the `yamlPath` points to a quantity-based value (such as the size or quota), standard arithmetic comparison operators can be used: `<`, `<=`, `>`, `>=`, `==`, `!=`. 

Alternatively, if `regex` specifies an expected value, using a boolean `"true"` or `"false"` in the `when` clause is acceptable. The boolean value must be written as a string in double quotes.

## Example Analyzer Definition

The following example shows how to analyze a specific `PersistentVolumeClaim` size plus access mode with custom outcomes, and ensure that it is bound (attached):

```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: Preflight
metadata:
  name: preflight-sample-pvc
spec:
  collectors:
    - clusterResources: {}
  analyzers:
    - clusterResource:
        checkName: wordpress pvc size
        kind: pvc
        namespace: wordpress
        name: data-wordpress-mariadb-0
        yamlPath: "spec.resources.requests.storage"
        outcomes:
          - pass:
              when: ">= 5Gi"
              message: you have enough storage
          - fail:
              message: there is not enough storage
    - clusterResource:
        checkName: check-access-mode
        kind: pvc
        namespace: wordpress
        name: data-wordpress-mariadb-0
        yamlPath: "spec.accessModes"
        regex: ReadWriteOnce
        outcomes:
          - fail:
              when: "false"
              message: is not ReadWriteOnce
          - pass:
              when: "true"
              message: is ReadWriteOnce
    - clusterResource:
        checkName: check-pvc-is-bound
        kind: pvc
        namespace: wordpress
        name: data-wordpress-mariadb-0
        yamlPath: "status.phase"
        regex: Bound
        outcomes:
          - fail:
              when: "false"
              message: is not bound
          - pass:
              when: "true"
              message: is bound
    - clusterResource:
        checkName: check-replicas-number
        kind: deployment
        namespace: default
        name: strapi-db
        yamlPath: "spec.replicas"
        regex: "1"
        outcomes:
          - fail:
              when: "false"
              message: replicas are not matching
          - pass:
              when: "true"
              message: replicas are matching
    - clusterResource:
        checkName: check-replicas-number-case-insensitive
        kind: Deployment
        namespace: default
        name: strapi-db
        yamlPath: "spec.replicas"
        regex: "1"
        outcomes:
          - fail:
              when: "false"
              message: replicas are not matching
          - pass:
              when: "true"
              message: replicas are matching
    - clusterResource:
        checkName: check-cm-confg
        kind: configmap
        namespace: default
        name: strapi-db-config
        yamlPath: "data.MYSQL_DATABASE"
        regex: "strapi-k8s"
        outcomes:
          - fail:
              when: "false"
              message: is not strapi-k8s
          - pass:
              when: "true"
              message: is strapi-k8s
    - clusterResource:
        checkName: check-storageclass-in-cluster-scope
        kind: storageclass
        name: standard
        yamlPath: "volumeBindingMode"
        regex: Immediate
        outcomes:
          - fail:
              when: "false"
              message: is not Immediate
          - pass:
              when: "true"
              message: is Immediate
```
