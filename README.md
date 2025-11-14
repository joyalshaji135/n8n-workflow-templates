# n8n Workflow Automation

[n8n](https://n8n.io/) is a fair-code licensed workflow automation tool that enables you to connect any app with an API.

## 🚀 Overview

This project contains n8n workflows for automating various business processes and integrations.

## 📋 Prerequisites

Before you begin, ensure you have:
- Node.js 16+ or Docker
- For production: PostgreSQL database (optional but recommended)

## 🛠️ Installation

### Using Docker (Recommended)

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

### Using npm

```bash
npm install n8n -g
n8n start
```

### Docker Compose

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - 5678:5678
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=user
      - N8N_BASIC_AUTH_PASSWORD=password
    volumes:
      - n8n_data:/home/node/.n8n
volumes:
  n8n_data:
```

## ⚙️ Configuration

### Environment Variables

Key environment variables:

```bash
# Database
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=localhost
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=password

# Security
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=password

# Encryption
N8N_ENCRYPTION_KEY=your-encryption-key

# URL
N8N_HOST=localhost
N8N_PORT=5678
N8N_PROTOCOL=https
```

## 📁 Project Structure

```
n8n-project/
├── workflows/          # Exported workflow JSON files
├── credentials/        # Credential templates (without secrets)
├── docker-compose.yml  # Docker configuration
├── .env.example       # Environment variables template
└── README.md
```

## 🔄 Workflows

### Available Workflows

1. **Data Sync Workflow** - Syncs data between CRM and database
2. **Notification System** - Sends alerts via email/Slack
3. **API Integration** - Connects external APIs with internal systems

### Importing Workflows

1. Export workflow JSON from n8n interface
2. Save to `workflows/` directory
3. Import via n8n UI or use n8n API

## 🔐 Security

- Enable authentication in production
- Use environment variables for credentials
- Regular security updates
- Network isolation for production deployments

## 🚀 Deployment

### Production with Docker Compose

```bash
docker-compose up -d
```

### Kubernetes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n
spec:
  replicas: 1
  selector:
    matchLabels:
      app: n8n
  template:
    metadata:
      labels:
        app: n8n
    spec:
      containers:
      - name: n8n
        image: n8nio/n8n:latest
        ports:
        - containerPort: 5678
        env:
        - name: N8N_BASIC_AUTH_ACTIVE
          value: "true"
```

## 📊 Monitoring

- n8n built-in execution history
- Custom logging
- Health checks on `/healthz` endpoint

## 🤝 Development

### Adding New Nodes

1. Create custom node in `custom-nodes/` directory
2. Follow n8n node development guidelines
3. Test thoroughly before production use

### Backup Strategy

```bash
# Backup workflows
docker exec n8n-container n8n export:workflow --backup --output=backup.json

# Backup credentials (ensure security)
docker exec n8n-container n8n export:credentials --backup --output=credentials.json
```

## 🐛 Troubleshooting

### Common Issues

1. **Port already in use**
   ```bash
   lsof -i :5678
   kill -9 <PID>
   ```

2. **Database connection issues**
   - Verify credentials
   - Check network connectivity
   - Ensure database is running

3. **Authentication problems**
   - Verify environment variables
   - Check basic auth settings

### Logs

```bash
# Docker logs
docker logs n8n-container

# Enable debug logging
N8N_LOG_LEVEL=debug
```

## 📚 Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [n8n GitHub](https://github.com/n8n-io/n8n)
- [n8n Workflow Examples](https://n8n.io/workflows/)

## 📄 License

This project uses n8n which is [fair-code](https://faircode.io/) licensed under [Apache 2.0 with Commons Clause](https://github.com/n8n-io/n8n/blob/master/packages/cli/LICENSE.md).

---

**Note**: Always secure your n8n instance with proper authentication and network security measures in production environments.


## Key Sections Explained:

1. **Overview**: Brief description of what n8n is
2. **Installation**: Multiple installation methods (Docker, npm, Docker Compose)
3. **Configuration**: Essential environment variables and security settings
4. **Workflows**: How to manage and import workflows
5. **Security**: Critical security considerations
6. **Deployment**: Production deployment examples
7. **Troubleshooting**: Common issues and solutions

## Customization Tips:

- Add your specific workflow descriptions
- Include your organization's security requirements
- Add team-specific deployment instructions
- Include your monitoring and alerting setup
- Add any custom nodes or integrations you've developed
