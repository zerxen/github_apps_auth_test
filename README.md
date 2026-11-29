# GitHub App authentication with Ansible

An educational project showing how to authenticate to GitHub **as a GitHub App**
instead of using a personal access token (PAT). The included Ansible playbook:

1. Authenticates as the App.
2. Clones a repository (like `git clone`).
3. Increments the patch number in a `VERSION` file (`1.2.3` → `1.2.4`).
4. Commits and pushes the change to `main`, again authenticating as the App.

## Why a GitHub App instead of a PAT?

| | Personal access token | GitHub App |
|---|---|---|
| Tied to | A human account | The App itself (acts as `app-name[bot]`) |
| Scope | Often every repo you can access | Only repos where the App is installed |
| Permissions | Broad scopes | Fine-grained (e.g. only *Contents: write*) |
| Lifetime | Long-lived (or never expires) | Tokens expire after 1 hour |
| If the employee leaves | Automation breaks | Unaffected |

## How the authentication works

```mermaid
sequenceDiagram
    participant A as Ansible
    participant G as GitHub API
    A->>A: Sign JWT (App ID + private key, RS256, 10 min max)
    A->>G: GET /repos/{owner}/{repo}/installation  (Bearer JWT)
    G-->>A: installation id
    A->>G: POST /app/installations/{id}/access_tokens  (Bearer JWT)
    G-->>A: installation token (1 hour, scoped to repo)
    A->>G: git clone / git push  (token as HTTP Basic auth)
```

- **Private key** (`.pem`) – secret you download once; proves you are the App.
- **JWT** – short-lived signed document; only proves *"I am App 123456"*. It cannot touch repo content.
- **Installation access token** – what you actually use for `git` and the API. Expires in 1 hour.

## Part 1 – Create the GitHub App

1. Go to **Settings → Developer settings → GitHub Apps → New GitHub App**
   (for an organization: *Org settings → Developer settings → GitHub Apps*).
2. Fill in:
   - **GitHub App name**: any unique name, e.g. `my-ansible-version-bumper`.
   - **Homepage URL**: any URL (e.g. the repo URL).
   - **Webhook**: uncheck **Active** (not needed).
3. Under **Repository permissions** set **Contents → Read and write**. (Metadata: read-only is added automatically.)
4. Under *Where can this GitHub App be installed?* choose **Only on this account**.
5. Click **Create GitHub App**.
6. On the app page, note the **App ID** (a number).
7. Scroll to **Private keys → Generate a private key**. A `.pem` file downloads. Store it
   **outside this repository**, e.g. `~/.secrets/`, and `chmod 600` it.
8. In the left menu choose **Install App** → **Install** on your account → select
   **Only select repositories** → pick the test repository.

### Pushing to `main`

If `main` has branch protection / rulesets, add the App to the **bypass list**
(*Repo → Settings → Rules → Rulesets → Bypass list → add your App*), otherwise
the push is rejected. Alternatively push to a feature branch and open a PR
(`-e repo_branch=my-branch`).

## Part 2 – Prepare the target repository

Create a test repo (that the App is installed on) with a `VERSION` file on `main`:

```
1.0.0
```

## Part 3 – Run the playbook

Requirements on the control node (Linux, macOS, or WSL on Windows): `ansible-core`,
`git` ≥ 2.31, and `openssl`.

```bash
cp vars.example.yml vars.yml     # then edit: app id, key path, repo owner/name
ansible-playbook playbook.yml -e @vars.yml
```

Expected result: a new commit `chore: bump version 1.0.0 -> 1.0.1` on `main`, authored by the App.

### Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `github_app_id` | yes | – | App ID from the app settings page |
| `github_app_private_key_path` | yes | – | Path to the downloaded `.pem` |
| `repo_owner` / `repo_name` | yes | – | Target repository |
| `repo_branch` | no | `main` | Branch to clone and push to |
| `version_file` | no | `VERSION` | File containing `X.Y.Z` |
| `workdir` | no | `/tmp/github-app-demo` | Local clone location |
| `commit_author_name` / `commit_author_email` | no | placeholders | Commit identity. For the proper bot avatar use `<app-slug>[bot]` and `<bot-user-id>+<app-slug>[bot]@users.noreply.github.com` (bot id: `curl https://api.github.com/users/<app-slug>%5Bbot%5D`) |

## What the playbook does, step by step

| Step | Task | Notes |
|---|---|---|
| 1 | Build + sign JWT | `iat`=now-60s, `exp`=now+9min, `iss`=App ID; signed with `openssl dgst -sha256 -sign` (no extra Python libs) |
| 2 | `GET /repos/{o}/{r}/installation` | Finds the installation id automatically |
| 3 | `POST /app/installations/{id}/access_tokens` | Requests a token limited to this repo and `contents: write` |
| 4 | `git clone` | Token is sent as an `Authorization: basic base64(x-access-token:TOKEN)` header via `GIT_CONFIG_*` env vars, so it is never stored in the remote URL or `.git/config` |
| 5 | Bump `VERSION` | Reads, validates `X.Y.Z`, increments patch |
| 6 | `git commit` + `git push origin HEAD:main` | Same token header used for push |

Tasks that handle secrets use `no_log: true`; remove it temporarily when debugging.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `404` on `/repos/.../installation` | App is not installed on that repo, or wrong owner/name |
| `401 Bad credentials` / "A JSON web token could not be decoded" | Wrong App ID, wrong `.pem`, or system clock out of sync |
| `403 Resource not accessible by integration` | App lacks *Contents: Read and write* (after changing permissions, accept the new permissions on the installation page) |
| `remote: Protected branch update failed` | Add the App to the branch ruleset bypass list |
| `openssl ... Could not read private key` | Wrong key path or key not in PEM format |

## Security notes

- Never commit the `.pem` (`.gitignore` already excludes `*.pem` and `vars.yml`).
- In real automation, store the key in a secret manager / Ansible Vault / CI secrets.
- Rotate the private key from the App settings page if it leaks; you can have several keys active.
