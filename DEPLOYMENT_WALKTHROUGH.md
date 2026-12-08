# EC2 Deployment Walkthrough

This guide explains, step by step, how the GitHub Actions deployment works and what we fixed. The workflow is in [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml).

## The short version

When code is pushed to `main`, GitHub Actions:

1. Checks that the Flask app starts.
2. Connects to the EC2 instance using SSH.
3. Creates a writable deployment folder.
4. Copies the app files to EC2 using SCP.
5. Installs the app's Python packages.
6. Creates or updates and starts a `systemd` service that runs Gunicorn.
7. Configures Nginx to forward public HTTP requests to Gunicorn and verifies the Flask page.

Gunicorn listens only on `127.0.0.1:8000` on EC2. The workflow configures Nginx as the public HTTP entry point. HTTPS requires a domain name and separate TLS configuration.

## A few terms

- **EC2**: the virtual Linux server hosted by AWS.
- **GitHub Actions**: GitHub's service for running automated jobs, such as tests and deployments.
- **Workflow**: the instructions GitHub Actions follows. This project's workflow is `deploy.yml`.
- **SSH**: a secure connection used to run commands on the EC2 server.
- **SCP**: a secure way to copy files over SSH.
- **Private key**: the secret credential used to prove the workflow is allowed to connect. Keep it private.
- **Public key**: the matching key installed on EC2 in `~/.ssh/authorized_keys`. It is okay to share, but it cannot be used to log in by itself.
- **Passphrase**: an optional password that encrypts a private key. The workflow needs both the encrypted key and its passphrase.
- **Virtual environment (`.venv`)**: a project-specific place for Python packages.
- **Gunicorn**: the production server process running the Flask app.
- **systemd**: Linux's service manager. It starts the app and can restart it if it stops.
- **Nginx**: a web server that can accept public HTTP requests and forward them to Gunicorn.

## GitHub Actions secrets

In the repository, open **Settings → Secrets and variables → Actions**. The workflow reads these secret names:

| Secret | What it contains |
| --- | --- |
| `EC2_HOST` | The EC2 public IP address or public DNS name. |
| `EC2_USERNAME` | The Linux login name, `ec2-user` for this instance. |
| `EC2_SSH_KEY` | The full contents of the matching OpenSSH private-key file. |
| `EC2_SSH_PASSPHRASE` | The passphrase for that private key. Keep it set if the key is encrypted. |
| `EC2_APP_DIR` | The deployment directory, normally `/opt/flask-test`. |
| `EC2_SSH_PORT` | SSH port; normally `22`. |

Do not put the private key or its passphrase in the repository, in this document, or in a chat. The `.pub` file is the public key; the file without `.pub` is the private key.

## What happens during a deployment

### 1. GitHub tests the app

The `test` job installs the requirements and starts the app on the GitHub runner. This checks that the code can start; it does not check the EC2 server.

### 2. The workflow prepares the deployment folder

The workflow connects as `EC2_USERNAME`, creates `EC2_APP_DIR` if needed, and gives that folder to the deployment user. This is necessary because a normal user cannot create files under `/opt` by default.

### 3. The workflow copies the app

SCP copies `app.py`, `templates`, and `requirements.txt` to EC2. It does not copy your local virtual environment or private SSH key.

### 4. The workflow installs and starts the app

On EC2, it creates `.venv`, installs `requirements.txt`, writes `/etc/systemd/system/flaskapp.service`, reloads systemd, and enables and restarts `flaskapp`.

The service runs Gunicorn on `127.0.0.1:8000`. The `127.0.0.1` address means "only this EC2 machine"; it is not directly reachable from the public internet. This is intentional when Nginx is used as the public entry point.

The workflow backs up the default Nginx site, replaces it with a reverse-proxy configuration, tests that configuration, and reloads Nginx. Anyone who can reach the instance over HTTP can use the app. It has no login, so do not store private information in it.

## What we fixed

1. **The SSH key could not be parsed.** The workflow now receives an OpenSSH private key and its passphrase through `EC2_SSH_KEY` and `EC2_SSH_PASSPHRASE`.
2. **SCP could not create the destination folder.** The workflow now creates the folder and sets its ownership before copying files.
3. **The service did not exist.** The workflow now creates and enables `flaskapp.service` instead of assuming it was already installed.
4. **`script_stop` was an unsupported SSH-action input.** It was removed. The remote scripts use `set -e` so a failed command stops the script.
5. **Nginx showed its welcome page.** The workflow now backs up the default site, proxies HTTP requests to Gunicorn, validates the configuration, and checks for the Flask page.

## How to check the app

### Know which terminal you are using

- **Windows PowerShell** is on your computer. The private key is stored here.
- **EC2 terminal** is the remote Linux server. A prompt like `[ec2-user@ip-... ~]$` means you are already logged in to EC2.

Run the SSH command in Windows PowerShell, not at the EC2 prompt:

```powershell
ssh -i "$HOME\.ssh\github-actions-deploy" ec2-user@<EC2 public IP>
```

Do not copy the private key to EC2. Once connected, run the Linux service-check commands below at the EC2 prompt.

### Check the deployment in GitHub

Open the repository's **Actions** tab. A successful deployment should show green checks for the test job and all deployment steps.

### Check the service on EC2

Connect to EC2 as `ec2-user`, then run:

```bash
sudo systemctl is-active flaskapp
curl -i http://127.0.0.1:8000/
```

The first command should print `active`. The second should return the Flask page from Gunicorn.

If the service is not active, inspect its logs:

```bash
sudo journalctl -u flaskapp -n 50 --no-pager
```

### Check the public website

Open `http://<EC2 public IP>/` in a browser. The Flask page should say **My to-do list** and show **Add task**.

The public IP shown in the EC2 console is auto-assigned for this instance and can change after a stop/start. If it changes, update `EC2_HOST` and use the new address.

## Public check and remaining step

Before the proxy change, the public HTTP address returned **Welcome to nginx!**. EC2-side checks confirmed `flaskapp` was active and Gunicorn returned the Flask page on `127.0.0.1:8000`.

After the updated workflow runs, `http://<EC2 public IP>/` should show **My to-do list**. Public HTTP is available to anyone allowed by the security group, and this app currently has no login. A check of HTTPS timed out; HTTPS still needs a domain, TLS certificate, and Nginx TLS configuration.

Do not expose port `8000` publicly; keep Gunicorn on localhost and use Nginx as the reverse proxy. The security group must allow inbound TCP port `80` for public HTTP access and keep SSH port `22` restricted to trusted addresses.

## Common errors and what they mean

| Error or symptom | What it usually means |
| --- | --- |
| `ssh: no key found` | `EC2_SSH_KEY` is empty or is not in a supported private-key format. |
| `private key is passphrase protected` | Set `EC2_SSH_PASSPHRASE` to the passphrase for the exact key stored in `EC2_SSH_KEY`. |
| SCP fails while creating its target folder | The target folder is missing or not writable. The workflow prepares it before copying. |
| `flaskapp.service: Unit not found` | The service unit has not been installed or systemd has not reloaded it. The updated workflow creates the unit and reloads systemd. |
| The public page says `Welcome to nginx!` | Nginx is serving its default page instead of forwarding requests to Flask. |
| Public port `8000` does not respond | Expected: Gunicorn listens only on EC2's localhost address. Check it from EC2 with `curl http://127.0.0.1:8000/`. |
| Public HTTP times out | Check that the EC2 security group allows inbound TCP port `80`. |
| HTTPS does not respond | HTTPS/TLS has not been configured, or the port `443` security-group rule or certificate is missing. |
