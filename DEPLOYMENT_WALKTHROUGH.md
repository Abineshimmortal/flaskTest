# Docker Deployment to EC2

The GitHub Actions workflow is [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml). It tests the Flask app, builds and pushes a Docker image to Docker Hub, then connects to EC2 over SSH to replace the running app container.

## What happens on deployment

On a push to `main` (or when started manually from the Actions tab), the workflow:

1. Installs the Python requirements and checks that the Flask app responds.
2. Builds `abineshraghu0127/flasktodo` and pushes both `latest` and a commit-specific tag.
3. Connects to EC2 using SSH and pulls the commit-specific image.
4. Stops the old `flaskapp` systemd service if it exists, then starts the `flasktodo` container.
5. Checks that the app responds on EC2 at `127.0.0.1:8000`.

The container listens on port 3000 internally. Docker publishes it only on EC2's loopback interface at port 8000, so Nginx can continue proxying public HTTP traffic to `127.0.0.1:8000`. The container uses the persistent Docker volume `flask-todo-data` for the SQLite database.

## GitHub Actions secrets

In the repository, open **Settings → Secrets and variables → Actions** and add:

| Secret | What it contains |
| --- | --- |
| `DOCKERHUB_USERNAME` | Docker Hub account username. |
| `DOCKERHUB_TOKEN` | Docker Hub access token with permission to push the `abineshraghu0127/flasktodo` repository. |
| `EC2_HOST` | EC2 public IP address or public DNS name. |
| `EC2_USERNAME` | Linux login name, normally `ec2-user` for this instance. |
| `EC2_SSH_KEY` | Full contents of the OpenSSH private key authorized on EC2. |
| `EC2_SSH_PASSPHRASE` | Optional passphrase if the private key is encrypted. |
| `EC2_SSH_PORT` | Optional SSH port; defaults to `22`. |

The workflow expects the Docker Hub repository to be public so EC2 can pull the image without storing registry credentials on the server. `EC2_APP_DIR` is no longer used and can be removed if it was set for the previous deployment.

Never put private keys, passphrases, or access tokens in the repository. The SSH public key (the `.pub` file) must be installed in the EC2 user's `~/.ssh/authorized_keys`.

## EC2 requirements

- A Linux EC2 instance with Docker Engine installed and `systemd` available.
- The SSH user must be allowed to run Docker and manage system services with `sudo`.
- Nginx must be installed and configured to proxy requests to `http://127.0.0.1:8000`. The previous EC2 workflow configured this proxy; the Docker workflow leaves it in place.
- The EC2 security group should allow inbound TCP port `80` for public HTTP and restrict SSH access to trusted addresses. Do not expose port `8000` publicly.

The workflow enables and starts Docker during deployment. It does not install Docker Engine or configure Nginx.

## Checking the deployment

In the GitHub repository's **Actions** tab, open the latest workflow run. A successful run includes the test, image push, and EC2 deployment jobs.

On EC2, check the container and its logs:

```bash
sudo docker ps --filter name=flasktodo
sudo docker logs --tail 100 flasktodo
curl -i http://127.0.0.1:8000/
```

The public app should be available at `http://<EC2 public IP>/` if the security group permits HTTP and Nginx is configured.

The app currently has no login, so anyone who can reach it can use it. Do not store private information in it. HTTPS requires a domain name and separate TLS configuration.

## Common issues

| Symptom | What to check |
| --- | --- |
| Docker Hub login fails in Actions | Verify `DOCKERHUB_USERNAME` and that `DOCKERHUB_TOKEN` has write access. |
| EC2 cannot pull the image | Confirm the Docker Hub repository is public and the instance has internet access. |
| SSH deployment fails | Check `EC2_HOST`, `EC2_USERNAME`, the private key/passphrase, SSH port, and EC2 security-group rules. |
| `Docker Engine must be installed` | Install Docker Engine on EC2 and ensure the SSH user can run `sudo docker`. |
| Container check fails | Inspect `sudo docker logs --tail 100 flasktodo` on EC2. |
| Public HTTP does not respond | Check Nginx and confirm its upstream is `127.0.0.1:8000`; allow inbound port `80` in the EC2 security group. |
| Existing `flaskapp` service still runs | The workflow disables it when `/etc/systemd/system/flaskapp.service` exists. Check it with `sudo systemctl status flaskapp`. |
