---
title: "PostgreSQL"
description: "Include connection details from a PostgreSQL server"
tags: ["collect"]
---


The `postgres` collector checks connectivity to a PostgreSQL server and reports its version. It connects from the process running the preflight check or collecting the support bundle.

- **Inside a pod:** requests use cluster networking, and in-cluster DNS (e.g. `*.svc.cluster.local`) resolves.
- **Outside the cluster (CI runners, local machines):** requests use the host network, and in-cluster DNS names will not resolve.

To check connectivity to an in-cluster service, run the check from inside the cluster. See [Run this check inside the cluster](#run-this-check-inside-the-cluster) below.

## Parameters

The data collector has the following parameters:

#### `collectorName` (Recommended)
The name of the collector.
This is recommended to set to a string identifying the PostgreSQL instance, and can be used to refer to this collector in analyzers and preflight checks.
If unset, this will be set to the string "postgres".

#### `uri` (Required)
The connection URI to use when connecting to the PostgreSQL server.  The PostgreSQL collector uses Golang's [`pgx.ParseConfig()`](https://pkg.go.dev/github.com/jackc/pgx/v4#ParseConfig) which expects URL-encoded connection strings.
If your password contains special characters, like `@`, `#`, `&`, etc., you may need to URL-encode the password.  See the [URL encoding](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING) documentation for more details.

#### `tls` (Optional)
TLS parameters are required whenever connections to the target postgres server are encrypted using TLS. The server can be configured to authenticate clients (`mTLS`) or to secure the connection (`TLS`). In `mTLS` mode, the required parameters are `client certificate`, `private key` and a `CA certificate`. If the server is configured to encrypt only the connection, then only the `CA certificate` is required. When the `skipVerify` option is set to `true`, then verifying the server certificate can be skipped. The `skipVerify` option is available only in `TLS` mode.

**Note:** Parameters to pass in Certificate Revocation Lists (CRL) and Online Certificate Status Protocol (OSCP) links are not supported.

## Read the connection URI from a Secret

Starting in Troubleshoot v0.135.0, a v1beta3 application preflight can read the PostgreSQL connection URI from a Kubernetes Secret at runtime. This lets you use the same check for a bundled database and an external database if both store the URI under the same Secret name and key.

The Secret must exist before the check runs. Store the **complete connection URI**, including any credentials, in the referenced key. The collector uses the value as the entire `uri` field. It cannot substitute a password into a URI.

The following preflight reads the `uri` key from the `postgres-credentials` Secret in the `databases` namespace. Grant the identity running the preflight permission to `get` that Secret. Run the check from a location that can reach the database.

```yaml
apiVersion: troubleshoot.sh/v1beta3
kind: Preflight
metadata:
  name: check-postgres
spec:
  collectors:
    - postgres:
        collectorName: app-db
        uri:
          valueFrom:
            secretKeyRef:
              namespace: databases
              name: postgres-credentials
              key: uri
  analyzers:
    - postgres:
        collectorName: app-db
        checkName: PostgreSQL connection
        outcomes:
          - fail:
              when: "connected == false"
              message: Could not connect to PostgreSQL
          - pass:
              message: Connected to PostgreSQL
```

If you omit `secretKeyRef.namespace`, the collector uses the preflight's `metadata.namespace` or, if unset, the namespace from the Kubernetes client configuration.

A dry run preserves the reference. If the Secret or key is missing or access is denied at runtime, the PostgreSQL check fails and unrelated checks still run.

## Example Collector Definitions

Plain text connection to a server:
```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: SupportBundle
metadata:
  name: sample
spec:
  collectors:
    - postgres:
        collectorName: pg
        uri: postgresql://user:password@hostname:5432/defaultdb?sslmode=require
```

URL-encoded password with special characters, using [Helm's `urlquery` function](https://helm.sh/docs/chart_template_guide/function_list/#urlquery):
```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: SupportBundle
metadata:
  name: sample
spec:
  collectors:
    - postgres:
        collectorName: pg
        uri: 'postgresql://{{ $db_user | urlquery }}:{{ $db_pass | urlquery }}@{{ $db_host }}:{{ $db_port }}/{{ $db_name }}'
```

Secured (`mTLS`) connection to a server with inline TLS parameter configurations. The parameters must be in `PEM` format:
```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: SupportBundle
metadata:
  name: sample
spec:
  collectors:
    - postgres:
        collectorName: pg
        uri: postgresql://user:password@hostname:5432/defaultdb?sslmode=require
        tls:
          cacert: |
            -----BEGIN CERTIFICATE-----
            ...
            <truncated>
            ...
            -----END CERTIFICATE-----
          clientCert: |
            -----BEGIN CERTIFICATE-----
            ...
            <truncated>
            ...
            -----END CERTIFICATE-----
          clientKey: |
            -----BEGIN RSA PRIVATE KEY-----
            ...
            <truncated>
            ...
            -----END RSA PRIVATE KEY-----
```

Secured (`mTLS`) connection to a server with TLS parameters stored in a Kubernetes secret as `stringData`. The parameters must be in `PEM` format:
```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: Preflight
metadata:
  name: sample
spec:
  collectors:
    - postgres:
        collectorName: my-db
        uri: postgresql://user:password@hostname:5432/defaultdb?sslmode=require
        tls:
          secret:
            # This secret must contain the following keys:
            # cacert: <CA PEM cert>
            # clientCert: <Client PEM cert> if mTLS
            # clientKey: <Client PEM key> if mTLS
            name: pg-tls-secret
            namespace: default
```

Encrypted (`TLS`) connection to a server with TLS parameters inline. The parameters must be in `PEM` format. In this case, the server is configured not to authenticate clients:
```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: Preflight
metadata:
  name: dbs-collector
spec:
  collectors:
    - postgres:
        collectorName: my-db
        uri: postgresql://user:password@hostname:5432/defaultdb?sslmode=require
        tls:
          cacert: |
            -----BEGIN CERTIFICATE-----
            ...
            <truncated>
            ...
            -----END CERTIFICATE-----
```

Skip verification of the server certificate when creating an encrypted connection. This works only if the postgres server is configured not to authenticate clients. The connection remains encrypted:
```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: Preflight
metadata:
  name: dbs-collector
spec:
  collectors:
    - postgres:
        collectorName: my-db
        uri: postgresql://user:password@hostname:5432/defaultdb?sslmode=require
        tls:
          skipVerify: true
```

## Run this check inside the cluster

By default the `postgres` collector uses the network of the process running the CLI (see above). To run the connection check from _inside_ the cluster, run it as a Pod using the [`runPod`](/docs/collect/run-pod) collector with the Troubleshoot image (`proxy.replicated.com/library/troubleshoot`, v0.131.0 or later) and the `collect postgres` subcommand. The Pod runs the collector from within the cluster and prints the same result JSON to its logs, which you evaluate with [`textAnalyze`](/docs/analyze/regex):

```yaml
collectors:
  - runPod:
      name: postgres-check
      namespace: default
      podSpec:
        restartPolicy: Never
        containers:
          - name: check
            image: proxy.replicated.com/library/troubleshoot:v0.131.0
            command: ["collect", "postgres", "--uri", "postgres://user:pass@my-db.default.svc.cluster.local:5432/app?sslmode=disable"]
analyzers:
  - textAnalyze:
      checkName: PostgreSQL reachable
      collectorName: postgres-check
      fileName: "*.log"
      regex: '"isConnected": *true'
      outcomes:
        - pass:
            when: "true"
            message: "Connected to PostgreSQL from inside the cluster."
        - fail:
            when: "false"
            message: "Could not connect to PostgreSQL from inside the cluster."
```

The `collect postgres` subcommand accepts `--uri` (required) plus the TLS flags `--tls-cacert`, `--tls-client-cert`, `--tls-client-key`, `--tls-skip-verify`, `--tls-secret-name`, and `--tls-secret-namespace`, which map to the `uri` and `tls` parameters above. `--tls-secret-name` reads a Secret and requires cluster access.

## Included resources

A single JSON file will be added to the support bundle, in the path `/postgres/[collector-name].json`:

```json
{
    "isConnected": false,
    "error": "invalid password",
    "version": "10.12",
}
```

### Fields

#### `isConnected`
a boolean indicating if the collector was able to connect and authenticate using the connection string provided.

#### `error`
a string that indicates the connection error, if there was one

#### `version`
when connected, a string indicating the version of PostgreSQL that's running
