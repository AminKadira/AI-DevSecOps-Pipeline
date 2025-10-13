# Modèles de Données - AI DevSecOps Pipeline

## Vue d'Ensemble des Modèles

### Architecture des Données
```
┌─────────────────────────────────────────────────────────────┐
│                    AI Orchestrator                         │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Input       │  │ Processing  │  │ Output      │        │
│  │ Models      │  │ Models      │  │ Models      │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Vector DB   │  │ Time-series │  │ Cache       │        │
│  │ (Qdrant)    │  │ DB (Influx) │  │ (Redis)     │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## 1. Modèles d'Entrée (Input Models)

### SecurityAnalysisRequest
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Security Analysis Request",
  "description": "Requête d'analyse de sécurité pour un agent IA",
  "required": ["cve_id", "cvss_score", "affected_components"],
  "properties": {
    "cve_id": {
      "type": "string",
      "pattern": "^CVE-\\d{4}-\\d{4,7}$",
      "description": "Identifiant CVE (ex: CVE-2024-1234)"
    },
    "cvss_score": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 10.0,
      "description": "Score CVSS de la vulnérabilité"
    },
    "affected_components": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Liste des composants affectés"
    },
    "code_context": {
      "type": "string",
      "description": "Contexte du code où la vulnérabilité est détectée"
    },
    "environment": {
      "type": "string",
      "enum": ["TEST", "STAGING", "PRODUCTION"],
      "description": "Environnement où la vulnérabilité est détectée"
    },
    "data_sensitivity": {
      "type": "string",
      "enum": ["PUBLIC", "INTERNAL", "CONFIDENTIAL", "RESTRICTED"],
      "description": "Niveau de sensibilité des données"
    },
    "historical_data": {
      "type": "object",
      "properties": {
        "similar_cves": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "previous_classifications": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "cve_id": {"type": "string"},
              "classification": {"type": "string"},
              "confidence": {"type": "number"}
            }
          }
        }
      }
    },
    "metadata": {
      "type": "object",
      "properties": {
        "build_id": {"type": "string"},
        "commit_hash": {"type": "string"},
        "timestamp": {"type": "string", "format": "date-time"},
        "user": {"type": "string"}
      }
    }
  }
}
```

### QualityAnalysisRequest
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Quality Analysis Request",
  "description": "Requête d'analyse de qualité pour un agent IA",
  "required": ["sonar_metrics", "project_info"],
  "properties": {
    "sonar_metrics": {
      "type": "object",
      "properties": {
        "code_smells": {
          "type": "integer",
          "minimum": 0,
          "description": "Nombre de code smells détectés"
        },
        "bugs": {
          "type": "integer",
          "minimum": 0,
          "description": "Nombre de bugs détectés"
        },
        "vulnerabilities": {
          "type": "integer",
          "minimum": 0,
          "description": "Nombre de vulnérabilités détectées"
        },
        "security_hotspots": {
          "type": "integer",
          "minimum": 0,
          "description": "Nombre de security hotspots"
        },
        "technical_debt": {
          "type": "string",
          "pattern": "^\\d+d \\d+h$",
          "description": "Dette technique (ex: 2d 4h)"
        },
        "coverage": {
          "type": "number",
          "minimum": 0,
          "maximum": 100,
          "description": "Couverture de code en pourcentage"
        },
        "duplicated_lines": {
          "type": "number",
          "minimum": 0,
          "description": "Pourcentage de lignes dupliquées"
        }
      }
    },
    "project_info": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "language": {"type": "string"},
        "size": {"type": "integer"},
        "team_size": {"type": "integer"},
        "release_cycle": {"type": "string"}
      }
    },
    "critical_issues": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "rule": {"type": "string"},
          "message": {"type": "string"},
          "file": {"type": "string"},
          "line": {"type": "integer"},
          "severity": {
            "type": "string",
            "enum": ["BLOCKER", "CRITICAL", "MAJOR", "MINOR"]
          }
        }
      }
    }
  }
}
```

### DeploymentAnalysisRequest
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Deployment Analysis Request",
  "description": "Requête d'analyse de déploiement pour un agent IA",
  "required": ["build_metrics", "deployment_info"],
  "properties": {
    "build_metrics": {
      "type": "object",
      "properties": {
        "total_duration": {
          "type": "string",
          "pattern": "^\\d+m$",
          "description": "Durée totale du build (ex: 25m)"
        },
        "stages": {
          "type": "object",
          "properties": {
            "checkout": {"type": "string"},
            "build": {"type": "string"},
            "test": {"type": "string"},
            "security_scan": {"type": "string"},
            "deploy": {"type": "string"}
          }
        },
        "resource_usage": {
          "type": "object",
          "properties": {
            "cpu": {"type": "string", "pattern": "^\\d+%$"},
            "memory": {"type": "string", "pattern": "^\\d+%$"},
            "disk": {"type": "string", "pattern": "^\\d+%$"},
            "network": {"type": "string", "pattern": "^\\d+%$"}
          }
        }
      }
    },
    "deployment_info": {
      "type": "object",
      "properties": {
        "environment": {
          "type": "string",
          "enum": ["TEST", "STAGING", "PRODUCTION"]
        },
        "strategy": {
          "type": "string",
          "enum": ["BLUE_GREEN", "ROLLING", "CANARY", "RECREATE"]
        },
        "success_rate": {
          "type": "number",
          "minimum": 0,
          "maximum": 100
        },
        "rollback_count": {
          "type": "integer",
          "minimum": 0
        }
      }
    }
  }
}
```

## 2. Modèles de Sortie (Output Models)

### SecurityAnalysisResponse
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Security Analysis Response",
  "description": "Réponse d'analyse de sécurité d'un agent IA",
  "required": ["classification", "confidence_score", "reasoning"],
  "properties": {
    "classification": {
      "type": "string",
      "enum": ["REAL_THREAT", "FALSE_POSITIVE", "NEEDS_REVIEW"],
      "description": "Classification de la vulnérabilité"
    },
    "confidence_score": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0,
      "description": "Score de confiance de la classification"
    },
    "risk_level": {
      "type": "string",
      "enum": ["LOW", "MEDIUM", "HIGH", "CRITICAL"],
      "description": "Niveau de risque de la vulnérabilité"
    },
    "reasoning": {
      "type": "string",
      "description": "Explication détaillée de la classification"
    },
    "recommended_action": {
      "type": "string",
      "description": "Action recommandée pour traiter la vulnérabilité"
    },
    "estimated_fix_time": {
      "type": "string",
      "pattern": "^\\d+$",
      "description": "Temps estimé de correction en heures"
    },
    "business_impact": {
      "type": "string",
      "description": "Impact métier de la vulnérabilité"
    },
    "mitigation_steps": {
      "type": "array",
      "items": {"type": "string"},
      "description": "Étapes de mitigation recommandées"
    },
    "related_cves": {
      "type": "array",
      "items": {"type": "string"},
      "description": "CVEs liées à cette vulnérabilité"
    },
    "false_positive_reason": {
      "type": "string",
      "description": "Raison si classification FALSE_POSITIVE"
    },
    "metadata": {
      "type": "object",
      "properties": {
        "processing_time": {"type": "number"},
        "model_version": {"type": "string"},
        "timestamp": {"type": "string", "format": "date-time"}
      }
    }
  }
}
```

### QualityAnalysisResponse
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Quality Analysis Response",
  "description": "Réponse d'analyse de qualité d'un agent IA",
  "required": ["quality_score", "trend", "priority_issues"],
  "properties": {
    "quality_score": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 10.0,
      "description": "Score de qualité global"
    },
    "trend": {
      "type": "string",
      "enum": ["IMPROVING", "STABLE", "DEGRADING"],
      "description": "Tendance de la qualité"
    },
    "priority_issues": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "type": {
            "type": "string",
            "enum": ["CODE_SMELL", "SECURITY_HOTSPOT", "BUG"]
          },
          "severity": {
            "type": "string",
            "enum": ["BLOCKER", "CRITICAL", "MAJOR", "MINOR"]
          },
          "description": {"type": "string"},
          "file": {"type": "string"},
          "line": {"type": "integer"},
          "effort": {"type": "string"},
          "business_value": {"type": "string"}
        }
      }
    },
    "recommendations": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "action": {"type": "string"},
          "priority": {
            "type": "string",
            "enum": ["HIGH", "MEDIUM", "LOW"]
          },
          "estimated_effort": {"type": "string"},
          "expected_benefit": {"type": "string"}
        }
      }
    },
    "technical_debt": {
      "type": "object",
      "properties": {
        "total_debt": {"type": "string"},
        "debt_ratio": {"type": "string"},
        "debt_trend": {
          "type": "string",
          "enum": ["INCREASING", "STABLE", "DECREASING"]
        }
      }
    },
    "coverage_analysis": {
      "type": "object",
      "properties": {
        "current_coverage": {"type": "string"},
        "target_coverage": {"type": "string"},
        "critical_files_uncovered": {
          "type": "array",
          "items": {"type": "string"}
        }
      }
    }
  }
}
```

### DeploymentAnalysisResponse
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Deployment Analysis Response",
  "description": "Réponse d'analyse de déploiement d'un agent IA",
  "required": ["performance_score", "bottlenecks", "recommendations"],
  "properties": {
    "performance_score": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 10.0,
      "description": "Score de performance du pipeline"
    },
    "bottlenecks": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "stage": {"type": "string"},
          "duration": {"type": "string"},
          "impact": {
            "type": "string",
            "enum": ["HIGH", "MEDIUM", "LOW"]
          },
          "optimization_potential": {"type": "string"}
        }
      }
    },
    "recommendations": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "action": {"type": "string"},
          "priority": {
            "type": "string",
            "enum": ["HIGH", "MEDIUM", "LOW"]
          },
          "estimated_improvement": {"type": "string"},
          "implementation_effort": {"type": "string"},
          "roi": {"type": "string"}
        }
      }
    },
    "resource_utilization": {
      "type": "object",
      "properties": {
        "cpu_usage": {"type": "string"},
        "memory_usage": {"type": "string"},
        "disk_usage": {"type": "string"},
        "network_usage": {"type": "string"}
      }
    },
    "trends": {
      "type": "object",
      "properties": {
        "build_time_trend": {
          "type": "string",
          "enum": ["INCREASING", "STABLE", "DECREASING"]
        },
        "success_rate_trend": {
          "type": "string",
          "enum": ["INCREASING", "STABLE", "DECREASING"]
        }
      }
    }
  }
}
```

## 3. Modèles de Cache (Cache Models)

### CacheEntry
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Cache Entry",
  "description": "Entrée de cache pour les réponses IA",
  "required": ["key", "value", "timestamp", "ttl"],
  "properties": {
    "key": {
      "type": "string",
      "description": "Clé de cache (hash des paramètres d'entrée)"
    },
    "value": {
      "type": "object",
      "description": "Valeur mise en cache (réponse IA)"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp de création de l'entrée"
    },
    "ttl": {
      "type": "integer",
      "description": "Time to live en secondes"
    },
    "hit_count": {
      "type": "integer",
      "minimum": 0,
      "description": "Nombre d'accès à cette entrée"
    },
    "metadata": {
      "type": "object",
      "properties": {
        "agent_type": {"type": "string"},
        "input_hash": {"type": "string"},
        "confidence_score": {"type": "number"}
      }
    }
  }
}
```

## 4. Modèles de Métriques (Metrics Models)

### BuildMetrics
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Build Metrics",
  "description": "Métriques de build pour InfluxDB",
  "required": ["project", "branch", "status", "duration"],
  "properties": {
    "project": {
      "type": "string",
      "description": "Nom du projet"
    },
    "branch": {
      "type": "string",
      "description": "Branche Git"
    },
    "status": {
      "type": "string",
      "enum": ["SUCCESS", "FAILURE", "ABORTED"],
      "description": "Statut du build"
    },
    "duration": {
      "type": "number",
      "description": "Durée du build en secondes"
    },
    "security_issues": {
      "type": "integer",
      "minimum": 0,
      "description": "Nombre d'issues de sécurité"
    },
    "quality_score": {
      "type": "number",
      "minimum": 0,
      "maximum": 10,
      "description": "Score de qualité"
    },
    "coverage": {
      "type": "number",
      "minimum": 0,
      "maximum": 100,
      "description": "Couverture de code"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp du build"
    }
  }
}
```

### AIMetrics
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "AI Metrics",
  "description": "Métriques des agents IA pour InfluxDB",
  "required": ["agent", "model", "response_time", "confidence_score"],
  "properties": {
    "agent": {
      "type": "string",
      "enum": ["security_analyst", "quality_guardian", "deployment_optimizer", "test_analyst"],
      "description": "Type d'agent IA"
    },
    "model": {
      "type": "string",
      "description": "Modèle IA utilisé"
    },
    "response_time": {
      "type": "number",
      "description": "Temps de réponse en secondes"
    },
    "confidence_score": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0,
      "description": "Score de confiance de la réponse" 
    },
    "cost": {
      "type": "number",
      "description": "Coût de la requête en euros"
    },
    "tokens_used": {
      "type": "integer",
      "description": "Nombre de tokens utilisés"
    },
    "cache_hit": {
      "type": "boolean",
      "description": "Indique si la réponse vient du cache"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp de la requête"
    }
  }
}
```

## 5. Modèles de Configuration (Configuration Models)

### AgentConfig
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Agent Configuration",
  "description": "Configuration d'un agent IA",
  "required": ["model", "temperature", "max_tokens", "timeout"],
  "properties": {
    "model": {
      "type": "string",
      "description": "Modèle IA à utiliser"
    },
    "temperature": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 2.0,
      "description": "Température du modèle (créativité)"
    },
    "max_tokens": {
      "type": "integer",
      "minimum": 1,
      "maximum": 8000,
      "description": "Nombre maximum de tokens"
    },
    "timeout": {
      "type": "integer",
      "minimum": 1,
      "description": "Timeout en secondes"
    },
    "retry_attempts": {
      "type": "integer",
      "minimum": 0,
      "maximum": 5,
      "description": "Nombre de tentatives en cas d'échec"
    },
    "confidence_threshold": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0,
      "description": "Seuil de confiance minimum"
    },
    "enabled": {
      "type": "boolean",
      "description": "Indique si l'agent est activé"
    }
  }
}
```

### SystemConfig
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "System Configuration",
  "description": "Configuration globale du système",
  "required": ["api_config", "database_config", "cache_config"],
  "properties": {
    "api_config": {
      "type": "object",
      "properties": {
        "title": {"type": "string"},
        "version": {"type": "string"},
        "debug": {"type": "boolean"},
        "cors_origins": {
          "type": "array",
          "items": {"type": "string"}
        }
      }
    },
    "database_config": {
      "type": "object",
      "properties": {
        "qdrant": {
          "type": "object",
          "properties": {
            "host": {"type": "string"},
            "port": {"type": "integer"},
            "timeout": {"type": "integer"}
          }
        },
        "influxdb": {
          "type": "object",
          "properties": {
            "url": {"type": "string"},
            "token": {"type": "string"},
            "org": {"type": "string"},
            "bucket": {"type": "string"}
          }
        }
      }
    },
    "cache_config": {
      "type": "object",
      "properties": {
        "redis": {
          "type": "object",
          "properties": {
            "host": {"type": "string"},
            "port": {"type": "integer"},
            "db": {"type": "integer"},
            "ttl": {"type": "integer"}
          }
        }
      }
    },
    "ai_config": {
      "type": "object",
      "properties": {
        "claude_api_key": {"type": "string"},
        "default_model": {"type": "string"},
        "rate_limit": {"type": "integer"},
        "cost_limit": {"type": "number"}
      }
    }
  }
}
```

## 6. Modèles d'Erreur (Error Models)

### APIError
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "API Error",
  "description": "Modèle d'erreur API standardisé",
  "required": ["error_code", "message", "timestamp"],
  "properties": {
    "error_code": {
      "type": "string",
      "description": "Code d'erreur unique"
    },
    "message": {
      "type": "string",
      "description": "Message d'erreur descriptif"
    },
    "details": {
      "type": "string",
      "description": "Détails supplémentaires de l'erreur"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp de l'erreur"
    },
    "request_id": {
      "type": "string",
      "description": "ID de la requête pour le debugging"
    },
    "agent": {
      "type": "string",
      "description": "Agent qui a généré l'erreur"
    },
    "severity": {
      "type": "string",
      "enum": ["LOW", "MEDIUM", "HIGH", "CRITICAL"],
      "description": "Sévérité de l'erreur"
    }
  }
}
```

### ValidationError
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Validation Error",
  "description": "Erreur de validation des données d'entrée",
  "required": ["field", "message", "value"],
  "properties": {
    "field": {
      "type": "string",
      "description": "Champ qui a échoué à la validation"
    },
    "message": {
      "type": "string",
      "description": "Message d'erreur de validation"
    },
    "value": {
      "description": "Valeur qui a échoué à la validation"
    },
    "expected_type": {
      "type": "string",
      "description": "Type attendu"
    },
    "constraints": {
      "type": "object",
      "description": "Contraintes de validation"
    }
  }
}
```

## 7. Modèles d'Audit (Audit Models)

### AuditLog
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Audit Log",
  "description": "Log d'audit pour la traçabilité",
  "required": ["timestamp", "user", "action", "resource"],
  "properties": {
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp de l'action"
    },
    "user": {
      "type": "string",
      "description": "Utilisateur qui a effectué l'action"
    },
    "action": {
      "type": "string",
      "enum": ["CREATE", "READ", "UPDATE", "DELETE", "EXECUTE"],
      "description": "Type d'action effectuée"
    },
    "resource": {
      "type": "string",
      "description": "Ressource concernée par l'action"
    },
    "agent": {
      "type": "string",
      "description": "Agent IA impliqué"
    },
    "input_hash": {
      "type": "string",
      "description": "Hash des données d'entrée"
    },
    "output_hash": {
      "type": "string",
      "description": "Hash des données de sortie"
    },
    "confidence_score": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0,
      "description": "Score de confiance de la décision"
    },
    "metadata": {
      "type": "object",
      "description": "Métadonnées supplémentaires"
    }
  }
}
```

## 8. Validation et Sérialisation

### Pydantic Models
```python
# models.py
from pydantic import BaseModel, Field, validator
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum

class ClassificationType(str, Enum):
    REAL_THREAT = "REAL_THREAT"
    FALSE_POSITIVE = "FALSE_POSITIVE"
    NEEDS_REVIEW = "NEEDS_REVIEW"

class RiskLevel(str, Enum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"
    CRITICAL = "CRITICAL"

class SecurityAnalysisRequest(BaseModel):
    cve_id: str = Field(..., regex=r"^CVE-\d{4}-\d{4,7}$")
    cvss_score: float = Field(..., ge=0.0, le=10.0)
    affected_components: List[str]
    code_context: Optional[str] = None
    environment: Optional[str] = Field(None, regex=r"^(TEST|STAGING|PRODUCTION)$")
    data_sensitivity: Optional[str] = Field(None, regex=r"^(PUBLIC|INTERNAL|CONFIDENTIAL|RESTRICTED)$")
    
    @validator('cvss_score')
    def validate_cvss_score(cls, v):
        if v < 0.0 or v > 10.0:
            raise ValueError('CVSS score must be between 0.0 and 10.0')
        return v

class SecurityAnalysisResponse(BaseModel):
    classification: ClassificationType
    confidence_score: float = Field(..., ge=0.0, le=1.0)
    risk_level: RiskLevel
    reasoning: str
    recommended_action: str
    estimated_fix_time: Optional[str] = None
    business_impact: Optional[str] = None
    mitigation_steps: Optional[List[str]] = None
    related_cves: Optional[List[str]] = None
    false_positive_reason: Optional[str] = None
    
    @validator('confidence_score')
    def validate_confidence_score(cls, v):
        if v < 0.0 or v > 1.0:
            raise ValueError('Confidence score must be between 0.0 and 1.0')
        return v
```

### Validation JSON Schema
```python
# validation.py
import jsonschema
from jsonschema import validate, ValidationError

def validate_request(schema: dict, data: dict) -> bool:
    """Valide les données d'entrée contre un schéma JSON"""
    try:
        validate(instance=data, schema=schema)
        return True
    except ValidationError as e:
        raise ValueError(f"Validation error: {e.message}")

def validate_response(schema: dict, data: dict) -> bool:
    """Valide les données de sortie contre un schéma JSON"""
    try:
        validate(instance=data, schema=schema)
        return True
    except ValidationError as e:
        raise ValueError(f"Response validation error: {e.message}")
```

Ces modèles de données fournissent une structure complète et cohérente pour tous les échanges de données dans votre pipeline AI DevSecOps, avec validation stricte et documentation détaillée.
