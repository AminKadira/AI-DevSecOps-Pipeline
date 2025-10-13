# Exemples de Prompts - AI DevSecOps Pipeline

## Vue d'Ensemble des Prompts

### Structure des Prompts
```
┌─────────────────────────────────────────────────────────────┐
│                    Prompt System                            │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Context     │  │ Instructions│  │ Examples    │        │
│  │ Application │  │ Spécifiques │  │ Concrets    │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Constraints │  │ Output      │  │ Validation  │        │
│  │ Sécurité    │  │ Format      │  │ Rules      │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## 1. Security Analyst Agent

### Prompt Principal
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

#### Exemple 1: CVE Critical (.NET Framework)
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
    "related_cves": ["CVE-2024-1111", "CVE-2024-2222"]
  }
}
```

#### Exemple 2: False Positive (Dépendance non utilisée)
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

#### Exemple 3: Needs Review (Contexte ambigu)
```json
{
  "input": {
    "cve_id": "CVE-2024-9999",
    "cvss_score": 6.2,
    "affected_components": ["System.Net.Http"],
    "code_context": "HTTP client utilisé pour appels API externes",
    "environment": "Production avec proxy corporate"
  },
  "expected_output": {
    "classification": "NEEDS_REVIEW",
    "confidence_score": 0.65,
    "reasoning": "Vulnérabilité HTTP client, mais contexte proxy corporate peut atténuer le risque. Nécessite analyse approfondie de la configuration réseau.",
    "recommended_action": "Review manuelle par équipe sécurité + analyse configuration proxy",
    "estimated_fix_time": "8",
    "business_impact": "Potentiel accès non autorisé aux APIs externes"
  }
}
```

### Prompts Spécialisés

#### Prompt pour Analyse de Code
```python
CODE_ANALYSIS_PROMPT = """
Analyse ce code source pour détecter des vulnérabilités de sécurité.

CODE À ANALYSER:
{code_snippet}

CONTEXTE:
- Fichier: {file_path}
- Ligne: {line_number}
- Fonction: {function_name}
- CVE détectée: {cve_id}

FOCUS SÉCURITÉ:
1. Injection (SQL, NoSQL, Command, LDAP)
2. Broken Authentication
3. Sensitive Data Exposure
4. XML External Entities (XXE)
5. Broken Access Control
6. Security Misconfiguration
7. Cross-Site Scripting (XSS)
8. Insecure Deserialization
9. Using Components with Known Vulnerabilities
10. Insufficient Logging & Monitoring

RÉPONSE ATTENDUE:
{
    "vulnerability_type": "Type de vulnérabilité",
    "severity": "LOW|MEDIUM|HIGH|CRITICAL",
    "exploitability": "Facile|Modéré|Difficile|Impossible",
    "impact": "Impact sur l'application",
    "fix_recommendation": "Recommandation de correction",
    "code_example": "Exemple de code sécurisé"
}
"""
```

#### Prompt pour Analyse de Dépendances
```python
DEPENDENCY_ANALYSIS_PROMPT = """
Analyse cette dépendance pour évaluer le risque de sécurité.

DÉPENDANCE:
- Nom: {package_name}
- Version: {package_version}
- CVE: {cve_id}
- CVSS: {cvss_score}

CONTEXTE UTILISATION:
- Usage: {usage_context}
- Fréquence: {usage_frequency}
- Données traitées: {data_type}

ÉVALUATION REQUISE:
1. La dépendance est-elle réellement utilisée ?
2. L'usage actuel expose-t-il la vulnérabilité ?
3. Existe-t-il des alternatives sécurisées ?
4. Quel est l'effort de migration ?

RÉPONSE ATTENDUE:
{
    "is_used": true/false,
    "usage_risk": "LOW|MEDIUM|HIGH|CRITICAL",
    "exposure_likelihood": "Très faible|Faible|Modéré|Élevé",
    "migration_effort": "Faible|Modéré|Élevé|Très élevé",
    "alternative_packages": ["alt1", "alt2"],
    "immediate_action": "Action immédiate recommandée"
}
"""
```

## 2. Quality Guardian Agent

### Prompt Principal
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

#### Exemple 1: Qualité Faible
```json
{
  "input": {
    "sonar_metrics": {
      "code_smells": 45,
      "bugs": 3,
      "vulnerabilities": 1,
      "security_hotspots": 8,
      "technical_debt": "2d 4h",
      "coverage": 65,
      "duplicated_lines": 5.2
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
  },
  "expected_output": {
    "quality_score": 6.5,
    "trend": "STABLE",
    "priority_issues": [
      {
        "type": "Code Smell",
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
}
```

#### Exemple 2: Qualité Excellente
```json
{
  "input": {
    "sonar_metrics": {
      "code_smells": 5,
      "bugs": 0,
      "vulnerabilities": 0,
      "security_hotspots": 1,
      "technical_debt": "2h",
      "coverage": 85,
      "duplicated_lines": 1.2
    }
  },
  "expected_output": {
    "quality_score": 9.2,
    "trend": "IMPROVING",
    "priority_issues": [],
    "recommendations": [
      {
        "action": "Maintenir les standards de qualité actuels",
        "priority": "LOW",
        "estimated_effort": "0h",
        "expected_benefit": "Préservation de la qualité"
      }
    ],
    "technical_debt": {
      "total_debt": "2h",
      "debt_ratio": "3%",
      "debt_trend": "DECREASING"
    },
    "coverage_analysis": {
      "current_coverage": "85%",
      "target_coverage": "80%",
      "critical_files_uncovered": []
    }
  }
}
```

### Prompts Spécialisés

#### Prompt pour Analyse de Complexité
```python
COMPLEXITY_ANALYSIS_PROMPT = """
Analyse la complexité de ce code et propose des améliorations.

CODE À ANALYSER:
{code_snippet}

MÉTRIQUES:
- Complexité cyclomatique: {cyclomatic_complexity}
- Complexité cognitive: {cognitive_complexity}
- Nombre de lignes: {lines_of_code}
- Nombre de paramètres: {parameter_count}

STANDARDS:
- Complexité cyclomatique max: 10
- Complexité cognitive max: 15
- Paramètres max: 4

RÉPONSE ATTENDUE:
{
    "complexity_assessment": "FAIBLE|MODÉRÉE|ÉLEVÉE|CRITIQUE",
    "refactoring_opportunities": [
        {
            "type": "Extract Method|Extract Class|Simplify Conditional",
            "description": "Description de l'amélioration",
            "effort": "Faible|Modéré|Élevé",
            "benefit": "Bénéfice attendu"
        }
    ],
    "code_examples": {
        "before": "Code actuel",
        "after": "Code amélioré"
    }
}
"""
```

#### Prompt pour Analyse de Couverture
```python
COVERAGE_ANALYSIS_PROMPT = """
Analyse la couverture de tests et identifie les zones critiques non couvertes.

MÉTRIQUES COUVERTURE:
- Couverture globale: {total_coverage}%
- Couverture branches: {branch_coverage}%
- Couverture lignes: {line_coverage}%

FICHIERS NON COUVERTS:
{uncovered_files}

FONCTIONS CRITIQUES:
{critical_functions}

RÉPONSE ATTENDUE:
{
    "coverage_assessment": "EXCELLENTE|BONNE|MOYENNE|FAIBLE",
    "critical_gaps": [
        {
            "file": "chemin/fichier.cs",
            "function": "nom_fonction",
            "risk_level": "LOW|MEDIUM|HIGH|CRITICAL",
            "test_recommendation": "Type de test recommandé"
        }
    ],
    "test_strategy": {
        "unit_tests": ["fonction1", "fonction2"],
        "integration_tests": ["scenario1", "scenario2"],
        "priority_order": ["critique", "important", "optionnel"]
    }
}
"""
```

## 3. Deployment Optimizer Agent

### Prompt Principal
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

#### Exemple 1: Build Lent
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
        "disk": "60%",
        "network": "25%"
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
}
```

#### Exemple 2: Performance Excellente
```json
{
  "input": {
    "build_metrics": {
      "total_duration": "8m",
      "stages": {
        "checkout": "30s",
        "build": "3m",
        "test": "3m",
        "security_scan": "1m",
        "deploy": "30s"
      },
      "resource_usage": {
        "cpu": "85%",
        "memory": "60%",
        "disk": "40%",
        "network": "30%"
      }
    }
  },
  "expected_output": {
    "performance_score": 9.5,
    "bottlenecks": [],
    "recommendations": [
      {
        "action": "Maintenir les optimisations actuelles",
        "priority": "LOW",
        "estimated_improvement": "0%",
        "implementation_effort": "0 jour",
        "roi": "Préservation des performances"
      }
    ],
    "resource_utilization": {
      "cpu_usage": "85%",
      "memory_usage": "60%",
      "disk_usage": "40%",
      "network_usage": "30%"
    },
    "trends": {
      "build_time_trend": "STABLE",
      "success_rate_trend": "INCREASING"
    }
  }
}
```

## 4. Test Analyst Agent

### Prompt Principal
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

#### Exemple 1: Test d'Intégration Échoué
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

#### Exemple 2: Test E2E Timeout
```json
{
  "input": {
    "test_results": {
      "test_name": "E2E_User_Can_Create_Invoice",
      "status": "FAILED",
      "error_message": "Timeout waiting for element to be visible",
      "stack_trace": "at PlaywrightTest.UserCanCreateInvoice()",
      "duration": "30s"
    }
  },
  "expected_output": {
    "failure_analysis": [
      {
        "test_name": "E2E_User_Can_Create_Invoice",
        "failure_type": "TIMEOUT",
        "root_cause": "Élément UI non visible, possible problème de performance ou changement d'interface",
        "severity": "MEDIUM",
        "recommended_fix": "Augmenter timeout ou vérifier sélecteur d'élément",
        "estimated_fix_time": "2h",
        "regression_risk": "NO_RISK"
      }
    ]
  }
}
```

## 5. Prompts de Validation et Test

### Prompt de Validation de Réponse
```python
RESPONSE_VALIDATION_PROMPT = """
Valide cette réponse d'agent IA selon les critères de qualité.

RÉPONSE À VALIDER:
{ai_response}

CRITÈRES DE VALIDATION:
1. Format JSON valide
2. Champs requis présents
3. Valeurs dans les plages attendues
4. Cohérence logique
5. Absence de contenu malveillant

VALIDATION REQUISE:
{
    "is_valid": true/false,
    "validation_errors": ["erreur1", "erreur2"],
    "confidence_assessment": "CONFIDENT|UNCERTAIN|SUSPICIOUS",
    "recommendations": ["recommandation1", "recommandation2"]
}
"""
```

### Prompt de Test de Cohérence
```python
CONSISTENCY_TEST_PROMPT = """
Teste la cohérence de cette décision IA avec l'historique des décisions similaires.

DÉCISION ACTUELLE:
{current_decision}

HISTORIQUE SIMILAIRE:
{historical_decisions}

TEST DE COHÉRENCE:
1. Classification cohérente avec l'historique
2. Score de confiance dans la plage attendue
3. Raisonnement logique et cohérent
4. Actions recommandées appropriées

RÉPONSE:
{
    "consistency_score": 0.0-1.0,
    "inconsistencies": ["incohérence1", "incohérence2"],
    "confidence_adjustment": "+/-X%",
    "recommendation": "ACCEPT|REVIEW|REJECT"
}
"""
```

## 6. Prompts de Debugging et Amélioration

### Prompt de Debugging
```python
DEBUGGING_PROMPT = """
Debug cette décision IA qui semble incorrecte.

DÉCISION PROBLÉMATIQUE:
{problematic_decision}

CONTEXTE:
{context}

PROBLÈMES IDENTIFIÉS:
{identified_issues}

ANALYSE REQUISE:
1. Identification de la cause racine
2. Vérification de la logique
3. Suggestions d'amélioration
4. Tests de validation

RÉPONSE:
{
    "root_cause": "Cause racine identifiée",
    "logic_errors": ["erreur1", "erreur2"],
    "improvement_suggestions": ["suggestion1", "suggestion2"],
    "validation_tests": ["test1", "test2"]
}
"""
```

### Prompt d'Amélioration Continue
```python
IMPROVEMENT_PROMPT = """
Analyse les performances de cet agent IA et propose des améliorations.

MÉTRIQUES DE PERFORMANCE:
{performance_metrics}

FEEDBACK UTILISATEURS:
{user_feedback}

HISTORIQUE DES DÉCISIONS:
{decision_history}

AMÉLIORATIONS POSSIBLES:
1. Optimisation des prompts
2. Ajustement des seuils
3. Amélioration de la logique
4. Enrichissement du contexte

RÉPONSE:
{
    "performance_assessment": "EXCELLENT|GOOD|FAIR|POOR",
    "improvement_areas": ["zone1", "zone2"],
    "prompt_optimizations": ["optimisation1", "optimisation2"],
    "threshold_adjustments": {
        "confidence_threshold": "nouvelle_valeur",
        "auto_action_threshold": "nouvelle_valeur"
    },
    "implementation_priority": "HIGH|MEDIUM|LOW"
}
"""
```

Ces exemples de prompts fournissent une base solide pour optimiser les performances de vos agents IA et assurer des réponses cohérentes et de qualité dans votre pipeline DevSecOps.
