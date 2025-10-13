# Architecture Technique - AI DevSecOps Pipeline

## Vue d'Ensemble Système

### Architecture C4 - Niveau 1 (Contexte)
```
┌─────────────────────────────────────────────────────────────┐
│                    AI DevSecOps Pipeline                    │
│                                                             │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────┐   │
│  │   Jenkins   │───▶│ AI Orchestrator │───▶│   Agents IA  │   │
│  │  Pipeline   │    │   (FastAPI)   │    │  (Claude)   │   │
│  └─────────────┘    └──────────────┘    └─────────────┘   │
│         │                    │                    │        │
│         ▼                    ▼                    ▼        │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────┐   │
│  │ SonarQube   │    │ Vector DB    │    │ Time-series │   │
│  │ GitLeaks    │    │ (Qdrant)     │    │ DB (Influx) │   │
│  │ OWASP DC    │    └──────────────┘    └─────────────┘   │
│  └─────────────┘                                         │
└─────────────────────────────────────────────────────────────┘
```

## Architecture Détaillée

### 1. Composants Principaux

#### Jenkins Pipeline (Existant)
- **Rôle** : Orchestrateur CI/CD principal
- **Plateforme** : Windows Server 2019
- **Intégrations** :
  - SonarQube SAST
  - OWASP Dependency Check
  - GitLeaks secret detection
  - Tests Playwright

#### AI Orchestrator (Nouveau)
- **Technologie** : FastAPI + Python 3.11
- **Rôle** : Point d'entrée unique pour toutes les analyses IA
- **Fonctionnalités** :
  - Routage des requêtes vers agents spécialisés
  - Cache intelligent des réponses
  - Monitoring et métriques
  - Anonymisation des données

#### Agents IA Spécialisés
- **Security Analyst Agent** : Analyse CVEs et vulnérabilités
- **Quality Guardian Agent** : Analyse qualité code SonarQube
- **Deployment Optimizer Agent** : Optimisation performances
- **Test Analyst Agent** : Analyse résultats tests

### 2. Flux de Données

#### Flux Principal (Build → IA → Action)
```
1. Jenkins Build Trigger
   ↓
2. Outils Sécurité (SonarQube, OWASP, GitLeaks)
   ↓
3. AI Orchestrator (collecte + anonymisation)
   ↓
4. Agent IA Spécialisé (analyse + classification)
   ↓
5. Action Automatique (PR, Ticket, Suppression)
   ↓
6. Audit Trail (logging + métriques)
```

#### Flux de Cache
```
Requête IA → Cache Check → Si Hit: Retour immédiat
                    ↓
               Si Miss: LLM API → Cache Store → Retour
```

### 3. Architecture Infrastructure

#### Topologie Réseau
```
┌─────────────────────────────────────────────────────────────┐
│                    VM Ubuntu 22.04                         │
│                   (8 cores, 32GB RAM)                      │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ AI          │  │ Vector DB   │  │ Time-series │        │
│  │ Orchestrator│  │ (Qdrant)    │  │ DB (Influx) │        │
│  │ :8000       │  │ :6333       │  │ :8086       │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Jenkins     │  │ SonarQube   │  │ Monitoring  │        │
│  │ Agent       │  │ :9000       │  │ (Grafana)   │        │
│  │ (Docker)    │  │             │  │ :3000       │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

#### Configuration Docker
```yaml
# docker-compose.yml
version: '3.8'
services:
  ai-orchestrator:
    build: ./ai-orchestrator
    ports:
      - "8000:8000"
    environment:
      - QDRANT_URL=http://qdrant:6333
      - INFLUX_URL=http://influxdb:8086
      - CLAUDE_API_KEY=${CLAUDE_API_KEY}
    
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage
    
  influxdb:
    image: influxdb:2.7
    ports:
      - "8086:8086"
    environment:
      - INFLUXDB_DB=devsecops_metrics
    volumes:
      - influx_data:/var/lib/influxdb2
```

### 4. Intégration Jenkins

#### Shared Library Structure
```
jenkins-shared-library/
├── src/
│   └── com/
│       └── company/
│           └── devsecops/
│               ├── AISecurityAnalysis.groovy
│               ├── AIQualityAnalysis.groovy
│               └── AIOrchestratorClient.groovy
└── vars/
    ├── aiSecurityAnalysis.groovy
    ├── aiQualityAnalysis.groovy
    └── aiDeploymentOptimization.groovy
```

#### Jenkinsfile Integration
```groovy
@Library('ai-devsecops-shared-library') _

pipeline {
    agent any
    
    stages {
        stage('Security Analysis') {
            steps {
                script {
                    // Analyse IA des vulnérabilités
                    def securityResult = aiSecurityAnalysis([
                        sonarResults: readSonarResults(),
                        dependencyCheck: readDependencyCheck(),
                        gitLeaksResults: readGitLeaks()
                    ])
                    
                    // Actions automatiques selon classification
                    if (securityResult.classification == 'REAL_THREAT') {
                        createSecurityTicket(securityResult)
                    } else if (securityResult.classification == 'FALSE_POSITIVE') {
                        suppressFalsePositive(securityResult)
                    }
                }
            }
        }
        
        stage('Quality Analysis') {
            steps {
                script {
                    def qualityResult = aiQualityAnalysis([
                        sonarMetrics: readSonarMetrics(),
                        codeCoverage: readCoverageReport()
                    ])
                    
                    if (qualityResult.needsImprovement) {
                        createQualityPR(qualityResult.recommendations)
                    }
                }
            }
        }
    }
    
    post {
        always {
            // Envoi métriques vers InfluxDB
            sendMetricsToInflux([
                buildDuration: currentBuild.duration,
                securityIssues: securityResult?.issuesCount ?: 0,
                qualityScore: qualityResult?.score ?: 0
            ])
        }
    }
}
```

### 5. Architecture des Agents IA

#### Security Analyst Agent
```python
class SecurityAnalystAgent:
    def __init__(self):
        self.system_prompt = """
        Tu es un expert en sécurité applicative spécialisé dans l'analyse de CVEs.
        Analyse les vulnérabilités détectées et classe-les selon leur criticité réelle.
        
        Contexte:
        - Application: SPF Invoice Service (.NET 8.0)
        - Environnement: On-premise, données sensibles
        - Standards: OWASP Top 10, ISO 27001
        
        Classification:
        - REAL_THREAT: Vulnérabilité exploitable dans notre contexte
        - FALSE_POSITIVE: Vulnérabilité non applicable
        - NEEDS_REVIEW: Nécessite analyse humaine
        """
    
    async def analyze_cve(self, cve_data: dict) -> dict:
        # Logique d'analyse avec Claude API
        pass
```

#### Quality Guardian Agent
```python
class QualityGuardianAgent:
    def __init__(self):
        self.system_prompt = """
        Tu es un expert en qualité de code spécialisé dans l'analyse SonarQube.
        Analyse les métriques de qualité et propose des améliorations.
        
        Focus:
        - Code smells critiques
        - Technical debt
        - Security hotspots
        - Performance issues
        """
    
    async def analyze_quality(self, sonar_data: dict) -> dict:
        # Analyse qualité avec recommandations
        pass
```

### 6. Gestion des Données

#### Vector Database (Qdrant)
- **Collections** :
  - `cve_embeddings`: Embeddings des CVEs historiques
  - `code_patterns`: Patterns de code problématiques
  - `security_rules`: Règles de sécurité OWASP
  - `quality_metrics`: Métriques qualité historiques

#### Time-series Database (InfluxDB)
- **Buckets** :
  - `build_metrics`: Durée builds, succès/échecs
  - `security_metrics`: Nombre vulnérabilités par type
  - `quality_metrics`: Scores SonarQube, technical debt
  - `ai_metrics`: Temps réponse IA, coûts API

### 7. Monitoring et Observabilité

#### Métriques Clés
```python
# Métriques système
- CPU usage AI Orchestrator
- Memory usage par agent
- Disk usage Vector DB
- Network latency Jenkins → IA

# Métriques métier
- Temps analyse IA (p95 < 10s)
- Précision classification (>85%)
- Coût LLM par mois (<100€)
- Taux cache hit (>60%)
```

#### Dashboards Grafana
- **Overview**: Santé système global
- **Security**: Métriques sécurité par agent
- **Quality**: Évolution qualité code
- **Performance**: Temps réponse et coûts

### 8. Sécurité et Compliance

#### Anonymisation des Données
```python
class DataAnonymizer:
    def anonymize_code(self, code: str) -> str:
        # Suppression données sensibles
        patterns = [
            r'password\s*=\s*["\'][^"\']+["\']',
            r'api_key\s*=\s*["\'][^"\']+["\']',
            r'connection_string\s*=\s*["\'][^"\']+["\']'
        ]
        # Remplacement par placeholders
        pass
```

#### Audit Trail
```python
class AuditLogger:
    def log_ai_decision(self, decision: dict):
        # Logging complet pour compliance
        audit_entry = {
            "timestamp": datetime.utcnow(),
            "agent": decision["agent"],
            "input_hash": hashlib.sha256(decision["input"]),
            "output": decision["output"],
            "confidence": decision["confidence"],
            "user": decision["user"]
        }
        # Envoi vers système audit
```

### 9. Points d'Intégration

#### API Endpoints
```python
# FastAPI Routes
@app.post("/api/v1/security/analyze")
async def analyze_security(request: SecurityAnalysisRequest):
    # Analyse sécurité complète
    pass

@app.post("/api/v1/quality/analyze")
async def analyze_quality(request: QualityAnalysisRequest):
    # Analyse qualité code
    pass

@app.get("/api/v1/metrics/dashboard")
async def get_dashboard_metrics():
    # Métriques pour dashboard
    pass
```

#### Webhooks Jenkins
```python
@app.post("/webhooks/jenkins/build-complete")
async def jenkins_build_complete(payload: dict):
    # Déclenchement analyse IA automatique
    pass
```

### 10. Patterns d'Architecture

#### Circuit Breaker Pattern
```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
```

#### Retry Pattern
```python
class RetryHandler:
    async def execute_with_retry(self, func, max_retries=3):
        for attempt in range(max_retries):
            try:
                return await func()
            except Exception as e:
                if attempt == max_retries - 1:
                    raise e
                await asyncio.sleep(2 ** attempt)  # Exponential backoff
```

### 11. Scalabilité et Performance

#### Stratégies de Cache
- **L1 Cache**: Redis (réponses fréquentes)
- **L2 Cache**: Vector DB (embeddings similaires)
- **L3 Cache**: File system (données statiques)

#### Load Balancing
```python
class LoadBalancer:
    def __init__(self):
        self.agents = [
            "security-agent-1",
            "security-agent-2",
            "quality-agent-1"
        ]
        self.current_index = 0
    
    def get_next_agent(self, agent_type: str):
        # Round-robin avec health check
        pass
```

### 12. Disaster Recovery

#### Backup Strategy
- **Vector DB**: Snapshots quotidiens
- **Time-series DB**: Retention 90 jours
- **Configuration**: Git versioning
- **Logs**: Centralized logging ELK stack

#### Failover Strategy
```python
class FailoverManager:
    async def handle_agent_failure(self, failed_agent: str):
        # Redirection vers agent de backup
        # Notification équipe
        # Logging incident
        pass
```
