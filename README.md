# Java Test Coverage Fusion System

[![Java](https://img.shields.io/badge/Java-11+-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7+-green.svg)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18+-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9+-blue.svg)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A comprehensive **test coverage fusion system** that integrates coverage data from multiple testing types (Unit, Integration, UI, Manual, API) into a unified dashboard, providing QA teams with intelligent insights for data-driven testing decisions.

## 🎯 Business Value

- **Unified Coverage View**: Consolidate all test types into a single, comprehensive coverage report
- **Quality Gate Control**: Set coverage thresholds and receive automated alerts
- **Resource Optimization**: Identify testing gaps and optimize test resource allocation
- **Incremental Analysis**: Focus on new and modified code coverage
- **Real-time Collaboration**: Enable team-wide visibility and decision making

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        A[React + TypeScript] --> B[Ant Design UI]
        A --> C[Real-time Visualization]
    end
    
    subgraph "API Gateway"
        D[Spring Cloud Gateway] --> E[Load Balancer]
        D --> F[Authentication]
    end
    
    subgraph "Microservices"
        G[Core Service<br/>Coverage Fusion] --> H[File Service<br/>JaCoCo Processing]
        G --> I[Git Service<br/>Version Control]
        H --> J[Java Agent<br/>Runtime Instrumentation]
    end
    
    subgraph "Data Layer"
        K[MySQL<br/>Metadata] --> L[Redis<br/>Cache]
        M[MinIO<br/>File Storage] --> N[JaCoCo Reports]
    end
    
    A --> D
    D --> G
    G --> K
    G --> M
    H --> M
    I --> K
```

## 🚀 Key Features

### Multi-Test Type Fusion
- **Smart Algorithm**: Union-based fusion strategy combining UT, IT, UI, Manual, and API test coverage
- **Conflict Resolution**: Intelligent handling of overlapping coverage from different test types
- **Weight Balancing**: Equal treatment of all test types for unbiased analysis

### Advanced Coverage Analysis
- **Incremental Coverage**: Compare against master branch to focus on new/modified code
- **Line-level Precision**: Granular analysis down to individual code lines
- **Historical Trends**: Track coverage evolution over time

### Real-time Visualization
- **Interactive Dashboard**: Color-coded coverage indicators (Green ≥80%, Yellow 60-79%, Red <60%)
- **Multi-dimensional Views**: Project, package, class, and method level statistics
- **Test Type Filtering**: Toggle visibility of different test types

### Enterprise-Grade Performance
- **High Concurrency**: Support for 100+ simultaneous users
- **Large Scale Processing**: Handle projects with 100,000+ lines of code
- **Fast Processing**: Complete fusion analysis in under 30 seconds

## 🛠️ Technology Stack

### Backend
- **Framework**: Spring Boot 2.7+ with Spring Cloud
- **Architecture**: Microservices with API Gateway
- **Database**: MySQL 8.0 + Redis
- **File Storage**: MinIO (S3-compatible)
- **Instrumentation**: Java Agent for runtime coverage collection
- **Build Tool**: Maven

### Frontend
- **Framework**: React 18 + TypeScript
- **UI Library**: Ant Design 5.x
- **State Management**: Zustand
- **Data Fetching**: React Query
- **Build Tool**: Vite

### DevOps
- **Containerization**: Docker + Docker Compose
- **Service Discovery**: Eureka
- **Monitoring**: Prometheus + Grafana
- **CI/CD**: GitHub Actions

## 📊 Technical Highlights

### Java Agent Integration
```java
// Runtime instrumentation for coverage collection
public class CoverageAgent {
    public static void premain(String agentArgs, Instrumentation inst) {
        inst.addTransformer(new CoverageTransformer());
    }
}
```

### Smart Fusion Algorithm
```java
// Union-based fusion strategy
public CoverageReport fuseReports(List<CoverageReport> reports) {
    return reports.stream()
        .flatMap(report -> report.getPackages().stream())
        .collect(Collectors.groupingBy(PackageCoverage::getName))
        .entrySet().stream()
        .map(entry -> fusePackages(entry.getKey(), entry.getValue()))
        .collect(Collectors.toList());
}
```

### Real-time Data Processing
```typescript
// WebSocket integration for live updates
const useWebSocket = (url: string) => {
  const [isConnected, setIsConnected] = useState(false);
  const [data, setData] = useState(null);
  
  useEffect(() => {
    const ws = new WebSocket(url);
    ws.onmessage = (event) => {
      setData(JSON.parse(event.data));
    };
    return () => ws.close();
  }, [url]);
};
```

## 🚀 Quick Start

### Prerequisites
- Java 11+
- Node.js 16+
- Docker & Docker Compose
- MySQL 8.0
- Redis 6.2

### Backend Setup
```bash
# Clone the repository
git clone https://github.com/clampist/java-cov-fusion.git
cd java-cov-fusion/backend

# Start services with Docker
docker-compose up -d

# Verify services
curl http://localhost:8080/actuator/health
```

### Frontend Setup
```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev

# Open browser
open http://localhost:3000
```

### Upload Coverage Data
```bash
# Upload JaCoCo report
curl -X POST http://localhost:8080/api/v1/coverage/upload \
  -F "file=@jacoco-report.xml" \
  -F "projectId=my-project" \
  -F "commitHash=abc123" \
  -F "testType=UT"
```

## 📈 Performance Metrics

| Metric | Value |
|--------|-------|
| Concurrent Users | 100+ |
| File Size Limit | 500MB |
| Processing Time | <30s for 100K+ lines |
| API Response Time | <2s |
| System Availability | 99.5%+ |

## 🔧 Configuration

### Environment Variables
```bash
# Database
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/javacovfusion
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=password

# Redis
SPRING_REDIS_HOST=localhost
SPRING_REDIS_PORT=6379

# MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
```

### Coverage Thresholds
```yaml
coverage:
  thresholds:
    overall: 80
    incremental: 75
    critical-packages: 90
  alerts:
    email: true
    slack: true
    webhook: true
```

## 📚 API Documentation

### Core Endpoints
```http
POST /api/v1/coverage/upload          # Upload coverage data
GET  /api/v1/coverage/fusion/{commit} # Get fusion results
GET  /api/v1/coverage/incremental/{commit} # Get incremental coverage
GET  /api/v1/projects                 # List projects
POST /api/v1/projects                 # Create project
```

### WebSocket Events
```javascript
// Real-time coverage updates
ws.send({
  type: 'subscribe',
  projectId: 'my-project',
  commitHash: 'abc123'
});
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [JaCoCo](https://www.jacoco.org/) for coverage collection
- [Spring Boot](https://spring.io/projects/spring-boot) for backend framework
- [React](https://reactjs.org/) for frontend framework
- [Ant Design](https://ant.design/) for UI components

## 📞 Support

- 📧 Email: support@javacovfusion.com
- 💬 Discord: [Join our community](https://discord.gg/javacovfusion)
- 📖 Documentation: [Wiki](https://github.com/clampist/java-cov-fusion/wiki)
- 🐛 Issues: [GitHub Issues](https://github.com/clampist/java-cov-fusion/issues)

---

<div align="center">
  <strong>Built with ❤️ for the QA community</strong>
</div>
