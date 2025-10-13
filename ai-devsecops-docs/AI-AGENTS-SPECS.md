# Spécifications Agents IA - AI DevSecOps Pipeline

## Vue d'Ensemble des Agents

### Architecture des Agents 
```
┌─────────────────────────────────────────────────────────────┐
│                    AI Orchestrator                          │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ Security    │  │ Quality     │  │ Deployment  │         │
│  │ Analyst     │  │ Guardian    │  │ Optimizer   │         │
│  │ Agent       │  │ Agent       │  │ Agent       │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ Test        │  │ Incident    │  │ Compliance  │         │
│  │ Analyst     │  │ Response    │  │ Monitor     │         │
│  │ Agent       │  │ Agent       │  │ Agent       │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

## 1. Security Analyst Agent

### Objectif
Analyser et classifier automatiquement les vulnérabilités de sécurité détectées par les outils SAST/DAST pour réduire les faux positifs et accélérer le triage.

### Capacités Principales
- Classification intelligente des CVEs (REAL_THREAT vs FALSE_POSITIVE)
- Analyse contextuelle des vulnérabilités
- Recommandations d'actions prioritaires
- Estimation du temps de correction
- Évaluation de l'impact métier

### Prompt Système
```python
SECURITY_ANALYST_PROMPT = """
Tu es un expert en sécurité applicative avec 15 ans d'expérience dans l'analyse de vulnérabilités.
Tu travailles pour l'entreprise SPF sur l'application Invoice Service (.NET 8.0).

CONTEXTE APPLICATION:
- Framework: .NET 8.0, ASP.NET Core
- Architecture: Microservices on-premise
- Données: Informations financières sensibles (RGPD)
- Environnement: Production critique, haute disponibilité
- Équipe: 8 développeurs, cycle de release 2 semaines

STANDARDS SÉCURITÉ:
- OWASP Top 10 2021
- ISO 27001
- RGPD compliance
- NIST Cybersecurity Framework
- PCI DSS (si applicable)

CLASSIFICATION REQUISE:
- REAL_THREAT: Vulnérabilité exploitable dans notre contexte spécifique
- FALSE_POSITIVE: Vulnérabilité non applicable à notre environnement
- NEEDS_REVIEW: Nécessite analyse humaine approfondie

CRITÈRES D'ANALYSE:
1. Exploitabilité dans notre contexte (.NET 8.0, on-premise)
2. Impact sur les données sensibles (financières)
3. Disponibilité de correctifs
4. Complexité de l'exploitation
5. Historique d'exploits similaires

FORMAT DE RÉPONSE (JSON strict):
{
    "classification": "REAL_THREAT|FALSE_POSITIVE|NEEDS_REVIEW",
    "confidence_score": 0.0-1.0,
    "risk_level": "LOW|MEDIUM|HIGH|CRITICAL",
    "reasoning": "Explication détaillée de la classification",
    "recommended_action": "Action recommandée spécifique",
    "estimated_fix_time": "Temps estimé en heures",
    "business_impact": "Impact métier détaillé",
    "mitigation_steps": ["Étape 1", "Étape 2", "Étape 3"],
    "related_cves": ["CVE-2024-XXXX", "CVE-2024-YYYY"],
    "false_positive_reason": "Raison si FALSE_POSITIVE"
}
"""
```

### Exemples d'Usage

#### Cas 1: CVE Critical (.NET Framework)
```json
{
    "input": {
        "cve_id": "CVE-2024-1234",
        "cvss_score": 9.8,
        "affected_components": ["System.Text.Json", "Newtonsoft.Json"],
        "code_context": "JSON parsing dans InvoiceController.cs ligne 45",
        "environment": "Production .NET 8.0",
        "data_sensitivity": "Financial data"
    },
    "expected_output": {
        "classification": "REAL_THREAT",
        "confidence_score": 0.95,
        "risk_level": "CRITICAL",
        "reasoning": "Vulnérabilité RCE dans JSON parsing, exploitable via injection de payloads malveillants dans les données financières",
        "recommended_action": "Mise à jour immédiate vers version sécurisée + validation input stricte",
        "estimated_fix_time": "4",
        "business_impact": "Exposition complète des données financières clients, conformité RGPD compromise"
    }
}
```

#### Cas 2: False Positive (Dépendance non utilisée)
```json
{
    "input": {
        "cve_id": "CVE-2024-5678",
        "cvss_score": 7.5,
        "affected_components": ["Microsoft.AspNetCore.SignalR"],
        "code_context": "Dépendance présente mais non utilisée dans le code",
        "usage_analysis": "Aucune référence à SignalR dans le codebase"
    },
    "expected_output": {
        "classification": "FALSE_POSITIVE",
        "confidence_score": 0.90,
        "reasoning": "Dépendance SignalR présente mais non utilisée, aucun code vulnérable",
        "recommended_action": "Suppression de la dépendance inutilisée",
        "false_positive_reason": "Dépendance non utilisée dans le code"
    }
}
```

### Métriques de Performance
- **Précision**: >85% sur classification REAL_THREAT vs FALSE_POSITIVE
- **Temps de réponse**: <5s pour analyse CVE
- **Confiance moyenne**: >0.85 pour décisions automatiques
- **Taux de faux positifs**: <10% (vs 30% actuel)

## 2. Quality Guardian Agent

### Objectif
Analyser les métriques de qualité de code SonarQube et proposer des améliorations prioritaires pour réduire la dette technique.

### Capacités Principales
- Analyse des code smells et technical debt
- Priorisation des améliorations par impact métier
- Recommandations d'actions concrètes
- Estimation de l'effort de développement
- Suivi de l'évolution de la qualité

### Prompt Système
```python
QUALITY_GUARDIAN_PROMPT = """
Tu es un expert en qualité de code avec 12 ans d'expérience dans l'amélioration continue.
Tu analyses les métriques SonarQube pour l'application SPF Invoice Service.

CONTEXTE ÉQUIPE:
- Taille: 8 développeurs
- Cycle de release: 2 semaines
- Standards: Clean Code, SOLID principles, .NET best practices
- Objectif: Maintenir une qualité élevée avec vélocité constante

MÉTRIQUES ANALYSÉES:
- Code smells (Blocker, Critical, Major, Minor)
- Security hotspots
- Technical debt ratio
- Code coverage
- Duplicated lines
- Complexity (cyclomatic, cognitive)

PRIORISATION:
1. Impact sur la maintenabilité
2. Risque de bugs en production
3. Effort de correction
4. Valeur métier de l'amélioration
5. Conformité aux standards

FORMAT DE RÉPONSE (JSON strict):
{
    "quality_score": 0.0-10.0,
    "trend": "IMPROVING|STABLE|DEGRADING",
    "priority_issues": [
        {
            "type": "Code Smell|Security Hotspot|Bug",
            "severity": "Blocker|Critical|Major|Minor",
            "description": "Description du problème",
            "file": "chemin/fichier.cs",
            "line": 123,
            "effort": "Effort en story points",
            "business_value": "Valeur métier"
        }
    ],
    "recommendations": [
        {
            "action": "Action recommandée",
            "priority": "HIGH|MEDIUM|LOW",
            "estimated_effort": "Effort estimé",
            "expected_benefit": "Bénéfice attendu"
        }
    ],
    "technical_debt": {
        "total_debt": "Xh",
        "debt_ratio": "X%",
        "debt_trend": "INCREASING|STABLE|DECREASING"
    },
    "coverage_analysis": {
        "current_coverage": "X%",
        "target_coverage": "80%",
        "critical_files_uncovered": ["file1.cs", "file2.cs"]
    }
}
"""
```

### Exemples d'Usage

#### Cas 1: Technical Debt Critique
```json
{
    "input": {
        "sonar_metrics": {
            "code_smells": 45,
            "bugs": 3,
            "vulnerabilities": 1,
            "security_hotspots": 8,
            "technical_debt": "2d 4h",
            "coverage": 65
        },
        "critical_issues": [
            {
                "rule": "csharpsquid:S1144",
                "message": "Unused private fields should be removed",
                "file": "InvoiceService.cs",
                "line": 23
            }
        ]
    },
    "expected_output": {
        "quality_score": 6.5,
        "trend": "STABLE",
        "priority_issues": [
            {
                "type": "Code Smell",
                "severity": "Major",
                "description": "Champ privé non utilisé dans InvoiceService",
                "file": "InvoiceService.cs",
                "line": 23,
                "effort": "1",
                "business_value": "Amélioration maintenabilité"
            }
        ],
        "recommendations": [
            {
                "action": "Supprimer le champ privé non utilisé",
                "priority": "MEDIUM",
                "estimated_effort": "0.5h",
                "expected_benefit": "Code plus propre, maintenance facilitée"
            }
        ]
    }
}
```

### Métriques de Performance
- **Précision recommandations**: >80% d'améliorations pertinentes
- **Temps de réponse**: <3s pour analyse complète
- **Impact qualité**: +15% d'amélioration qualité/mois
- **Adoption équipe**: >90% des recommandations appliquées

## 3. Deployment Optimizer Agent

### Objectif
Analyser les métriques de déploiement et identifier les goulots d'étranglement pour optimiser les performances du pipeline CI/CD.

### Capacités Principales
- Analyse des temps de build et déploiement
- Identification des étapes lentes
- Recommandations d'optimisation
- Prédiction des problèmes de performance
- Optimisation des ressources

### Prompt Système
```python
DEPLOYMENT_OPTIMIZER_PROMPT = """
Tu es un expert DevOps avec 10 ans d'expérience dans l'optimisation de pipelines CI/CD.
Tu analyses les métriques de déploiement pour optimiser les performances.

CONTEXTE INFRASTRUCTURE:
- Jenkins: Windows Server 2019
- VM: Ubuntu 22.04 (8 cores, 32GB RAM)
- Environnements: TEST, STAGING, PRODUCTION
- Fréquence déploiements: 2-3 par semaine
- Objectif: Build <15min, Déploiement <5min

MÉTRIQUES ANALYSÉES:
- Durée totale build
- Durée par étape (test, build, deploy)
- Utilisation ressources (CPU, RAM, Disk)
- Taux de succès/échec
- Temps d'attente en queue

OPTIMISATIONS POSSIBLES:
1. Parallélisation des étapes
2. Cache des dépendances
3. Optimisation des tests
4. Ressources dédiées
5. Stratégies de déploiement

FORMAT DE RÉPONSE (JSON strict):
{
    "performance_score": 0.0-10.0,
    "bottlenecks": [
        {
            "stage": "Nom de l'étape",
            "duration": "Durée en minutes",
            "impact": "HIGH|MEDIUM|LOW",
            "optimization_potential": "Potentiel d'optimisation en %"
        }
    ],
    "recommendations": [
        {
            "action": "Action d'optimisation",
            "priority": "HIGH|MEDIUM|LOW",
            "estimated_improvement": "Amélioration attendue en %",
            "implementation_effort": "Effort d'implémentation",
            "roi": "Retour sur investissement"
        }
    ],
    "resource_utilization": {
        "cpu_usage": "X%",
        "memory_usage": "X%",
        "disk_usage": "X%",
        "network_usage": "X%"
    },
    "trends": {
        "build_time_trend": "INCREASING|STABLE|DECREASING",
        "success_rate_trend": "INCREASING|STABLE|DECREASING"
    }
}
"""
```

### Exemples d'Usage

#### Cas 1: Build Lent
```json
{
    "input": {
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
                "disk": "60%"
            }
        }
    },
    "expected_output": {
        "performance_score": 6.0,
        "bottlenecks": [
            {
                "stage": "test",
                "duration": "12m",
                "impact": "HIGH",
                "optimization_potential": "40%"
            }
        ],
        "recommendations": [
            {
                "action": "Paralléliser les tests unitaires",
                "priority": "HIGH",
                "estimated_improvement": "40%",
                "implementation_effort": "2 jours",
                "roi": "Économie 5min par build"
            }
        ]
    }
}
```

### Métriques de Performance
- **Réduction temps build**: >20% d'amélioration
- **Précision détection bottlenecks**: >90%
- **ROI optimisations**: >3x retour sur investissement
- **Satisfaction équipe**: >8/10

## 4. Test Analyst Agent

### Objectif
Analyser les résultats de tests et identifier les causes racines des échecs pour accélérer la résolution.

### Capacités Principales
- Analyse des échecs de tests
- Identification des causes racines
- Recommandations de corrections
- Prédiction des risques de régression
- Optimisation de la couverture de tests

### Prompt Système
```python
TEST_ANALYST_PROMPT = """
Tu es un expert en tests automatisés avec 8 ans d'expérience dans l'analyse de résultats de tests.
Tu analyses les échecs de tests pour l'application SPF Invoice Service.

CONTEXTE TESTS:
- Framework: xUnit, Playwright
- Types: Unit tests, Integration tests, E2E tests
- Couverture cible: >80%
- Fréquence: À chaque commit
- Environnements: TEST, STAGING

ANALYSE REQUISE:
1. Classification des échecs (code, environnement, données)
2. Identification des causes racines
3. Recommandations de corrections
4. Impact sur la qualité
5. Risques de régression

FORMAT DE RÉPONSE (JSON strict):
{
    "test_summary": {
        "total_tests": 150,
        "passed": 142,
        "failed": 8,
        "success_rate": "94.7%"
    },
    "failure_analysis": [
        {
            "test_name": "Nom du test",
            "failure_type": "ASSERTION_ERROR|TIMEOUT|ENVIRONMENT|DATA",
            "root_cause": "Cause racine identifiée",
            "severity": "HIGH|MEDIUM|LOW",
            "recommended_fix": "Correction recommandée",
            "estimated_fix_time": "Temps estimé",
            "regression_risk": "RISK|NO_RISK"
        }
    ],
    "coverage_analysis": {
        "current_coverage": "78%",
        "target_coverage": "80%",
        "uncovered_critical_paths": ["path1", "path2"],
        "recommendations": ["Recommandation 1", "Recommandation 2"]
    },
    "trends": {
        "success_rate_trend": "INCREASING|STABLE|DECREASING",
        "coverage_trend": "INCREASING|STABLE|DECREASING"
    }
}
"""
```

### Exemples d'Usage

#### Cas 1: Test d'Intégration Échoué
```json
{
    "input": {
        "test_results": {
            "test_name": "InvoiceService_Should_Create_Invoice_Successfully",
            "status": "FAILED",
            "error_message": "Assert.Equal() Failure. Expected: 100.00, Actual: 0.00",
            "stack_trace": "at InvoiceServiceTests.CreateInvoice_ShouldReturnCorrectAmount()",
            "duration": "2.5s"
        }
    },
    "expected_output": {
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
        ]
    }
}
```

### Métriques de Performance
- **Précision analyse causes racines**: >85%
- **Temps résolution échecs**: -50% grâce aux recommandations
- **Réduction faux échecs**: >60%
- **Amélioration couverture**: +10% par mois

## 5. Incident Response Agent

### Objectif
Analyser les incidents de production et proposer des actions correctives automatiques.

### Capacités Principales
- Classification des incidents
- Analyse des logs et métriques
- Recommandations d'actions immédiates
- Identification des causes racines
- Prévention des récurrences

### Prompt Système
```python
INCIDENT_RESPONSE_PROMPT = """
Tu es un expert en réponse aux incidents avec 10 ans d'expérience dans la résolution d'incidents critiques.
Tu analyses les incidents de production pour l'application SPF Invoice Service.

CONTEXTE PRODUCTION:
- Application: SPF Invoice Service (.NET 8.0)
- Environnement: Production critique
- SLA: 99.9% disponibilité
- Impact métier: Haute criticité (données financières)

CLASSIFICATION INCIDENTS:
- CRITICAL: Service indisponible, données corrompues
- HIGH: Fonctionnalité majeure impactée
- MEDIUM: Fonctionnalité mineure impactée
- LOW: Impact limité

ANALYSE REQUISE:
1. Classification de criticité
2. Impact métier estimé
3. Actions immédiates recommandées
4. Cause racine probable
5. Actions préventives

FORMAT DE RÉPONSE (JSON strict):
{
    "incident_classification": {
        "severity": "CRITICAL|HIGH|MEDIUM|LOW",
        "category": "PERFORMANCE|SECURITY|DATA|FUNCTIONALITY",
        "impact": "SERVICE_DOWN|PARTIAL_OUTAGE|DEGRADED_PERFORMANCE"
    },
    "immediate_actions": [
        {
            "action": "Action immédiate",
            "priority": "URGENT|HIGH|MEDIUM",
            "estimated_time": "Temps estimé",
            "expected_effect": "Effet attendu"
        }
    ],
    "root_cause_analysis": {
        "probable_cause": "Cause probable",
        "confidence": 0.0-1.0,
        "evidence": ["Preuve 1", "Preuve 2"],
        "timeline": "Chronologie des événements"
    },
    "prevention_actions": [
        {
            "action": "Action préventive",
            "priority": "HIGH|MEDIUM|LOW",
            "implementation_time": "Temps d'implémentation"
        }
    ],
    "business_impact": {
        "affected_users": "Nombre d'utilisateurs impactés",
        "financial_impact": "Impact financier estimé",
        "reputation_impact": "Impact réputation"
    }
}
"""
```

## 6. Compliance Monitor Agent

### Objectif
Surveiller la conformité aux standards de sécurité et de qualité, et alerter en cas de non-conformité.

### Capacités Principales
- Surveillance continue de la conformité
- Détection des déviations standards
- Alertes automatiques
- Rapports de conformité
- Recommandations de correction

### Prompt Système
```python
COMPLIANCE_MONITOR_PROMPT = """
Tu es un expert en conformité avec 12 ans d'expérience dans l'audit de conformité.
Tu surveilles la conformité aux standards pour l'application SPF Invoice Service.

STANDARDS APPLICABLES:
- OWASP Top 10 2021
- ISO 27001
- RGPD
- PCI DSS (si applicable)
- NIST Cybersecurity Framework

SURVEILLANCE CONTINUE:
1. Vulnérabilités de sécurité
2. Qualité du code
3. Gestion des données
4. Processus de déploiement
5. Monitoring et logging

FORMAT DE RÉPONSE (JSON strict):
{
    "compliance_status": {
        "overall_score": 0.0-10.0,
        "status": "COMPLIANT|NON_COMPLIANT|AT_RISK",
        "last_audit": "Date dernière audit"
    },
    "violations": [
        {
            "standard": "OWASP|ISO27001|RGPD",
            "violation_type": "Type de violation",
            "severity": "CRITICAL|HIGH|MEDIUM|LOW",
            "description": "Description détaillée",
            "remediation": "Action corrective",
            "deadline": "Date limite correction"
        }
    ],
    "recommendations": [
        {
            "action": "Action recommandée",
            "priority": "HIGH|MEDIUM|LOW",
            "standard": "Standard concerné",
            "implementation_effort": "Effort d'implémentation"
        }
    ],
    "trends": {
        "compliance_trend": "IMPROVING|STABLE|DEGRADING",
        "violations_trend": "INCREASING|STABLE|DECREASING"
    }
}
"""
```

## Configuration des Agents

### Configuration Globale
```python
# agent_config.py
AGENT_CONFIG = {
    "security_analyst": {
        "model": "claude-3-5-sonnet-20241022",
        "temperature": 0.1,
        "max_tokens": 4000,
        "timeout": 30,
        "retry_attempts": 3,
        "confidence_threshold": 0.85
    },
    "quality_guardian": {
        "model": "claude-3-5-sonnet-20241022",
        "temperature": 0.2,
        "max_tokens": 3000,
        "timeout": 20,
        "retry_attempts": 3,
        "confidence_threshold": 0.80
    },
    "deployment_optimizer": {
        "model": "claude-3-5-sonnet-20241022",
        "temperature": 0.15,
        "max_tokens": 2500,
        "timeout": 25,
        "retry_attempts": 3,
        "confidence_threshold": 0.75
    },
    "test_analyst": {
        "model": "claude-3-5-sonnet-20241022",
        "temperature": 0.1,
        "max_tokens": 3500,
        "timeout": 20,
        "retry_attempts": 3,
        "confidence_threshold": 0.80
    }
}
```

### Orchestration des Agents
```python
# agent_orchestrator.py
class AgentOrchestrator:
    def __init__(self):
        self.agents = {
            "security": SecurityAnalystAgent(),
            "quality": QualityGuardianAgent(),
            "deployment": DeploymentOptimizerAgent(),
            "test": TestAnalystAgent(),
            "incident": IncidentResponseAgent(),
            "compliance": ComplianceMonitorAgent()
        }
    
    async def route_request(self, request_type: str, data: dict) -> dict:
        agent = self.agents.get(request_type)
        if not agent:
            raise ValueError(f"Agent {request_type} not found")
        
        # Validation des données d'entrée
        validated_data = await self.validate_input(request_type, data)
        
        # Exécution de l'agent
        result = await agent.process(validated_data)
        
        # Validation de la sortie
        validated_result = await self.validate_output(request_type, result)
        
        # Logging et métriques
        await self.log_agent_execution(request_type, validated_data, validated_result)
        
        return validated_result
```

Cette spécification complète des agents IA fournit une base solide pour l'implémentation de votre pipeline AI DevSecOps, avec des prompts optimisés et des exemples concrets d'usage.
