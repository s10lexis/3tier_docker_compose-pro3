# 🚀 3-Tier Microservices Application with Docker Compose

A production-ready 3-tier microservices architecture built with Docker Compose, featuring a React frontend, Flask backend API, and PostgreSQL database.

## 📋 Table of Contents

- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Services](#services)
- [Configuration](#configuration)
- [Development](#development)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🏗️ Architecture

This application follows a 3-tier architecture pattern:

```
┌─────────────────────────────────────┐
│  Tier 1: Presentation Layer         │
│  Frontend (Nginx + HTML/CSS/JS)     │
│  Port: 3000                          │
└──────────────┬──────────────────────┘
               │ HTTP/REST API
               ▼
┌─────────────────────────────────────┐
│  Tier 2: Application Layer          │
│  Backend (Flask API)                │
│  Port: 5000                          │
└──────────────┬──────────────────────┘
               │ PostgreSQL Protocol
               ▼
┌─────────────────────────────────────┐
│  Tier 3: Data Layer                 │
│  Database (PostgreSQL)              │
│  Port: 5432 (internal only)         │
└─────────────────────────────────────┘
```

### Key Features

✅ **Containerized Services** - All components run in isolated Docker containers  
✅ **Health Checks** - Automated health monitoring for all services  
✅ **Security Hardened** - Non-root users, no exposed database ports  
✅ **Persistent Storage** - Data survives container restarts  
✅ **Auto-restart** - Services automatically recover from failures  
✅ **Network Isolation** - Services communicate over internal Docker network  

## 📦 Prerequisites

- [Docker](https://docs.docker.com/get-docker/) (v20.10+)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2.0+)
- 4GB RAM minimum (8GB recommended)
- 10GB free disk space

### Optional Tools

- [Trivy](https://github.com/aquasecurity/trivy) - For security scanning
- [Make](https://www.gnu.org/software/make/) - For using Makefile commands

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/microservices-demo.git
cd microservices-demo
```

### 2. Start the application

```bash
docker compose up -d
```

### 3. Access the application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **Health Check**: http://localhost:5000/api/health

### 4. Test the application

Open http://localhost:3000 in your browser and click the test buttons:
- **Test Backend** - Verifies backend is running
- **Check Health** - Tests database connectivity
- **Get Database Data** - Retrieves data from PostgreSQL

### 5. Stop the application

```bash
docker compose down
```

## 📁 Project Structure

```
microservices-demo/
├── backend/                 # Backend service
│   ├── Dockerfile          # Backend container definition
│   ├── app.py              # Flask application
│   └── requirements.txt    # Python dependencies
├── web/                    # Frontend service
│   ├── Dockerfile          # Frontend container definition
│   └── index.html          # Web interface
├── docker-compose.yml      # Docker Compose configuration
├── .gitignore             # Git ignore rules
└── README.md              # This file
```

## 🐳 Services

### Frontend Service

**Technology**: Nginx + HTML/CSS/JavaScript  
**Port**: 3000 (maps to internal port 80)  
**Purpose**: Serves the user interface and handles client-side interactions

**Features**:
- Lightweight Nginx Alpine image
- Non-root user execution
- Automated health checks
- Interactive API testing interface

### Backend Service

**Technology**: Python Flask  
**Port**: 5000  
**Purpose**: REST API handling business logic and database operations

**Endpoints**:
- `GET /` - Root endpoint, returns API status
- `GET /api/health` - Health check with database connectivity test
- `GET /api/data` - Retrieves sample data from database

**Features**:
- CORS enabled for frontend communication
- PostgreSQL connection pooling
- Automated health monitoring
- Non-root user execution

### Database Service

**Technology**: PostgreSQL 15 (Alpine)  
**Port**: 5432 (internal only, not exposed to host)  
**Purpose**: Persistent data storage

**Features**:
- Named volume for data persistence
- Automated health checks using `pg_isready`
- Optimized for containerized environments
- Secure by default (no external exposure)

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the project root for custom configuration:

```env
# Database Configuration
DB_HOST=database
DB_NAME=myapp
DB_USER=postgres
DB_PASSWORD=your_secure_password

# Backend Configuration
FLASK_ENV=production
DEBUG=false

# Frontend Configuration
API_URL=http://backend:5000
```

### Port Configuration

Default ports can be changed in `docker-compose.yml`:

```yaml
services:
  frontend:
    ports:
      - "3000:80"  # Change 3000 to your preferred port
  
  backend:
    ports:
      - "5000:5000"  # Change 5000 to your preferred port
```

### Volume Management

**List volumes**:
```bash
docker volume ls
```

**Inspect database volume**:
```bash
docker volume inspect microservices-demo_postgres_data
```

**Backup database**:
```bash
docker compose exec database pg_dump -U postgres myapp > backup.sql
```

**Restore database**:
```bash
docker compose exec -T database psql -U postgres myapp < backup.sql
```

## 🛠️ Development

### View Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f database
```

### Rebuild After Code Changes

```bash
# Rebuild and restart
docker compose up -d --build

# Rebuild specific service
docker compose up -d --build backend
```

### Access Container Shell

```bash
# Backend container
docker compose exec backend bash

# Database container
docker compose exec database psql -U postgres
```

### Check Service Status

```bash
# List running containers
docker compose ps

# Check container health
docker compose ps --format "table {{.Name}}\t{{.Status}}"
```

### Development Mode

For development with hot-reload, mount source code as volumes:

```yaml
services:
  backend:
    volumes:
      - ./backend:/app  # Mount source code
    environment:
      - FLASK_ENV=development
      - DEBUG=true
```

## 🔒 Security

This project implements several security best practices:

### ✅ Implemented Security Measures

1. **Non-root Users** - All containers run as non-privileged users
2. **No Exposed Database** - PostgreSQL is not accessible from host
3. **Health Checks** - Automated monitoring of service health
4. **Specific Image Tags** - No `latest` tags used
5. **Minimal Images** - Alpine-based images for smaller attack surface
6. **Network Isolation** - Services communicate over internal Docker network

### 🔍 Security Scanning

Scan for vulnerabilities using Trivy:

```bash
# Scan Dockerfiles
trivy config .

# Scan built images
docker compose build
trivy image microservices-demo-backend
trivy image microservices-demo-frontend

# Scan for HIGH and CRITICAL only
trivy image --severity HIGH,CRITICAL microservices-demo-backend
```

### 🔐 Production Recommendations

For production deployments:

1. **Use secrets management** instead of environment variables
2. **Enable TLS/SSL** with proper certificates
3. **Set resource limits** to prevent resource exhaustion
4. **Use read-only filesystems** where possible
5. **Implement rate limiting** on API endpoints
6. **Regular security updates** of base images
7. **Monitor and log** all services

Example production configuration:

```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          memory: 512M
    restart: unless-stopped
    read_only: true
    security_opt:
      - no-new-privileges:true
```

## 🐛 Troubleshooting

### Common Issues

#### Services won't start

```bash
# Check logs for errors
docker compose logs

# Rebuild from scratch
docker compose down -v
docker compose up -d --build
```

#### Port already in use

```bash
# Find what's using the port
netstat -ano | findstr :5000  # Windows
lsof -i :5000                 # Mac/Linux

# Change port in docker-compose.yml or stop the conflicting process
```

#### Database connection errors

```bash
# Check database is healthy
docker compose ps

# View database logs
docker compose logs database

# Restart database
docker compose restart database
```

#### Frontend can't reach backend

```bash
# Test connectivity
docker compose exec frontend ping backend

# Check network
docker network inspect microservices-demo_default

# Verify CORS is enabled in backend
docker compose logs backend | grep -i cors
```

#### Changes not reflected

```bash
# Rebuild with no cache
docker compose build --no-cache
docker compose up -d
```

### Health Check Failed

If health checks are failing:

```bash
# Check health status
docker compose ps

# Inspect specific container
docker inspect <container_name> | grep -A 10 Health

# Test health check manually
docker compose exec backend curl -f http://localhost:5000/
```

### Clean Up Everything

```bash
# Stop and remove containers, networks
docker compose down

# Also remove volumes (⚠️ DATA LOSS)
docker compose down -v

# Remove all images too
docker compose down --rmi all -v

# Full Docker cleanup
docker system prune -a --volumes
```

## 📊 Monitoring

### View Resource Usage

```bash
# Real-time stats
docker stats

# Check specific container
docker stats microservices-demo-backend-1
```

### Check Network

```bash
# List networks
docker network ls

# Inspect network
docker network inspect microservices-demo_default
```

## 🧪 Testing

### Manual Testing

1. Open http://localhost:3000
2. Click each test button
3. Verify responses display correctly

### API Testing

```bash
# Test backend directly
curl http://localhost:5000/
curl http://localhost:5000/api/health
curl http://localhost:5000/api/data

# Test from within network
docker compose exec frontend curl http://backend:5000/
```

### Database Testing

```bash
# Connect to database
docker compose exec database psql -U postgres

# Run queries
\l                           # List databases
\c myapp                     # Connect to myapp database
SELECT version();            # Check PostgreSQL version
\q                           # Quit
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow existing code style
- Add comments for complex logic
- Update documentation for new features
- Test changes locally before submitting PR
- Run security scans before committing

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Docker and Docker Compose teams
- Flask framework
- PostgreSQL community
- Nginx project

## 📧 Support

For issues and questions:
- Open an issue on GitHub
- Check existing issues for solutions
- Review troubleshooting section

## 🗺️ Roadmap

- [ ] Add Redis caching layer
- [ ] Implement CI/CD pipeline
- [ ] Add automated testing
- [ ] Create Kubernetes manifests
- [ ] Add monitoring with Prometheus/Grafana
- [ ] Implement authentication system
- [ ] Add API documentation (Swagger/OpenAPI)

---

**Built with ❤️ using Docker Compose**

Star ⭐ this repository if you find it helpful!
