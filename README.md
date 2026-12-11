# Flask To-Do List

A small Flask app for adding tasks, marking them complete, and deleting them. Tasks are saved in a local SQLite database at `instance/todos.sqlite3`, so they remain after you stop and restart the app.

## Requirements

- Windows 10 or 11
- Python 3 installed and available as `py` in PowerShell

## Run with Docker

### Persist data with Docker Compose

The recommended way to run the application is with Docker Compose. It persists the SQLite database in a named Docker volume.

From the project folder, run this command to build the image if needed and start the application in the background:

```powershell
docker compose up --build -d
```

Open [http://localhost:5000](http://localhost:5000).

View container status and logs:

```powershell
docker compose ps
docker compose logs -f
```

Stop the application without deleting its data:

```powershell
docker compose down
```

Start it again later:

```powershell
docker compose up -d
```

The named Docker volume stores `todos.sqlite3`. Removing containers with `docker compose down` does not remove this volume.

To permanently remove the application data:

```powershell
docker compose down
docker volume rm flask-todo_flask-todo-data
```

### Run with Docker commands

The Docker setup packages the Flask application with Gunicorn and stores the SQLite database in a Docker volume.

### 1. Start Docker Desktop

Install Docker Desktop, open it, and wait until Docker reports that the engine is running.

Verify the Docker engine:

```powershell
docker --version
docker info
```

If `docker info` reports that the engine is unavailable, start Docker Desktop and try the command again.

### 2. Open the project folder

Open PowerShell and change to the repository folder:

```powershell
cd "C:\Users\abine\OneDrive\Documents\GitHub\flaskTest"
```

If the project is stored somewhere else, replace the path with the folder that contains `Dockerfile`, `app.py`, and `requirements.txt`.

### 3. Build the Docker image

```powershell
docker build -t flask-todo .
```

`-t flask-todo` gives the image the name `flask-todo`. The Dockerfile copies the application into `/app`, installs the Python packages, creates a non-root application user, and starts Gunicorn on port `3000`.

### 4. Create and start the container

```powershell
docker run -d --name flask-todo -p 5000:3000 -v flask-todo-data:/app/instance flask-todo
```

The options do the following:

- `-d` runs the container in the background.
- `--name flask-todo` gives the container a predictable name.
- `-p 5000:3000` connects external port `5000` on the Windows host to internal port `3000` in the container.
- `-v flask-todo-data:/app/instance` creates or reuses a named Docker volume for the SQLite database.

### 5. Open the application

Open [http://localhost:5000](http://localhost:5000).

You can verify that the server responds from PowerShell:

```powershell
Invoke-WebRequest -Uri "http://localhost:5000" -UseBasicParsing
```

You should receive an HTTP `200` response.

### Stop, start, and inspect the container

Stop the container:

```powershell
docker stop flask-todo
```

Start it again later:

```powershell
docker start flask-todo
```

Check whether it is running:

```powershell
docker ps
```

View application logs:

```powershell
docker logs -f flask-todo
```

Press **Ctrl+C** to stop following the logs.

### Rebuild after application changes

Remove the existing container and rebuild the image:

```powershell
docker rm -f flask-todo
docker build -t flask-todo .
docker run -d --name flask-todo -p 5000:3000 -v flask-todo-data:/app/instance flask-todo
```

The named volume preserves tasks across container rebuilds.

### Remove the container and its data

Remove the container without deleting the saved tasks:

```powershell
docker rm -f flask-todo
```

Run the `docker run` command again to recreate it using `flask-todo-data`.

To permanently delete both the container and saved tasks:

```powershell
docker rm -f flask-todo
docker volume rm flask-todo-data
```

The volume deletion cannot be undone.

### Docker troubleshooting

If port `5000` is already in use, publish the app on another external host port, for example:

```powershell
docker run -d --name flask-todo -p 5001:3000 -v flask-todo-data:/app/instance flask-todo
```

Then open [http://localhost:5001](http://localhost:5001).

If Docker reports that `flask-todo` already exists, remove the old container:

```powershell
docker rm -f flask-todo
```

If Python is not installed, install it from [python.org](https://www.python.org/downloads/windows/). In the installer, enable **Add python.exe to PATH**. Close and reopen PowerShell after installation.

Check Python is available:

```powershell
py --version
```

## First-time setup and run (PowerShell)

1. Open PowerShell.
2. Go to the project folder:

   ```powershell
   cd "$HOME\OneDrive\Documents\GitHub\flaskTest"
   ```

   If you saved the project somewhere else, use that folder path instead.
3. Create a virtual environment. You only need to do this once:

   ```powershell
   py -m venv .venv
   ```
4. Activate it:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
5. Install the required packages:

   ```powershell
   .\.venv\Scripts\python.exe -m pip install --upgrade pip
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

   The virtual environment path ensures these packages are installed for this project and does not depend on the global `python` command.

6. Start the app:

   ```powershell
   .\.venv\Scripts\python.exe -m flask --app app run --debug
   ```
7. Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.
8. Add tasks in the box. Use **Done** to mark a task complete and **Undo** to reopen it; use **Delete** to remove a task.
9. To stop the app, return to PowerShell and press **Ctrl+C**.

## If PowerShell blocks activation

Run these from the project folder instead of activating the environment:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m flask --app app run --debug
```

## Start the app later

Open PowerShell, go to the project folder, and run:

```powershell
.\.venv\Scripts\python.exe -m flask --app app run --debug
```

Alternatively, activate the environment and use `python`:

```powershell
.\.venv\Scripts\Activate.ps1
python -m flask --app app run --debug
```

Your tasks are stored in `instance/todos.sqlite3`. Keep that file to preserve your list.

## Run on Amazon EC2 with Docker Compose

The Docker Compose configuration runs the app in a container on port `3000`, publishes it on EC2 port `5000`, and keeps the SQLite database in a named Docker volume. These instructions are for Amazon Linux 2023 and start the app manually; they do not use the GitHub Actions workflow below.

### Install Docker on EC2

Connect to the instance as `ec2-user` and install Docker:

```bash
sudo dnf update -y
sudo dnf install -y docker git curl
sudo systemctl enable --now docker
sudo docker version
```

Install the Docker Compose plugin:

```bash
sudo mkdir -p /usr/local/lib/docker/cli-plugins

case "$(uname -m)" in
  x86_64) ARCH=x86_64 ;;
  aarch64) ARCH=aarch64 ;;
  *) echo "Unsupported EC2 architecture"; exit 1 ;;
esac

sudo curl -fL "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-${ARCH}" \
  -o /usr/local/lib/docker/cli-plugins/docker-compose
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
sudo docker compose version
```

### Get the application and start it

If the GitHub repository is public, clone it on EC2:

```bash
cd ~
git clone https://github.com/Abineshimmortal/flaskTest.git
cd flaskTest
```

For a private repository, configure secure GitHub access for the instance before cloning. Do not copy an EC2 private key into the repository.

Build and start the container:

```bash
sudo docker compose up -d --build
sudo docker compose ps
```

In the EC2 security group, allow inbound TCP port `5000` from your own IP address for testing. Then open `http://EC2_PUBLIC_IP:5000` in your browser. This app does not have user authentication, so do not expose it publicly unless you have added appropriate access controls.

### Update, inspect, and stop the app

After pushing changes to the repository, update the EC2 checkout and rebuild:

```bash
cd ~/flaskTest
git pull
sudo docker compose up -d --build
```

View container status and logs:

```bash
sudo docker compose ps
sudo docker compose logs -f
```

Press **Ctrl+C** to stop following logs; the app keeps running. Stop the container with:

```bash
sudo docker compose down
```

The named volume preserves the SQLite database when the container is rebuilt or stopped. Do not add `-v` to the `down` command unless you intend to delete that data.

## GitHub Actions Docker CI/CD-la deploy pannuradhu

Indha project-la Docker image-a build panni Docker Hub-ku push pannitu, **andha same commit-tagged image-ai** EC2-la pull panni run panna GitHub Actions use pannrom.

Actual deployment workflow: [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml).

`.github/workflows/learning-template.yml` vera oru learning/demo workflow. Adhu example archive build pannum; actual Docker image deploy pannaadhu. Nijamaana Docker deployment-ku **Test and deploy Docker image to EC2** workflow-ai use pannunga.

### Flow eppadi nadakkum?

`main` branch-ku code push pannumbodhu workflow automatic-a start aagum. GitHub **Actions** tab-la irundhum manual-a `workflow_dispatch` moolama start pannalaam.

1. **Test:** GitHub runner Python dependencies install pannum; Flask app routes-um app response-um check pannum.
2. **Build:** Test pass aana piragu, repository `Dockerfile` use panni Docker image build pannum.
3. **Push:** Image Docker Hub-ku push aagum. Rendu tags create aagum:
   - `abineshraghu0127/flasktodo:latest`
   - `abineshraghu0127/flasktodo:<commit-SHA>`
4. **Deploy:** GitHub Actions SSH moolama EC2-kku connect aagi, andha run-oda `<commit-SHA>` image-ai Docker Hub-lirundhu pull pannum. EC2-la pudhu image rebuild pannaadhu.
5. **Run and check:** Pazhaiya `flaskapp` systemd service irundhaal stop pannum; pazhaiya `flasktodo` container-ai remove pannitu, pudhu image-ai start pannum. App `127.0.0.1:8000`-la respond aagudha-nu check pannum.

Container-kulla app port `3000`-la listen pannum. EC2-la adhu `127.0.0.1:8000`-ku mattum map aagum; Nginx irundhaal adhu public HTTP requests-ai container-kku forward pannalaam. `flask-todo-data` Docker volume SQLite database-ai container restart/redeploy aanaalum preserve pannum.

### GitHub secrets setup

GitHub repository-la **Settings → Secrets and variables → Actions → New repository secret** open panni indha secret names create pannunga:

| Secret name | Value enna? |
| --- | --- |
| `DOCKERHUB_USERNAME` | Docker Hub username: `abineshraghu0127`. |
| `DOCKERHUB_TOKEN` | Docker Hub-la create panna **Repo Read & Write** personal access token. Token-ai password maadhiri secret-a vechukkonga. |
| `EC2_HOST` | EC2 public IPv4 address illa public DNS name. |
| `EC2_USERNAME` | EC2 Linux login username; indha instance-ku `ec2-user` use pannunga. |
| `EC2_SSH_KEY` | EC2-la login aaga use panra private SSH key-oda full content. |
| `EC2_SSH_PASSPHRASE` | SSH private key passphrase-protected-a irundhaal mattum andha passphrase. |
| `EC2_SSH_PORT` | Optional. SSH port; set pannalena `22` use aagum. |

`DOCKERHUB_TOKEN` value Docker Hub generate pannum token string; `docker login` command illa. Token-ai GitHub secret field-la mattum paste pannunga; README, source code, chat, logs-la poda vendaam. Token screenshot/chat-la expose aana udane Docker Hub-la revoke pannitu pudhu token create pannunga.

Workflow EC2-la login pannama Docker Hub image pull panna, `abineshraghu0127/flasktodo` repository public-a irukkanum. Private repository-a irundhaal EC2-kum registry login setup thevai.

### EC2-la oru murai setup seyyavendiyadhu

Indha workflow Docker Engine-ai EC2-la install pannaadhu. Adhai EC2 browser terminal/SSH terminal-la oru murai install seyyanum. Amazon Linux 2023-na:

```bash
sudo dnf update -y
sudo dnf install -y docker curl
sudo systemctl enable --now docker
sudo docker --version
```

`apt: command not found` vandhaal adhu Amazon Linux maadhiri OS-a irukkalaam; Ubuntu install commands (`apt`) use panna vendaam. OS confirm panna `cat /etc/os-release` run pannunga.

GitHub Actions SSH user-ku `sudo docker`-um `sudo systemctl`-um run panna permission irukkanum. Public HTTP thevai-na Nginx EC2-la install/configure aagi `127.0.0.1:8000`-ku proxy pannanum. Pazhaiya workflow Nginx config set pannirundhaal adhu appadiye irukkalaam; Docker workflow Nginx install/configure pannaadhu.

EC2 security group-la:

- Public website access-ku inbound TCP `80` allow pannunga.
- SSH TCP `22`-ai trusted IP addresses-kku mattum allow pannunga.
- `8000` port-ai internet-kku expose panna vendaam; container localhost-kku mattum bind aagum.

### Workflow run pannuradhu eppadi?

1. Code-um workflow file-um GitHub repository-oda `main` branch-ku commit/push pannunga.
2. Repository-la **Actions** tab open pannunga.
3. **Test and deploy Docker image to EC2** workflow-ai select pannunga.
4. Push moolama automatic-a start aagala-na **Run workflow** select panni `main` branch choose pannunga.
5. `test`, `build-and-push`, `deploy` jobs ellam green check aana deployment successful.

### Deployment verify pannuradhu

GitHub Actions-la ella jobs-um green-a irundhaalum, browser-la `http://<EC2-public-IP>/` open panni public site-ai check pannunga.

EC2 terminal-la container status, logs, local response check panna:

```bash
sudo docker ps --filter name=flasktodo
sudo docker logs --tail 100 flasktodo
curl -i http://127.0.0.1:8000/
```

### Common errors

| Error | Enna check pannanum? |
| --- | --- |
| `Username and password required` | GitHub-la `DOCKERHUB_USERNAME` matrum `DOCKERHUB_TOKEN` secrets set aagirukka check pannunga. |
| `Docker Engine must be installed` | EC2 terminal-la Docker install pannitu `sudo systemctl enable --now docker` run pannunga; Actions run-ai rerun pannunga. |
| `apt: command not found` | EC2 OS Amazon Linux-a irukkalaam. `cat /etc/os-release` use panni confirm pannitu Amazon Linux-ku `dnf` commands use pannunga. |
| EC2 SSH connect fail aagudhu | `EC2_HOST`, `EC2_USERNAME`, private key, passphrase, SSH port, security-group SSH rule check pannunga. |
| Docker Hub image pull fail aagudhu | Docker Hub repo public-a irukka, image push success-a irundhucha, EC2 internet access irukka check pannunga. |
| `deploy` job-la health check fail aagudhu | EC2-la `sudo docker logs --tail 100 flasktodo` run pannunga; port `8000`-la vera service irukka check pannunga. |
| Public website open aagala | EC2 security group inbound port `80`, Nginx status/upstream, EC2 public IP check pannunga. |

Indha Flask app-la login/authentication illa. Public-a expose pannina yaarum tasks use panna mudiyum; private data store panna vendaam. HTTPS-ku domain name matrum TLS setup separate-a thevai.
