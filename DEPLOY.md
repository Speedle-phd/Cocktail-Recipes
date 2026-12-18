# Automatic deploys (CI/CD)

`.github/workflows/ci.yml` runs on every pull request and every push to `main`:

1. **Checks:** `npm test` and `npm run build` (Node 24, like the Dockerfile), plus
   actionlint, shellcheck and zizmor for the workflow and the deploy script. Pull
   requests also get a dependency review that fails on new HIGH/CRITICAL vulnerabilities.
2. **Image:** the production image is built on every run. On `main` it is pushed to
   `ghcr.io/speedle-phd/cocktail-recipes`, tagged with the commit SHA and `main`.
3. **Deploy (main only):** GitHub connects to the server over SSH as `deploy`. That key
   can only run `deploy/deploy.sh <sha>`, which checks the commit is on `main`, checks it
   out, pulls its image, starts it and waits for the health check. If the new version
   isn't healthy, the script starts the previous one again.

Pushes that only change Markdown files or `dependabot.yml` don't deploy. Dependabot opens
grouped weekly PRs for npm packages, Docker base images, GitHub Actions and the CI tool
images (`.github/compose.tools.yaml`). New releases wait 7 days. **Merging such a PR
deploys it**, so nothing merges automatically.

## One-time server setup

Skip the first two commands if the server already has the `deploy` user from another app.

```sh
sudo adduser --disabled-password --gecos "" deploy
sudo usermod -aG docker deploy        # docker group = root-equivalent on this host
sudo mkdir -p /docker/cocktail /docker/cocktail-state
sudo chown deploy:deploy /docker/cocktail /docker/cocktail-state
sudo -u deploy -H git clone https://github.com/Speedle-phd/Cocktail-Recipes.git /docker/cocktail
sudo -u deploy -H cp /docker/cocktail/.env.example /docker/cocktail/.env
```

Set `PORT` in `/docker/cocktail/.env` to a port no other app on the server uses. The
app listens on `127.0.0.1` only; the reverse proxy on the server must point to that port.

If the app already runs from another folder, stop it there first (`docker compose down`),
or its container keeps the port.

On your own PC, create a key pair used only by this repository's GitHub Actions:

```sh
ssh-keygen -t ed25519 -f cocktail-recipes_deploy -C github-actions-cocktail-recipes
```

Press Enter twice for an empty passphrase. Don't reuse another app's key: each key is
locked to one app's deploy script.

On the server, add the **public** key as a new line in `/home/deploy/.ssh/authorized_keys`
(folder mode 700, file 600, owned by `deploy`):

```text
command="/bin/bash /docker/cocktail/deploy/deploy.sh",restrict ssh-ed25519 AAAA… github-actions-cocktail-recipes
```

In the GitHub repository, under **Settings → Secrets and variables → Actions**, add these
secrets:

| Secret | Value |
|---|---|
| `SSH_HOST` | server host name or IP |
| `SSH_PRIVATE_KEY` | the whole private key file `cocktail-recipes_deploy` |
| `SSH_KNOWN_HOSTS` | `<host> ` followed by the contents of the server's `/etc/ssh/ssh_host_ed25519_key.pub`. With a port other than 22, write `[<host>]:<port>` |
| `SSH_PORT` | optional: the SSH port if not 22 |

## First deploy

The first deploy job fails once, because the package is still private and the server may
not have the deploy script yet. After the first image push:

1. Make the package public, so the server can pull without logging in: GitHub profile →
   Packages → `cocktail-recipes` → Package settings → Change visibility.
2. On the server: `sudo -u deploy -H git -C /docker/cocktail pull`
3. Re-run the failed job on GitHub.

## Rolling back and deploying by hand

```sh
cat /docker/cocktail-state/deployed-commit      # what is running
cd /docker/cocktail
sudo -u deploy -H bash deploy/deploy.sh <older full commit SHA>
```

This works for commits that have an image on ghcr.io. Always run git and the deploy script
as `deploy`, never as root: root-owned files in `.git` make the next deploy fail.
