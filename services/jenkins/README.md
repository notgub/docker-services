# Jenkins Service

A simple Jenkins setup using Docker Compose.

## Quick Start

1. Start Jenkins:
```bash
docker-compose up -d
```

2. Access Jenkins:
   - URL: http://localhost:8080
   - Initial admin password: `86508a406aef46aa95756ceda61b7f75`
   - Or check the container logs with:
   ```bash
   docker compose logs jenkins
   ```

3. Follow the setup wizard to complete Jenkins configuration.

## Configuration

- **Port**: 8080 (Web UI)
- **Port**: 50000 (Agent communication)
- **Data Persistence**: Jenkins data is stored in a Docker volume
- **Docker Socket**: Mounted for Docker-in-Docker capabilities

## Useful Commands

```bash
# Start the service
docker compose up -d

# Stop the service
docker compose down

# View logs
docker compose logs -f jenkins

# Restart the service
docker compose restart jenkins

# Remove everything (including data)
docker compose down -v
```

## Notes

- The Jenkins home directory is persisted in a Docker volume
- Docker socket is mounted to allow Jenkins to run Docker commands
- Uses Jenkins LTS with JDK 17
