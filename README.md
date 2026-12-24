# AutoCoder

(Hier deine 150-Wörter-Beschreibung)

## Usage

Create a workflow file `.github/workflows/main.yml` in your repository:

```yaml
name: AutoCoder

on:
  issues:
    types: [opened, reopened, labeled]

permissions:
  contents: write
  pull-requests: write
  issues: read

jobs:
  generate_code:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'autocoder-bot')
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run AutoCoder
        uses: 1Rinkana/REPONAME@v1.0.0
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          REPOSITORY: ${{ github.repository }}
          ISSUE_NUMBER: ${{ github.event.issue.number }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| GITHUB_TOKEN | yes | | Token for the GitHub API and for creating pull requests |
| REPOSITORY | yes | | Repository in the format owner/repo |
| ISSUE_NUMBER | yes | | Number of the issue that triggered the action |
| OPENAI_API_KEY | yes | | API key for the language model |
| SCRIPT_PATH | no | scripts/script.sh | Path to the script that generates the code |
| LABEL | no | autocoder-bot | Label that triggers the action |

## Requirements

- Add your API key as the repository secret `OPENAI_API_KEY`.
- Enable "Allow GitHub Actions to create and approve pull requests" under Settings → Actions → General.
