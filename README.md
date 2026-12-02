# DockerWave

**Docker in the browser.** A web dashboard to pull images, start, stop, inspect and delete containers, and build and push images to a registry, without touching the command line.

![The DockerWave containers dashboard](client/src/assets/dash.png)

## What it does

- **Accounts:** register, log in and out, with sessions stored in Redis and passwords hashed with bcrypt
- **Containers:** list every container on the host with its state, then start, stop, delete or open one for details
- **Pull:** pull an image from Docker Hub and run it as a new container
- **Build and push:** upload a Dockerfile, build the image on the server and push it to your registry
- **Health check:** a `/health` endpoint, plus request logging, for running it on a real server

## How it works

```
React + Tailwind  ──axios──▶  Flask API  ──Docker SDK──▶  Docker Engine
     (client/)                (server/)        │
                                  │            └── /var/run/docker.sock
                         SQLite (users) · Redis (sessions)
```

The Flask API talks to the Docker Engine through the [Docker SDK for Python](https://docker-py.readthedocs.io/). For image builds, it packs the uploaded Dockerfile into an in-memory tar archive and streams the build and push output back.

## Stack

| Layer    | Tools                                                                 |
| -------- | --------------------------------------------------------------------- |
| Frontend | React 18, React Router, Tailwind CSS, axios                           |
| Backend  | Python, Flask 3, Docker SDK, SQLAlchemy + Flask-Migrate, Flask-Session |
| Data     | SQLite (users), Redis (sessions)                                      |
| Ops      | gunicorn, nginx, systemd, AWS EC2, GitHub Actions                     |

## Run it locally

You need Python 3.12, Node 18+, Docker and Redis running.

```bash
# API
cd server
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # then set SECRET_KEY and ALLOWED_ORIGINS=http://localhost:3000
flask --app app run --port 5000

# Client (in another terminal)
cd client
npm install
REACT_APP_API_URL=http://localhost:5000 npm start
```

## Deploying

`scripts/` holds everything needed for one Ubuntu 22.04 EC2 instance:

- `provision.sh` installs Docker, Redis, Python, Node and nginx
- `nginx.conf` serves the React build and proxies the API
- `dockerwave.service` runs gunicorn under systemd
- `deploy.sh` pulls the latest code and only rebuilds the parts that changed

Every push to `master` triggers `.github/workflows/deploy.yml`, which connects to the server over SSH and runs `deploy.sh`.

## What I'd do next

- **Security first.** Access to the Docker socket is effectively root on the host. Before multi-user use I'd scope each user to their own containers and run the API behind a socket proxy with an allow-list.
- Stream build and pull logs to the browser over WebSockets instead of only printing them on the server.
- Show live CPU and memory stats on each container page.
- Add tests for the API routes, with the Docker client mocked.

---

Built by [Joel Cyril Odoom](https://portfolio-o-eight.vercel.app). First version in 2024, deployment added in 2026.
