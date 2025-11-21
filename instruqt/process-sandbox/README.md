# Process Instruqt Sandboxes Action

This GitHub composite action discovers Instruqt sandboxes locally, copies them, and substitutes variables within their `config.yml` files to prepare them for publishing.

## 🚀 Quick Start

This example processes sandboxes from the `managed` group. A group is a collection of sandbox preset names.

```yaml
- name: Process Sandboxes
  id: process-sandboxes
  uses: ./.github/actions/process-sandboxes
  with:
    elastic-image-location: 'gcr.io/elastic-security-education/elastic-8-18-0'
    verbose: true
  env:
    SANDBOX_GROUP: 'managed'
```

## 🎯 Purpose

This action automates the preparation of Instruqt sandboxes before they are pushed, making sure they have been provided a valid GCP image.

- ✅ Discovers all source sandboxes within a specified group directory.
- ✅ Copies source sandboxes to a configurable output directory.
- ✅ Performs variable substitution in `config.yml` for GCP image locations.
- ✅ Allows exclusion of specific sandboxes using patterns. (Optional)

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

## 📊 Outputs

| Output | Description |
|---|---|
| `sandboxes-found` | A JSON array of the names of all source sandboxes found. |
| `sandbox-count` | The total number of source sandboxes found. |
| `sandboxes-created` | A JSON array of the names of sandboxes that were successfully configured. |
| `sandboxes-created-count` | The number of sandboxes that were successfully configured. |
| `sandboxes-json-file` | The path to the JSON file containing the list of created sandboxes. |

## 🔧 How It Works

1.  **Validate Inputs**: The action checks if the source directory exists based on the `sandbox_group`.
2.  **Find Sandboxes**: It searches the source directory for all sandbox subdirectories, applying any `exclude-patterns`.
3.  **Copy and Configure**: For each found sandbox, it performs the following:
    a.  Copies the entire sandbox directory to the `output-path`.
    b.  If a `config.yml` exists in the copied directory, it uses `sed` to replace placeholders like `{{ ELASTIC_SANDBOX_LOCATION }}` with the values provided in the inputs.
4.  **Generate Output**: After processing all sandboxes, it creates a JSON file (`sandboxes-list.json`) containing the names of the successfully configured sandboxes.
5.  **Set Outputs**: It sets the action's outputs, including the path to the JSON file, counts, and JSON arrays.

## 🔗 Integration with `push-sandboxes`

This action is designed to be the first step in a two-part process, followed by the `push-sandboxes` action.

```yaml
jobs:
  process-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Process Sandboxes
        id: process
        uses: ./.github/actions/process-sandboxes
        with:
          elastic-image-location: 'gcr.io/my-project/elastic-image:latest'
        env:
          SANDBOX_GROUP: 'managed'

      - name: Push Sandboxes
        if: steps.process.outputs.sandboxes-created-count > 0
        uses: ./.github/actions/push-sandboxes
        with:
          sandboxes-list-file: ${{ steps.process.outputs.sandboxes-json-file }}
          instruqt-token: ${{ secrets.INSTRUQT_TOKEN }}
        env:
          INSTRUQT_WORKPLACE: ${{ vars.INSTRUQT_WORKPLACE }}
```

## 🐛 Troubleshooting

-   **"Source directory not found"**: Verify that the `SANDBOX_GROUP` environment variable is correct and that the corresponding directory exists at `sandboxes/generated/<SANDBOX_GROUP>`.
-   **No Sandboxes Found**: Check for typos in `exclude-patterns`. Enable `verbose: true` to see which sandboxes are being discovered and which are being excluded.
-   **Variables Not Substituted**: Ensure that the placeholders in your `config.yml` files (e.g., `{{ ELASTIC_SANDBOX_LOCATION }}`) exactly match the expected format.
-   **Permissions Issues**: Ensure the workflow has the necessary permissions to create directories and write files in the workspace.