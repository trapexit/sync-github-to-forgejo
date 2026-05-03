# sync-forgejo-github

Create Forgejo mirror repositories for repositories owned by a GitHub account.

The script reads repositories from GitHub using `GITHUB_TOKEN`, authenticates to Forgejo using `FORGEJO_TOKEN`, detects the authenticated Forgejo user, and creates missing mirror repositories under that user account.

## Requirements

- Python 3.10+
- A GitHub access token with access to the repositories you want to mirror
- A Forgejo access token that can create repositories for your user account

No third-party Python packages are required.

## Configuration

Set these environment variables:

```sh
export GITHUB_TOKEN=ghp_xxx
export FORGEJO_TOKEN=forgejo_xxx
export FORGEJO_URL=https://forgejo.example.com
```

Optional:

```sh
export GITHUB_API_URL=https://api.github.com
```

You can also pass the Forgejo URL as a CLI argument:

```sh
python3 sync_github_to_forgejo.py --forgejo-url https://forgejo.example.com
```

## Usage

Preview what would be created:

```sh
python3 sync_github_to_forgejo.py --dry-run
```

Create mirrors for public and private, non-fork, non-archived repositories:

```sh
python3 sync_github_to_forgejo.py
```

Skip private repositories:

```sh
python3 sync_github_to_forgejo.py --public-only
```

Include forks or archived repositories:

```sh
python3 sync_github_to_forgejo.py --include-forks --include-archived
```

Use a different GitHub API endpoint:

```sh
python3 sync_github_to_forgejo.py --github-api-url https://api.github.com
```

## Behavior

- Mirrors are created under the authenticated Forgejo user account.
- Existing Forgejo repositories with the same name are skipped.
- Private GitHub repositories are included by default. Pass `--public-only` to skip them.
- Forked repositories are skipped unless `--include-forks` is passed.
- Archived repositories are skipped unless `--include-archived` is passed.
- Tokens are used for API requests but are never printed.
- API error messages are redacted if they contain known token values.
- Dry runs report planned mirrors as `planned=N` in the summary.
- The script continues after individual repository failures and exits non-zero if any repository failed.

## Output

The script prints one line per repository action:

```text
Forgejo target user: alice
GitHub repositories found: 12
would create mirror: alice/example -> alice/example
skip alice/old-project: archived
skip alice/existing-project: already exists on Forgejo
Summary: planned=1 skipped=2 failed=0
```

Without `--dry-run`, created repositories are reported as `created=N` in the summary.
