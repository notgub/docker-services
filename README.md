# Docker Services

A collection of Docker Compose services for development and production environments.

## Services

### Available Services

- **Jenkins** - CI/CD automation server
- **PostgreSQL** - Relational database (ready for setup)
- **Redis** - In-memory data structure store (ready for setup)
- **Nginx** - Web server and reverse proxy (ready for setup)
- **Elasticsearch** - Search and analytics engine (ready for setup)
- **Grafana** - Metrics visualization and monitoring (ready for setup)
- **Prometheus** - Monitoring system and time series database (ready for setup)

## Quick Start

Each service has its own directory under `services/` with a `docker-compose.yml` file.

### Running Jenkins

```bash
cd services/jenkins
docker compose up -d
```

Access Jenkins at: http://localhost:8080

### Running Other Services

Navigate to any service directory and run:

```bash
cd services/<service-name>
docker compose up -d
```

## Project Structure

```
services/
├── jenkins/          # CI/CD server
├── postgres/         # Database
├── redis/           # Cache/Message broker
├── nginx/           # Web server
├── elasticsearch/   # Search engine
├── grafana/         # Monitoring dashboard
└── prometheus/      # Monitoring system
```

## Adding New Services

1. Create a new directory under `services/`
2. Add a `docker-compose.yml` file
3. Include a `README.md` with service-specific instructions
4. Update this main README if needed

## Common Commands

```bash
# Start all services in a directory
docker compose up -d

# Stop all services
docker compose down

# View logs
docker compose logs -f

# Restart services
docker compose restart

# Remove everything including volumes
docker compose down -v
```
