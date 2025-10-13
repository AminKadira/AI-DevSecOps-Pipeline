# Tech Stack - AI DevSecOps Pipeline

## Vue d'Ensemble Technologique

### Stack Principal
- **Backend IA**: Python 3.11 + FastAPI
- **LLM**: Claude 3.5 Sonnet (Anthropic)
- **Vector DB**: Qdrant
- **Time-series DB**: InfluxDB 2.7
- **Cache**: Redis 7.0
- **Monitoring**: Grafana + Prometheus
- **CI/CD**: Jenkins (existant) + Shared Libraries

## Détail des Technologies

### 1. Backend IA (Python/FastAPI)

#### Python 3.11
```python
# requirements.txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
httpx==0.25.2
anthropic==0.7.8
qdrant-client==1.7.0
influxdb-client==1.38.0
redis==5.0.1
python-multipart==0.0.6
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
```

#### FastAPI Configuration
```python
# main.py
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

app = FastAPI(
    title="AI DevSecOps Orchestrator",
    description="Orchestrateur IA pour pipeline DevSecOps",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)

# Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://jenkins.company.local"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["localhost", "*.company.local"]
)
```

### 2. Intelligence Artificielle

#### Claude 3.5 Sonnet (Anthropic)
```python
# claude_client.py
import anthropic
from typing import Dict, Any

class ClaudeClient:
    def __init__(self, api_key: str):
        self.client = anthropic.Anthropic(api_key=api_key)
        self.model = "claude-3-5-sonnet-20241022"
    
    async def analyze_security(self, prompt: str, context: Dict[str, Any]) -> Dict[str, Any]:
        response = await self.client.messages.create(
            model=self.model,
            max_tokens=4000,
            temperature=0.1,  # Faible pour cohérence
            messages=[{
                "role": "user",
                "content": f"{prompt}\n\nContexte: {context}"
            }]
        )
        return self._parse_response(response.content[0].text)
    
    def _parse_response(self, text: str) -> Dict[str, Any]:
        # Parsing JSON response avec validation
        pass
```

#### Prompts Système Optimisés
```python
# prompts.py
SECURITY_ANALYST_PROMPT = """
Tu es un expert en sécurité applicative avec 15 ans d'expérience.
Analyse les vulnérabilités détectées dans le contexte de l'application SPF Invoice Service.

CONTEXTE APPLICATION:
- Framework: .NET 8.0
- Architecture: Microservices on-premise
- Données: Informations financières sensibles
- Environnement: Production critique

STANDARDS APPLIQUÉS:
- OWASP Top 10 2021
- ISO 27001
- RGPD compliance
- NIST Cybersecurity Framework

CLASSIFICATION REQUISE:
- REAL_THREAT: Vulnérabilité exploitable dans notre contexte
- FALSE_POSITIVE: Vulnérabilité non applicable
- NEEDS_REVIEW: Nécessite analyse humaine approfondie

FORMAT DE RÉPONSE (JSON):
{
    "classification": "REAL_THREAT|FALSE_POSITIVE|NEEDS_REVIEW",
    "confidence_score": 0.0-1.0,
    "risk_level": "LOW|MEDIUM|HIGH|CRITICAL",
    "reasoning": "Explication détaillée",
    "recommended_action": "Action recommandée",
    "estimated_fix_time": "Temps estimé en heures",
    "business_impact": "Impact métier"
}
"""

QUALITY_GUARDIAN_PROMPT = """
Tu es un expert en qualité de code spécialisé dans l'analyse SonarQube.
Analyse les métriques de qualité et propose des améliorations prioritaires.

CONTEXTE:
- Application: SPF Invoice Service (.NET 8.0)
- Équipe: 8 développeurs
- Cycle de release: 2 semaines
- Standards: Clean Code, SOLID principles

MÉTRIQUES ANALYSÉES:
- Code smells (Blocker, Critical, Major, Minor)
- Security hotspots
- Technical debt ratio
- Code coverage
- Duplicated lines

FORMAT DE RÉPONSE (JSON):
{
    "quality_score": 0.0-10.0,
    "priority_issues": ["Liste des problèmes prioritaires"],
    "recommendations": ["Recommandations d'amélioration"],
    "estimated_effort": "Effort estimé en story points",
    "business_value": "Valeur métier de l'amélioration"
}
"""
```

### 3. Bases de Données

#### Qdrant (Vector Database)
```python
# qdrant_client.py
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct
import numpy as np

class QdrantManager:
    def __init__(self, host: str = "localhost", port: int = 6333):
        self.client = QdrantClient(host=host, port=port)
        self.collections = {
            "cve_embeddings": "cve_embeddings",
            "code_patterns": "code_patterns",
            "security_rules": "security_rules",
            "quality_metrics": "quality_metrics"
        }
    
    async def create_collections(self):
        for collection_name in self.collections.values():
            self.client.create_collection(
                collection_name=collection_name,
                vectors_config=VectorParams(
                    size=1536,  # Claude embedding size
                    distance=Distance.COSINE
                )
            )
    
    async def store_cve_embedding(self, cve_id: str, embedding: list, metadata: dict):
        point = PointStruct(
            id=cve_id,
            vector=embedding,
            payload=metadata
        )
        self.client.upsert(
            collection_name=self.collections["cve_embeddings"],
            points=[point]
        )
    
    async def search_similar_cves(self, query_embedding: list, limit: int = 5):
        results = self.client.search(
            collection_name=self.collections["cve_embeddings"],
            query_vector=query_embedding,
            limit=limit,
            score_threshold=0.7
        )
        return results
```

#### InfluxDB 2.7 (Time-series)
```python
# influxdb_client.py
from influxdb_client import InfluxDBClient, Point
from influxdb_client.client.write_api import SYNCHRONOUS
import datetime

class InfluxDBManager:
    def __init__(self, url: str, token: str, org: str, bucket: str):
        self.client = InfluxDBClient(url=url, token=token, org=org)
        self.write_api = self.client.write_api(write_options=SYNCHRONOUS)
        self.query_api = self.client.query_api()
        self.bucket = bucket
    
    async def write_build_metrics(self, build_data: dict):
        point = Point("build_metrics") \
            .tag("project", build_data["project"]) \
            .tag("branch", build_data["branch"]) \
            .tag("status", build_data["status"]) \
            .field("duration", build_data["duration"]) \
            .field("security_issues", build_data["security_issues"]) \
            .field("quality_score", build_data["quality_score"]) \
            .time(datetime.datetime.utcnow())
        
        self.write_api.write(bucket=self.bucket, record=point)
    
    async def write_ai_metrics(self, ai_data: dict):
        point = Point("ai_metrics") \
            .tag("agent", ai_data["agent"]) \
            .tag("model", ai_data["model"]) \
            .field("response_time", ai_data["response_time"]) \
            .field("confidence_score", ai_data["confidence_score"]) \
            .field("cost", ai_data["cost"]) \
            .time(datetime.datetime.utcnow())
        
        self.write_api.write(bucket=self.bucket, record=point)
```

### 4. Cache et Performance

#### Redis Configuration
```python
# redis_client.py
import redis.asyncio as redis
import json
from typing import Optional, Any

class RedisCache:
    def __init__(self, host: str = "localhost", port: int = 6379, db: int = 0):
        self.redis = redis.Redis(host=host, port=port, db=db, decode_responses=True)
    
    async def get(self, key: str) -> Optional[Any]:
        value = await self.redis.get(key)
        if value:
            return json.loads(value)
        return None
    
    async def set(self, key: str, value: Any, expire: int = 3600):
        await self.redis.set(key, json.dumps(value), ex=expire)
    
    async def delete(self, key: str):
        await self.redis.delete(key)
    
    async def get_or_set(self, key: str, func, expire: int = 3600):
        value = await self.get(key)
        if value is None:
            value = await func()
            await self.set(key, value, expire)
        return value
```

### 5. Monitoring et Observabilité

#### Prometheus Metrics
```python
# metrics.py
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Métriques personnalisées
ai_requests_total = Counter('ai_requests_total', 'Total AI requests', ['agent', 'status'])
ai_response_time = Histogram('ai_response_time_seconds', 'AI response time', ['agent'])
ai_confidence_score = Histogram('ai_confidence_score', 'AI confidence score', ['agent'])
active_agents = Gauge('active_agents', 'Number of active AI agents')

class MetricsCollector:
    def __init__(self, port: int = 8001):
        start_http_server(port)
    
    def record_ai_request(self, agent: str, status: str):
        ai_requests_total.labels(agent=agent, status=status).inc()
    
    def record_response_time(self, agent: str, duration: float):
        ai_response_time.labels(agent=agent).observe(duration)
    
    def record_confidence_score(self, agent: str, score: float):
        ai_confidence_score.labels(agent=agent).observe(score)
```

#### Grafana Dashboards
```json
{
  "dashboard": {
    "title": "AI DevSecOps Pipeline",
    "panels": [
      {
        "title": "AI Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, ai_response_time_seconds_bucket)",
            "legendFormat": "95th percentile"
          }
        ]
      },
      {
        "title": "AI Confidence Score",
        "type": "graph",
        "targets": [
          {
            "expr": "avg(ai_confidence_score)",
            "legendFormat": "Average confidence"
          }
        ]
      }
    ]
  }
}
```

### 6. Sécurité et Authentification

#### JWT Authentication
```python
# auth.py
from jose import JWTError, jwt
from passlib.context import CryptContext
from datetime import datetime, timedelta
from typing import Optional

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

class AuthManager:
    def verify_password(self, plain_password: str, hashed_password: str) -> bool:
        return pwd_context.verify(plain_password, hashed_password)
    
    def get_password_hash(self, password: str) -> str:
        return pwd_context.hash(password)
    
    def create_access_token(self, data: dict, expires_delta: Optional[timedelta] = None):
        to_encode = data.copy()
        if expires_delta:
            expire = datetime.utcnow() + expires_delta
        else:
            expire = datetime.utcnow() + timedelta(minutes=15)
        to_encode.update({"exp": expire})
        encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
        return encoded_jwt
```

#### Data Anonymization
```python
# anonymizer.py
import re
from typing import Dict, Any

class DataAnonymizer:
    def __init__(self):
        self.patterns = {
            'password': r'password\s*=\s*["\'][^"\']+["\']',
            'api_key': r'api[_-]?key\s*=\s*["\'][^"\']+["\']',
            'connection_string': r'connection[_-]?string\s*=\s*["\'][^"\']+["\']',
            'secret': r'secret\s*=\s*["\'][^"\']+["\']',
            'token': r'token\s*=\s*["\'][^"\']+["\']',
            'email': r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
            'ip_address': r'\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b',
            'credit_card': r'\b(?:\d{4}[-\s]?){3}\d{4}\b'
        }
    
    def anonymize_text(self, text: str) -> str:
        anonymized_text = text
        
        for pattern_name, pattern in self.patterns.items():
            anonymized_text = re.sub(
                pattern, 
                f"[{pattern_name.upper()}_REDACTED]", 
                anonymized_text, 
                flags=re.IGNORECASE
            )
        
        return anonymized_text
    
    def anonymize_dict(self, data: Dict[str, Any]) -> Dict[str, Any]:
        anonymized_data = {}
        
        for key, value in data.items():
            if isinstance(value, str):
                anonymized_data[key] = self.anonymize_text(value)
            elif isinstance(value, dict):
                anonymized_data[key] = self.anonymize_dict(value)
            elif isinstance(value, list):
                anonymized_data[key] = [
                    self.anonymize_text(item) if isinstance(item, str) else item
                    for item in value
                ]
            else:
                anonymized_data[key] = value
        
        return anonymized_data
```

### 7. Configuration et Environnement

#### Environment Configuration
```python
# config.py
from pydantic import BaseSettings
from typing import Optional

class Settings(BaseSettings):
    # API Configuration
    api_title: str = "AI DevSecOps Orchestrator"
    api_version: str = "1.0.0"
    debug: bool = False
    
    # Database Configuration
    qdrant_host: str = "localhost"
    qdrant_port: int = 6333
    influx_url: str = "http://localhost:8086"
    influx_token: str = ""
    influx_org: str = "devsecops"
    influx_bucket: str = "metrics"
    
    # Redis Configuration
    redis_host: str = "localhost"
    redis_port: int = 6379
    redis_db: int = 0
    
    # AI Configuration
    claude_api_key: str = ""
    claude_model: str = "claude-3-5-sonnet-20241022"
    max_tokens: int = 4000
    temperature: float = 0.1
    
    # Security Configuration
    secret_key: str = "your-secret-key"
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30
    
    # Monitoring Configuration
    prometheus_port: int = 8001
    log_level: str = "INFO"
    
    class Config:
        env_file = ".env"
        case_sensitive = False

settings = Settings()
```

### 8. Tests et Qualité

#### Pytest Configuration
```python
# conftest.py
import pytest
import asyncio
from httpx import AsyncClient
from main import app

@pytest.fixture(scope="session")
def event_loop():
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()

@pytest.fixture
async def client():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        yield ac

@pytest.fixture
def mock_claude_response():
    return {
        "classification": "REAL_THREAT",
        "confidence_score": 0.95,
        "risk_level": "HIGH",
        "reasoning": "Vulnérabilité exploitable",
        "recommended_action": "Mise à jour immédiate",
        "estimated_fix_time": "4",
        "business_impact": "Exposition données sensibles"
    }
```

#### Test Examples
```python
# test_security_agent.py
import pytest
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_security_analysis(client, mock_claude_response):
    with patch('agents.security_agent.ClaudeClient.analyze_security') as mock_analyze:
        mock_analyze.return_value = mock_claude_response
        
        response = await client.post(
            "/api/v1/security/analyze",
            json={
                "cve_id": "CVE-2024-1234",
                "cvss_score": 9.8,
                "affected_components": ["System.Text.Json"],
                "code_context": "JSON parsing in invoice service"
            }
        )
        
        assert response.status_code == 200
        assert response.json()["classification"] == "REAL_THREAT"
        assert response.json()["confidence_score"] == 0.95
```

### 9. Déploiement et DevOps

#### Docker Configuration
```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd --create-home --shell /bin/bash app
USER app

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Run application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### Kubernetes Deployment
```yaml
# k8s-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-orchestrator
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ai-orchestrator
  template:
    metadata:
      labels:
        app: ai-orchestrator
    spec:
      containers:
      - name: ai-orchestrator
        image: ai-orchestrator:latest
        ports:
        - containerPort: 8000
        env:
        - name: QDRANT_HOST
          value: "qdrant-service"
        - name: INFLUX_URL
          value: "http://influxdb-service:8086"
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
```

### 10. Performance et Optimisation

#### Async/Await Patterns
```python
# async_patterns.py
import asyncio
from typing import List, Dict, Any
from concurrent.futures import ThreadPoolExecutor

class AsyncProcessor:
    def __init__(self, max_workers: int = 10):
        self.executor = ThreadPoolExecutor(max_workers=max_workers)
    
    async def process_batch(self, items: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        tasks = [self.process_item(item) for item in items]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        return [r for r in results if not isinstance(r, Exception)]
    
    async def process_item(self, item: Dict[str, Any]) -> Dict[str, Any]:
        # Process individual item asynchronously
        await asyncio.sleep(0.1)  # Simulate processing
        return {"processed": True, "item": item}
```

#### Connection Pooling
```python
# connection_pool.py
import httpx
from typing import Optional

class HTTPClientPool:
    def __init__(self, base_url: str, timeout: float = 30.0):
        self.base_url = base_url
        self.timeout = timeout
        self._client: Optional[httpx.AsyncClient] = None
    
    async def get_client(self) -> httpx.AsyncClient:
        if self._client is None:
            self._client = httpx.AsyncClient(
                base_url=self.base_url,
                timeout=self.timeout,
                limits=httpx.Limits(max_keepalive_connections=20, max_connections=100)
            )
        return self._client
    
    async def close(self):
        if self._client:
            await self._client.aclose()
            self._client = None
```

Cette stack technologique complète fournit une base solide pour votre pipeline AI DevSecOps, avec toutes les technologies nécessaires pour l'analyse IA, le stockage des données, le monitoring et la sécurité.
