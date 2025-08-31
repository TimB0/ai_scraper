# Scalable Web Scraping API

A containerized web scraping solution built with Python, Playwright, and FastAPI for efficient data extraction at scale.

## 🏗️ System Architecture

The system consists of three main components that work together to provide a scalable scraping solution:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   FastAPI       │    │   Scraper       │    │   Database      │
│   Server        │────│   Worker        │────│   Layer         │
│                 │    │                 │    │                 │
│ • REST API      │    │ • Python +      │    │ • PostgreSQL    │
│ • Job Queue     │    │   Playwright    │    │ • Redis Cache   │
│ • Cache Results │    │ • Scheduled     │    │ • Persistent    │
│                 │    │ • Containerized │    │   Storage       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🧩 Components

### 1. FastAPI Server
**Purpose**: REST API interface for the scraping system
- **Functionality**:
  - Accepts scraping requests via HTTP endpoints
  - Manages job queue and task scheduling
  - Returns cached results when available
  - Provides job status and result retrieval
- **Container**: Separate Docker container
- **Port**: 8000 (configurable)

### 2. Scraper Worker (Python + Playwright)
**Purpose**: Core scraping engine that performs the actual data extraction
- **Functionality**:
  - Executes web scraping tasks using Playwright
  - Handles JavaScript-heavy websites
  - Runs on schedule or processes queue items
  - Stores results in database
- **Container**: Separate Docker container for isolation
- **Scaling**: Can run multiple worker instances

### 3. Database Layer
**Purpose**: Data persistence and caching
- **PostgreSQL**: 
  - Persistent storage for scraping results
  - Job history and metadata
  - User management and API keys
- **Redis**:
  - Temporary caching of recent results
  - Task queue management
  - Session storage

## 🚀 Getting Started

### Prerequisites
- Docker & Docker Compose
- Git

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_scraper
   ```

2. **Environment Configuration**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Start with Docker Compose**
   ```bash
   docker-compose up -d
   ```

4. **Verify Services**
   ```bash
   # Check API health
   curl http://localhost:8000/health
   
   # Check all containers
   docker-compose ps
   ```

## 🔧 Configuration

### Environment Variables
```env
# API Configuration
API_HOST=0.0.0.0
API_PORT=8000
API_WORKERS=4

# Database
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=scraper_db
POSTGRES_USER=scraper
POSTGRES_PASSWORD=your_password

# Redis
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_DB=0

# Scraper Settings
MAX_CONCURRENT_JOBS=5
DEFAULT_TIMEOUT=30
RETRY_ATTEMPTS=3
CACHE_TTL=3600
```

## 🐳 Docker Setup

### Development (docker-compose.yml)
```yaml
version: '3.8'
services:
  api:
    build: ./api
    ports:
      - "8000:8000"
    depends_on:
      - postgres
      - redis
  
  worker:
    build: ./worker
    depends_on:
      - postgres
      - redis
    scale: 3
  
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: scraper_db
  
  redis:
    image: redis:7-alpine
```

## 📡 API Endpoints

### Core Endpoints
```
POST   /api/v1/scrape          # Submit new scraping job
GET    /api/v1/jobs/{job_id}   # Get job status
GET    /api/v1/results/{job_id} # Get scraping results
DELETE /api/v1/jobs/{job_id}   # Cancel job
GET    /api/v1/health          # Health check
```

### Example Usage
```bash
# Submit a scraping job
curl -X POST "http://localhost:8000/api/v1/scrape" \
     -H "Content-Type: application/json" \
     -d '{
       "url": "https://example.com",
       "selectors": {
         "title": "h1",
         "price": ".price"
       },
       "options": {
         "wait_for": "networkidle",
         "cache": true
       }
     }'

# Check job status
curl "http://localhost:8000/api/v1/jobs/abc123"

# Get results
curl "http://localhost:8000/api/v1/results/abc123"
```

## 🎯 Deployment

### Linode VPS Deployment

#### Server Requirements
- **Minimum**: 2 CPU cores, 4GB RAM
- **Recommended**: 4 CPU cores, 8GB RAM
- **Storage**: 50GB+ SSD

#### Deployment Steps

1. **Server Setup**
   ```bash
   # Update system
   sudo apt update && sudo apt upgrade -y
   
   # Install Docker
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker $USER
   
   # Install Docker Compose
   sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   ```

2. **Deploy Application**
   ```bash
   # Clone repository
   git clone <repository-url>
   cd ai_scraper
   
   # Set production environment
   cp .env.production .env
   
   # Deploy
   docker-compose -f docker-compose.prod.yml up -d
   ```

3. **Configure Reverse Proxy (Nginx)**
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:8000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

## 📊 Monitoring & Maintenance

### Health Monitoring
- API health endpoint: `/health`
- Worker status via Celery inspect
- Database connection monitoring
- Redis connectivity checks

### Logs
```bash
# View API logs
docker-compose logs -f api

# View worker logs
docker-compose logs -f worker

# View all logs
docker-compose logs -f
```

### Scaling Workers
```bash
# Scale workers up
docker-compose up -d --scale worker=5

# Scale workers down
docker-compose up -d --scale worker=2
```

## 🔐 Security Considerations

### API Security
- Rate limiting on API endpoints
- API key authentication
- Input validation and sanitization
- CORS configuration

### Scraping Ethics
- Respect robots.txt
- Implement reasonable delays
- Monitor resource usage
- Follow website terms of service

## 🧪 Testing

```bash
# Run unit tests
docker-compose run --rm api pytest tests/unit/

# Run integration tests
docker-compose run --rm api pytest tests/integration/

# Load testing
docker-compose run --rm api pytest tests/load/
```

## 📋 Development Roadmap

### Phase 1: Core Implementation
- [ ] Basic FastAPI server setup
- [ ] Playwright scraper worker
- [ ] PostgreSQL integration
- [ ] Redis caching
- [ ] Docker containerization

### Phase 2: Enhanced Features
- [ ] Job scheduling system
- [ ] Advanced anti-detection
- [ ] Proxy rotation
- [ ] Data export formats
- [ ] Monitoring dashboard

### Phase 3: Production Ready
- [ ] Authentication system
- [ ] Rate limiting
- [ ] Horizontal scaling
- [ ] Production deployment
- [ ] Documentation

## 🛠️ Development Commands

```bash
# Local development
make dev-setup     # Setup development environment
make dev-start     # Start development servers
make dev-test      # Run tests
make dev-lint      # Run linting

# Production
make prod-build    # Build production images
make prod-deploy   # Deploy to production
make prod-logs     # View production logs
```

## 📖 Additional Resources

- [Playwright Documentation](https://playwright.dev/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Celery Documentation](https://docs.celeryproject.org/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Status**: 🚧 In Development

This project is currently under active development. Features and documentation may change as the system evolves.
