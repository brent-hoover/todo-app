# Todo App

A Flask-based todo application with PostgreSQL backend, packaged as a Helm chart for Kubernetes deployment via Flux.

## Features

- RESTful API for todo operations
- PostgreSQL database integration
- Web UI for managing todos
- Health checks and monitoring endpoints
- Helm chart with built-in PostgreSQL dependency
- Environment-specific configurations

## Local Development

```bash
# Install dependencies
pip install -r src/requirements.txt

# Run PostgreSQL locally
docker run -d \
  --name postgres \
  -e POSTGRES_DB=todos \
  -e POSTGRES_USER=todouser \
  -e POSTGRES_PASSWORD=todopass \
  -p 5432:5432 \
  postgres:14

# Run the app
export DB_USER=todouser
export DB_PASSWORD=todopass
export DB_HOST=localhost
export DB_NAME=todos
python src/app.py
```

## Building the Docker Image

```bash
docker build -t todo-app:latest .
```

## Helm Chart

The application includes a Helm chart with PostgreSQL as a dependency.

### Install locally with Helm

```bash
# Update dependencies
helm dependency update charts/todo-app

# Install in dev
helm install todo-app charts/todo-app \
  -f charts/todo-app/values-dev.yaml \
  -n dev --create-namespace

# Install in production
helm install todo-app charts/todo-app \
  -f charts/todo-app/values-production.yaml \
  -n production --create-namespace
```

## GitOps with Flux

This application is designed to be deployed via Flux. Add this repository as a source in your Flux configuration:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: todo-app
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/your-org/todo-app
  ref:
    branch: main
```

Then create HelmReleases for each environment pointing to this chart.

## API Endpoints

- `GET /` - Web UI
- `GET /health` - Health check
- `GET /api/todos` - List all todos
- `POST /api/todos` - Create a todo
- `PUT /api/todos/<id>` - Update a todo
- `DELETE /api/todos/<id>` - Delete a todo