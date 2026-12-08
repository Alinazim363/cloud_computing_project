# Containerized To-Do List on Google Kubernetes Engine

A Flask to-do list app split into two services: a web frontend running in Docker on Google Kubernetes Engine (GKE), and a REST API with a SQLite database running on a Google Cloud VM.

Built for a Cloud Computing course at Fordham University, Spring 2025.

## Architecture

```
Browser -> GKE load balancer (port 80) -> Flask frontend in Docker (port 5002)
        -> REST API on a Compute Engine VM (port 5001) -> SQLite
```

## Features

- Add, complete, and delete to-do items
- Filter items by category (work, school, personal, miscellaneous)
- Translate the page into Spanish, French, German, or Chinese

## Files

| File | Purpose |
|---|---|
| `todolist.py` | Flask frontend |
| `todolist_api.py` | REST API |
| `templates/index.html` | Web page template |
| `schema.sql`, `init_db.py` | Create the SQLite database |
| `Dockerfile` | Builds the frontend image |
| `deployment.yaml` | Kubernetes deployment and load balancer service |
| `create_cluster.sh` | Creates the GKE cluster |
| `startup.sh` | Creates the API's VM and firewall rule |

## API

| Method | Endpoint | Action |
|---|---|---|
| GET | `/api/items` | List all items |
| POST | `/api/items` | Add an item |
| PUT | `/api/items/<id>` | Mark an item as done |
| DELETE | `/api/items/<id>` | Delete an item |

## Run locally

Use Python 3.11, the version in the Dockerfile.

```bash
pip install flask requests googletrans==4.0.0-rc1

# Creates an empty database (erases any existing to-do items)
python init_db.py

# Terminal 1: start the API
python todolist_api.py

# Terminal 2: start the frontend
TODO_API_URL=http://localhost:5001 python todolist.py
```

Then open http://localhost:5002.

## Deploy the frontend

With the API already running on a VM, set `TODO_API_URL` in `deployment.yaml` to the VM's address and `image` to your own Docker Hub image, then:

```bash
docker build -t <dockerhub-user>/todolist-frontend:<tag> .
docker push <dockerhub-user>/todolist-frontend:<tag>

bash create_cluster.sh
kubectl apply -f deployment.yaml
kubectl get service todolist-frontend-service
```

The last command shows the external IP address for the app.

## Note

This was a class project. The API has no login or authentication, so it should not be left running on a public address.
