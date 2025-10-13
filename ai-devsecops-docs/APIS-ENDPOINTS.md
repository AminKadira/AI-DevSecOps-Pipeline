# Documentation API - AI DevSecOps Pipeline

## Vue d'Ensemble API

### Base URL
```
Production: https://ai-orchestrator.company.local/api/v1
Development: http://localhost:8000/api/v1
```

### Authentification
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

### Rate Limiting
- **Limite**: 100 requêtes/minute par utilisateur
- **Headers de réponse**:
  - `X-RateLimit-Limit`: Limite totale
  - `X-RateLimit-Remaining`: Requêtes restantes
  - `X-RateLimit-Reset`: Timestamp de reset

## 1. Endpoints Sécurité

### POST /security/analyze
Analyse une vulnérabilité de sécurité détectée.

#### Requête
```http
POST /api/v1/security/analyze
Content-Type: application/json
Authorization: Bearer <token>

{
  "cve_id": "CVE-2024-1234",
  "cvss_score": 9.8,
  "affected_components": ["System.Text.Json", "Newtonsoft.Json"],
  "code_context": "JSON parsing dans InvoiceController.cs ligne 45",
  "environment": "PRODUCTION",
  "data_sensitivity": "CONFIDENTIAL",
  "historical_data": {
    "similar_cves": ["CVE-2024-1111", "CVE-2024-2222"],
    "previous_classifications": [
      {
        "cve_id": "CVE-2024-1111",
        "classification": "REAL_THREAT",
        "confidence": 0.95
      }
    ]
  },
  "metadata": {
    "build_id": "BUILD-12345",
    "commit_hash": "abc123def456",
    "timestamp": "2024-01-15T10:30:00Z",
    "user": "jenkins-bot"
  }
}
```

#### Réponse Succès (200)
```json
{
  "classification": "REAL_THREAT",
  "confidence_score": 0.95,
  "risk_level": "CRITICAL",
  "reasoning": "Vulnérabilité RCE dans JSON parsing, exploitable via injection de payloads malveillants dans les données financières. Impact critique sur la confidentialité des données clients.",
  "recommended_action": "Mise à jour immédiate vers System.Text.Json 8.0.2 + validation input stricte avec JsonSerializerOptions",
  "estimated_fix_time": "4",
  "business_impact": "Exposition complète des données financières clients, conformité RGPD compromise, risque de sanctions réglementaires",
  "mitigation_steps": [
    "Mise à jour System.Text.Json vers version sécurisée",
    "Implémentation validation stricte des inputs JSON",
    "Ajout de tests de sécurité pour JSON parsing",
    "Review de code pour patterns similaires"
  ],
  "related_cves": ["CVE-2024-1111", "CVE-2024-2222"],
  "metadata": {
    "processing_time": 3.2,
    "model_version": "claude-3-5-sonnet-20241022",
    "timestamp": "2024-01-15T10:30:03Z"
  }
}
```

#### Réponse Erreur (400)
```json
{
  "error_code": "VALIDATION_ERROR",
  "message": "Données d'entrée invalides",
  "details": "Le champ 'cve_id' doit respecter le format CVE-YYYY-NNNN",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req-12345",
  "agent": "security_analyst",
  "severity": "MEDIUM"
}
```

### GET /security/history/{cve_id}
Récupère l'historique d'analyse d'une CVE.

#### Requête
```http
GET /api/v1/security/history/CVE-2024-1234
Authorization: Bearer <token>
```

#### Réponse Succès (200)
```json
{
  "cve_id": "CVE-2024-1234",
  "analysis_history": [
    {
      "timestamp": "2024-01-15T10:30:00Z",
      "classification": "REAL_THREAT",
      "confidence_score": 0.95,
      "user": "jenkins-bot",
      "build_id": "BUILD-12345"
    },
    {
      "timestamp": "2024-01-10T14:20:00Z",
      "classification": "NEEDS_REVIEW",
      "confidence_score": 0.65,
      "user": "security-team",
      "build_id": "BUILD-12300"
    }
  ],
  "trend": "IMPROVING",
  "total_analyses": 2
}
```

## 2. Endpoints Qualité

### POST /quality/analyze
Analyse les métriques de qualité de code.

#### Requête
```http
POST /api/v1/quality/analyze
Content-Type: application/json
Authorization: Bearer <token>

{
  "sonar_metrics": {
    "code_smells": 45,
    "bugs": 3,
    "vulnerabilities": 1,
    "security_hotspots": 8,
    "technical_debt": "2d 4h",
    "coverage": 65,
    "duplicated_lines": 5.2
  },
  "project_info": {
    "name": "SPF Invoice Service",
    "language": "C#",
    "size": 15000,
    "team_size": 8,
    "release_cycle": "2 weeks"
  },
  "critical_issues": [
    {
      "rule": "csharpsquid:S1144",
      "message": "Unused private fields should be removed",
      "file": "InvoiceService.cs",
      "line": 23,
      "severity": "MAJOR"
    }
  ]
}
```

#### Réponse Succès (200)
```json
{
  "quality_score": 6.5,
  "trend": "STABLE",
  "priority_issues": [
    {
      "type": "CODE_SMELL",
      "severity": "MAJOR",
      "description": "Champ privé non utilisé dans InvoiceService",
      "file": "InvoiceService.cs",
      "line": 23,
      "effort": "1",
      "business_value": "Amélioration maintenabilité du code"
    }
  ],
  "recommendations": [
    {
      "action": "Supprimer le champ privé non utilisé 'unusedField'",
      "priority": "MEDIUM",
      "estimated_effort": "0.5h",
      "expected_benefit": "Code plus propre, maintenance facilitée"
    },
    {
      "action": "Augmenter la couverture de tests pour InvoiceService",
      "priority": "HIGH",
      "estimated_effort": "4h",
      "expected_benefit": "Réduction des bugs en production"
    }
  ],
  "technical_debt": {
    "total_debt": "2d 4h",
    "debt_ratio": "12%",
    "debt_trend": "STABLE"
  },
  "coverage_analysis": {
    "current_coverage": "65%",
    "target_coverage": "80%",
    "critical_files_uncovered": [
      "InvoiceController.cs",
      "PaymentService.cs"
    ]
  }
}
```

## 3. Endpoints Déploiement

### POST /deployment/analyze
Analyse les performances de déploiement.

#### Requête
```http
POST /api/v1/deployment/analyze
Content-Type: application/json
Authorization: Bearer <token>

{
  "build_metrics": {
    "total_duration": "25m",
    "stages": {
      "checkout": "1m",
      "build": "8m",
      "test": "12m",
      "security_scan": "3m",
      "deploy": "1m"
    },
    "resource_usage": {
      "cpu": "45%",
      "memory": "78%",
      "disk": "60%",
      "network": "25%"
    }
  },
  "deployment_info": {
    "environment": "STAGING",
    "strategy": "BLUE_GREEN",
    "success_rate": 95,
    "rollback_count": 2
  }
}
```

#### Réponse Succès (200)
```json
{
  "performance_score": 6.0,
  "bottlenecks": [
    {
      "stage": "test",
      "duration": "12m",
      "impact": "HIGH",
      "optimization_potential": "40%"
    },
    {
      "stage": "build",
      "duration": "8m",
      "impact": "MEDIUM",
      "optimization_potential": "25%"
    }
  ],
  "recommendations": [
    {
      "action": "Paralléliser les tests unitaires sur plusieurs agents",
      "priority": "HIGH",
      "estimated_improvement": "40%",
      "implementation_effort": "2 jours",
      "roi": "Économie 5min par build, 20h/mois"
    },
    {
      "action": "Implémenter cache des dépendances NuGet",
      "priority": "MEDIUM",
      "estimated_improvement": "25%",
      "implementation_effort": "1 jour",
      "roi": "Économie 2min par build, 8h/mois"
    }
  ],
  "resource_utilization": {
    "cpu_usage": "45%",
    "memory_usage": "78%",
    "disk_usage": "60%",
    "network_usage": "25%"
  },
  "trends": {
    "build_time_trend": "INCREASING",
    "success_rate_trend": "STABLE"
  }
}
```

## 4. Endpoints Tests

### POST /tests/analyze
Analyse les résultats de tests.

#### Requête
```http
POST /api/v1/tests/analyze
Content-Type: application/json
Authorization: Bearer <token>

{
  "test_results": {
    "total_tests": 150,
    "passed": 142,
    "failed": 8,
    "skipped": 0,
    "duration": "5m 30s"
  },
  "failed_tests": [
    {
      "name": "InvoiceService_Should_Create_Invoice_Successfully",
      "status": "FAILED",
      "error_message": "Assert.Equal() Failure. Expected: 100.00, Actual: 0.00",
      "stack_trace": "at InvoiceServiceTests.CreateInvoice_ShouldReturnCorrectAmount()",
      "duration": "2.5s",
      "file": "InvoiceServiceTests.cs",
      "line": 45
    }
  ],
  "coverage_report": {
    "line_coverage": 78,
    "branch_coverage": 65,
    "method_coverage": 85
  }
}
```

#### Réponse Succès (200)
```json
{
  "test_summary": {
    "total_tests": 150,
    "passed": 142,
    "failed": 8,
    "success_rate": "94.7%"
  },
  "failure_analysis": [
    {
      "test_name": "InvoiceService_Should_Create_Invoice_Successfully",
      "failure_type": "ASSERTION_ERROR",
      "root_cause": "Calcul du montant incorrect dans InvoiceService.CalculateTotal()",
      "severity": "HIGH",
      "recommended_fix": "Vérifier la logique de calcul et les données de test",
      "estimated_fix_time": "1h",
      "regression_risk": "RISK"
    }
  ],
  "coverage_analysis": {
    "current_coverage": "78%",
    "target_coverage": "80%",
    "uncovered_critical_paths": [
      "InvoiceService.CalculateTax()",
      "PaymentService.ProcessPayment()"
    ],
    "recommendations": [
      "Ajouter tests pour CalculateTax()",
      "Couvrir cas d'erreur PaymentService"
    ]
  },
  "trends": {
    "success_rate_trend": "STABLE",
    "coverage_trend": "IMPROVING"
  }
}
```

## 5. Endpoints Monitoring

### GET /metrics/dashboard
Récupère les métriques pour le dashboard.

#### Requête
```http
GET /api/v1/metrics/dashboard?period=7d&agent=security_analyst
Authorization: Bearer <token>
```

#### Paramètres Query
- `period`: Période d'analyse (1d, 7d, 30d, 90d)
- `agent`: Type d'agent (security_analyst, quality_guardian, etc.)
- `environment`: Environnement (TEST, STAGING, PRODUCTION)

#### Réponse Succès (200)
```json
{
  "period": "7d",
  "agent": "security_analyst",
  "metrics": {
    "total_requests": 1250,
    "average_response_time": 3.2,
    "success_rate": 98.5,
    "average_confidence": 0.87,
    "total_cost": 45.50,
    "cache_hit_rate": 68.5
  },
  "trends": {
    "requests_trend": "INCREASING",
    "response_time_trend": "STABLE",
    "confidence_trend": "IMPROVING"
  },
  "top_classifications": [
    {
      "classification": "REAL_THREAT",
      "count": 45,
      "percentage": 36
    },
    {
      "classification": "FALSE_POSITIVE",
      "count": 35,
      "percentage": 28
    },
    {
      "classification": "NEEDS_REVIEW",
      "count": 15,
      "percentage": 12
    }
  ],
  "performance_alerts": [
    {
      "type": "HIGH_RESPONSE_TIME",
      "message": "Temps de réponse > 10s détecté",
      "severity": "MEDIUM",
      "timestamp": "2024-01-15T09:30:00Z"
    }
  ]
}
```

### GET /metrics/agents/status
Récupère le statut de tous les agents.

#### Requête
```http
GET /api/v1/metrics/agents/status
Authorization: Bearer <token>
```

#### Réponse Succès (200)
```json
{
  "agents": [
    {
      "name": "security_analyst",
      "status": "HEALTHY",
      "uptime": "99.9%",
      "last_request": "2024-01-15T10:30:00Z",
      "response_time_avg": 3.2,
      "error_rate": 0.5
    },
    {
      "name": "quality_guardian",
      "status": "HEALTHY",
      "uptime": "99.8%",
      "last_request": "2024-01-15T10:25:00Z",
      "response_time_avg": 2.8,
      "error_rate": 0.3
    },
    {
      "name": "deployment_optimizer",
      "status": "DEGRADED",
      "uptime": "98.5%",
      "last_request": "2024-01-15T10:20:00Z",
      "response_time_avg": 5.1,
      "error_rate": 2.1
    }
  ],
  "overall_status": "HEALTHY",
  "last_health_check": "2024-01-15T10:30:00Z"
}
```

## 6. Endpoints Configuration

### GET /config/agents
Récupère la configuration des agents.

#### Requête
```http
GET /api/v1/config/agents
Authorization: Bearer <token>
```

#### Réponse Succès (200)
```json
{
  "agents": {
    "security_analyst": {
      "model": "claude-3-5-sonnet-20241022",
      "temperature": 0.1,
      "max_tokens": 4000,
      "timeout": 30,
      "retry_attempts": 3,
      "confidence_threshold": 0.85,
      "enabled": true
    },
    "quality_guardian": {
      "model": "claude-3-5-sonnet-20241022",
      "temperature": 0.2,
      "max_tokens": 3000,
      "timeout": 20,
      "retry_attempts": 3,
      "confidence_threshold": 0.80,
      "enabled": true
    }
  }
}
```

### PUT /config/agents/{agent_name}
Met à jour la configuration d'un agent.

#### Requête
```http
PUT /api/v1/config/agents/security_analyst
Content-Type: application/json
Authorization: Bearer <token>

{
  "temperature": 0.15,
  "confidence_threshold": 0.90,
  "enabled": true
}
```

#### Réponse Succès (200)
```json
{
  "message": "Configuration mise à jour avec succès",
  "agent": "security_analyst",
  "updated_fields": ["temperature", "confidence_threshold"],
  "timestamp": "2024-01-15T10:30:00Z"
}
```

## 7. Endpoints Cache

### GET /cache/stats
Récupère les statistiques du cache.

#### Requête
```http
GET /api/v1/cache/stats
Authorization: Bearer <token>
```

#### Réponse Succès (200)
```json
{
  "cache_stats": {
    "total_entries": 1250,
    "hit_rate": 68.5,
    "miss_rate": 31.5,
    "memory_usage": "45MB",
    "eviction_count": 125
  },
  "agent_stats": [
    {
      "agent": "security_analyst",
      "entries": 450,
      "hit_rate": 72.3,
      "avg_ttl": 3600
    },
    {
      "agent": "quality_guardian",
      "entries": 380,
      "hit_rate": 65.8,
      "avg_ttl": 1800
    }
  ]
}
```

### DELETE /cache/clear
Vide le cache.

#### Requête
```http
DELETE /api/v1/cache/clear?agent=security_analyst
Authorization: Bearer <token>
```

#### Réponse Succès (200)
```json
{
  "message": "Cache vidé avec succès",
  "entries_cleared": 450,
  "agent": "security_analyst",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

## 8. Endpoints Webhooks

### POST /webhooks/jenkins/build-complete
Webhook pour les builds Jenkins terminés.

#### Requête
```http
POST /api/v1/webhooks/jenkins/build-complete
Content-Type: application/json
X-Jenkins-Signature: <signature>

{
  "build_id": "BUILD-12345",
  "project": "SPF Invoice Service",
  "branch": "main",
  "status": "SUCCESS",
  "duration": 900,
  "artifacts": [
    {
      "name": "sonar-report.json",
      "url": "http://jenkins.company.local/job/SPF-Invoice/12345/artifact/sonar-report.json"
    },
    {
      "name": "dependency-check-report.xml",
      "url": "http://jenkins.company.local/job/SPF-Invoice/12345/artifact/dependency-check-report.xml"
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z"
}
```

#### Réponse Succès (200)
```json
{
  "message": "Webhook traité avec succès",
  "build_id": "BUILD-12345",
  "analysis_triggered": true,
  "estimated_completion": "2024-01-15T10:35:00Z",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

## 9. Codes d'Erreur

### Codes d'Erreur Standard
| Code | Description | Action Recommandée |
|------|-------------|-------------------|
| `VALIDATION_ERROR` | Données d'entrée invalides | Vérifier le format des données |
| `AGENT_UNAVAILABLE` | Agent IA indisponible | Réessayer plus tard |
| `RATE_LIMIT_EXCEEDED` | Limite de taux dépassée | Attendre le reset |
| `AUTHENTICATION_FAILED` | Authentification échouée | Vérifier le token |
| `AUTHORIZATION_FAILED` | Autorisation insuffisante | Contacter l'admin |
| `INTERNAL_ERROR` | Erreur interne | Contacter le support |
| `EXTERNAL_API_ERROR` | Erreur API externe | Vérifier la connectivité |
| `CACHE_ERROR` | Erreur de cache | Réessayer la requête |

### Format d'Erreur Standard
```json
{
  "error_code": "VALIDATION_ERROR",
  "message": "Description de l'erreur",
  "details": "Détails supplémentaires",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req-12345",
  "agent": "security_analyst",
  "severity": "MEDIUM",
  "retry_after": 30
}
```

## 10. Exemples d'Intégration

### Client Python
```python
import httpx
import asyncio

class AIDevSecOpsClient:
    def __init__(self, base_url: str, token: str):
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        }
    
    async def analyze_security(self, cve_data: dict) -> dict:
        async with httpx.AsyncClient() as client:
            response = await client.post(
                f"{self.base_url}/security/analyze",
                json=cve_data,
                headers=self.headers
            )
            response.raise_for_status()
            return response.json()
    
    async def analyze_quality(self, quality_data: dict) -> dict:
        async with httpx.AsyncClient() as client:
            response = await client.post(
                f"{self.base_url}/quality/analyze",
                json=quality_data,
                headers=self.headers
            )
            response.raise_for_status()
            return response.json()

# Usage
client = AIDevSecOpsClient("http://localhost:8000/api/v1", "your-token")
result = await client.analyze_security({
    "cve_id": "CVE-2024-1234",
    "cvss_score": 9.8,
    "affected_components": ["System.Text.Json"]
})
```

### Client JavaScript
```javascript
class AIDevSecOpsClient {
    constructor(baseUrl, token) {
        this.baseUrl = baseUrl;
        this.headers = {
            'Authorization': `Bearer ${token}`,
            'Content-Type': 'application/json'
        };
    }
    
    async analyzeSecurity(cveData) {
        const response = await fetch(`${this.baseUrl}/security/analyze`, {
            method: 'POST',
            headers: this.headers,
            body: JSON.stringify(cveData)
        });
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        return await response.json();
    }
}

// Usage
const client = new AIDevSecOpsClient('http://localhost:8000/api/v1', 'your-token');
const result = await client.analyzeSecurity({
    cve_id: 'CVE-2024-1234',
    cvss_score: 9.8,
    affected_components: ['System.Text.Json']
});
```

Cette documentation API complète fournit tous les détails nécessaires pour intégrer votre pipeline AI DevSecOps avec Jenkins et d'autres outils, avec des exemples concrets d'usage et de gestion d'erreurs.
