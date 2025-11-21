# Quick Reference: Process Instruqt Sandboxes Action

This document provides a quick copy-paste reference for the `process-sandboxes` action. For detailed documentation, see [README.md](./README.md).

## Minimal Usage

This example processes sandboxes from the `managed` group with minimal configuration.

```yaml
- name: Process Sandboxes
  id: process
  uses: ./.github/actions/process-sandboxes
  env:
    SANDBOX_GROUP: 'managed'
```

## Full-Featured Usage

This example uses more inputs to provide image locations and exclude certain sandboxes.

```yaml
- name: Process Sandboxes
  id: process
  uses: ./.github/actions/process-sandboxes
  with:
    elastic-image-location: 'gcr.io/elastic-security-education/elastic-8-18-0'
    worker-image-location: 'gcr.io/elastic-security-education/worker-2025-04-30'
    exclude-patterns: 'template,archive'
    verbose: true
  env:
    SANDBOX_GROUP: 'managed'
```

## 📖 Inputs

| Input | Description |
|---|---|
| `elastic-image-location` | The location for the Elastic GCP image name. | 
| `worker-image-location` | The location for the Worker GCP image image. |
| `windows-image-location` | The location for the Windows GCP image name. |
| `caldera-image-location` | The location for the Caldera sandbox image. | 
| `output-path` | Path where configured sandboxes will be created, relative to the workspace. Usually `sandboxes` |
| `workspace-path` | Path to the workspace root. | 
| `exclude-patterns` | Comma-separated list of patterns to exclude from discovery. Sandboxes with names containing these patterns will be skipped. |
| `verbose` | Enable verbose output for debugging. |

## Outputs

| Output | Description |
|---|---|
| `sandboxes-found` | A JSON array of the names of all source sandboxes found. |
| `sandbox-count` | The total number of source sandboxes found. |
| `sandboxes-created` | A JSON array of the names of successfully configured sandboxes. |
| `sandboxes-created-count` | The number of successfully configured sandboxes. |
| `sandboxes-json-file` | The path to the JSON file containing the list of created sandboxes. |
