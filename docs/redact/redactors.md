---
title: "Redactors"
tags: ["redact"]
---


Redactors are YAML specifications that define which data to remove when generating a support bundle.

```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: Redactor
metadata:
  name: my-redactor-name
spec:
  redactors:
  - name: replace company name # names are not used internally, but are useful for recordkeeping
    fileSelector:
      file: data/my-company-name # this targets a single file
    removals:
      values:
      - example-company-name # this value is a company name, and should never appear in a support bundle
  - name: all files # as no file is specified, this redactor will run against all files
    removals:
      regex:
      - redactor: (another)(?P<mask>.*)(here) # this will replace anything between the strings `another` and `here` with `***HIDDEN***`
      - selector: 'S3_ENDPOINT' # remove the value in lines following those that contain the string S3_ENDPOINT
        redactor: '("value": ").*(")'
      yamlPath:
      - "abc.xyz.*" # redact all items in the array at key xyz within key abc in yaml documents
```


Each redactor consists of a set of files which it can apply to, a set of string literals to replace, a set of regex replacements to be run, and a list of yaml paths to redact.
Any of the four can be omitted.

This is divided into two sub-objects - `fileSelector` (containing `file` or `files`) and `removals` (containing `values`, `regex` and/or `yamlPath`).
`fileSelector` determines what files the redactor applies to, and `removals` determines what it removes.

**Important:** Do not include sensitive data in redactor specifications. Redactor specs are passed to Troubleshoot in plain text and may be stored in plain text locations such as ConfigMaps. Instead, use patterns such as `regex` or `yamlPath` to redact values without embedding the values themselves.

## Skip built-in redactors for reviewed files

In `support-bundle` v0.135.0 and later, use `spec.builtinRedactors.excludeFiles` to skip built-in redactors for selected paths. The files remain in the bundle, and matching custom rules still run. Earlier versions ignore `excludeFiles` and continue to apply built-in rules.

:::caution
Only exclude files you have reviewed for sensitive data. If no custom rule matches an excluded file, its contents remain unchanged in the bundle. Inspect the generated bundle before sharing it.
:::

Save the following example as `redactor.yaml`. It skips built-in rules for `.log` files directly under `myapp/loki-export/` and still masks customer IDs in those files.

```yaml
apiVersion: troubleshoot.sh/v1beta2
kind: Redactor
metadata:
  name: reviewed-exports
spec:
  builtinRedactors:
    excludeFiles:
      - myapp/loki-export/*.log
  redactors:
    - name: customer-id
      fileSelector:
        file: myapp/loki-export/*.log
      removals:
        regex:
          - redactor: '(customer_id=)(?P<mask>[a-zA-Z0-9-]+)'
```

To use the local file, pass it with `--redactors` when you [collect the bundle](/docs/support-bundle/collecting/#apply-custom-redactors-from-files-urls-or-cluster-resources).

```shell
kubectl support-bundle ./support-bundle.yaml --redactors ./redactor.yaml
```

In `myapp/loki-export/app.log`, the custom rule changes `customer_id=abc-123` to `customer_id=***HIDDEN***`. Built-in rules still run on `myapp/loki-export/archive/app.log`.

- Use paths relative to the bundle root, with `/` as the separator. A single `*` matches within one path component. Use `**` to match across directories.
- In v0.135.2 and later, Troubleshoot combines exclusions from explicitly supplied Redactors and [Redactors discovered in the cluster](/docs/support-bundle/discover-cluster-specs/). In v0.135.0 and v0.135.1, only explicitly supplied Redactors can exclude files.
- Redactors loaded through a SupportBundle's `spec.uri` can add custom rules, but Troubleshoot ignores their exclusions.
- If a file has multiple names through symbolic links, every name must match an exclusion. Built-in rules still run on files inside nested archives.
- If you configure `uploadResultsTo.redactUri`, the uploaded report lists the paths that skipped built-in rules under `redactions.skippedBuiltinRedactors`. The report omits this field when no files skipped built-in rules.

## Custom redactor fields

### `file` and `files`

If a `file` or set of `files` are specified, then the redactor will only be applied to files matching those.
Globbing is used to match files.
For instance, `/my/test/glob/*` will match `/my/test/glob/file` but will not match `/my/test/glob/subdir/file`.
If neither `file` or `files` are specified, then the redactor will be applied to all files.

:::note
In Troubleshoot v0.135.0 and later, redaction fails if a bundle contains a symbolic link to a directory and any custom redactor uses `fileSelector.file` or `fileSelector.files`. Remove the directory symlink or use only global redactors by omitting `fileSelector` from each custom redactor.
:::

### `values`

All entries in `values` will be replaced with the string `***HIDDEN***`.

### `regex`

Regex allows applying a regex to lines following a line that matches a filter.
`selector` is used to identify lines, and then `redactor` is run on the next line.
If `selector` is empty, the redactor will run on every line.
This can be useful for removing values from pretty-printed JSON, among other things.
For instance, a `selector` of `S3_ENDPOINT`, when combined with a `redactor` of `("value": ").*(")` and run on the following string removes `this is a secret` while leaving `this is NOT a secret` untouched.

```json
{
  "name": "S3_ENDPOINT",
  "value": "this is a secret"
},
{
  "name": "ANOTHER_ENDPOINT",
  "value": "this is NOT a secret"
},
```

Matches to entries in `regex` will be removed or redacted depending on how the regex is constructed.
Any portion of a match not contained within a capturing group will be removed entirely.
For instance, the regex `abc(123)`, when applied to the string `test abc123`, will be redacted to `test 123`, because `abc` was matched but not included within a capturing group.
The contents of capturing groups tagged `mask` will be masked with `***HIDDEN***`.
Thus `(?P<mask>abc)(123)` applied to `test abc123` will become `test ***HIDDEN***123`.
Capturing groups tagged `drop` will be dropped, just as if they were not within a capturing group.

### `yamlPath`

The yamlPath redactor redacts items within yaml documents.
Input is a `.`-delimited path to the items to be redacted.
If an item in the path is the literal string `*`, the redactor will apply to all options at that level.
For instance, with the following yaml doc:

```yaml
abc:
  a:
    alpha: bravo
    charlie: delta
  c:
    charlie: delta
    echo: foxtrot
xyz:
- xray: yankee
  zulu: alpha
- zulu: alpha
  bravo: charlie
```

A redactor of `abc.*.charlie` would remove the values for `abc.a.charlie` and `abc.c.charlie`, yielding:

```yaml
abc:
  a:
    alpha: bravo
    charlie: '***HIDDEN***'
  c:
    charlie: '***HIDDEN***'
    echo: foxtrot
xyz:
- xray: yankee
  zulu: alpha
- zulu: alpha
  bravo: charlie
```

Items within an array can be addressed either with an integer position or the wildcard `*`.
`xyz.0.zulu` would only remove one item from the original document - yielding this:

```yaml
abc:
  a:
    alpha: bravo
    charlie: delta
  c:
    charlie: delta
    echo: foxtrot
xyz:
- xray: yankee
  zulu: '***HIDDEN***'
- zulu: alpha
  bravo: charlie
```

Files that fail to parse as yaml, or that do not contain any matches, will not be modified by this redactor.
Files that _do_ contain matches will be re-rendered, which will strip comments and custom formatting.

Multi-doc yaml is not yet fully supported.
Only the first document is checked for matches, and if a match is found, later documents are discarded entirely.
