# nestjs-monitoring-system

Monitoring application availability and dependency health is critical in distributed environments like Kubernetes clusters. This project provides robust health checking and metrics collection to ensure service reliability and user experience.

**Project Structure**
```
apps/               - Backend and frontend applications
libs/api-interfaces - Shared interfaces and types
data/grafana/       - Grafana configuration
tools/              - Development utilities
```

**Key Features**
- Health checks for service dependencies (databases, auth systems, etc.)
- Custom metrics collection with gauge support
- Prometheus integration for metrics scraping
- Grafana dashboards for visualization
- Frontend application to display monitoring data

**Getting Started**

**Local Development**
```bash
npm install
nx serve api        # Start backend (port 3333)
nx serve frontend   # Start frontend (port 4200)
```

**Access Points**
- Metrics endpoint: http://localhost:3333/api/v1/metrics
- Health checks: http://localhost:3333/api/v1/health
- Frontend: http://localhost:4200

**Docker Deployment**
```bash
docker-compose up   # Start Prometheus and Grafana containers
```

**Monitoring Stack**
- Backend: NestJS application with health checks
- Metrics: Prometheus for collection and storage
- Visualization: Grafana dashboards
- Frontend: Angular application for monitoring interface

**Use Cases**
- Kubernetes cluster monitoring
- Dependency health verification
- Service availability tracking
- Custom metrics collection and visualization

**Recent Updates**
- Added gauge support for custom metrics
- Improved frontend consumption of monitoring data
- Enhanced Grafana and Prometheus configurations
