# Guide d'Utilisation - Jenkinsfile DevSecOps

## Vue d'Ensemble

Ce Jenkinsfile implémente un pipeline CI/CD complet avec analyse de sécurité automatisée et préparation pour l'intégration d'agents IA (Phase 2.0).

## Structure du Pipeline

### Phase 1 : Préparation
- **Initialization** : Vérification des prérequis et configuration
- **Checkout** : Récupération du code source depuis Git

### Phase 2 : Build & Tests
- **Restore Dependencies** : Restauration des packages .NET
- **Build** : Compilation du projet .NET 8.0
- **Unit Tests** : Exécution des tests unitaires avec couverture
- **Integration Tests** : Tests d'intégration

### Phase 3 : Analyse de Sécurité (Parallèle)
- **SonarQube SAST** : Analyse statique de code
- **OWASP Dependency Check** : Scan des vulnérabilités des dépendances
- **GitLeaks** : Détection de secrets dans le code
- **Container Security Scan** : Scan de sécurité des images Docker avec Trivy

### Phase 4 : Analyse IA (Phase 2.0 - Optionnelle)
- **AI Security Analysis** : Triage intelligent des CVEs avec Claude 3.5 Sonnet
- **AI Quality Analysis** : Recommandations d'amélioration de qualité

### Phase 5 : Déploiement
- **Build Docker Image** : Construction de l'image Docker
- **Push Docker Image** : Push vers le registry
- **Deploy to TEST** : Déploiement environnement de test
- **E2E Tests** : Tests end-to-end avec Playwright
- **Deploy to STAGING** : Déploiement staging (avec approbation manuelle)
- **Deploy to PRODUCTION** : Déploiement production avec stratégie Blue/Green

### Phase 6 : Reporting
- **Collect Metrics** : Collecte et envoi vers InfluxDB
- **Generate Reports** : Génération des rapports consolidés

## Configuration Requise

### 1. Variables d'Environnement Jenkins

Configurer dans `Jenkins > Manage Jenkins > Configure System > Global Properties`:

```bash
# Configuration de base
PROJECT_NAME=SPF-Invoice-Service
DOTNET_VERSION=8.0

# Docker Registry
DOCKER_REGISTRY=registry.company.local

# SonarQube
SONAR_HOST_URL=http://sonarqube:9000

# InfluxDB
INFLUX_URL=http://influxdb:8086
INFLUX_ORG=devsecops
INFLUX_BUCKET=metrics

# AI Orchestrator (Phase 2.0)
AI_ORCHESTRATOR_URL=http://ai-orchestrator:8000
```

### 2. Credentials Jenkins

Configurer dans `Jenkins > Manage Jenkins > Manage Credentials`:

| ID | Type | Description |
|----|------|-------------|
| `sonar-token` | Secret text | Token SonarQube |
| `influx-token` | Secret text | Token InfluxDB |
| `ai-api-token` | Secret text | Token API IA (Phase 2.0) |
| `docker-registry-credentials` | Username/Password | Credentials Docker Registry |

### 3. Outils Requis

Installer sur l'agent Jenkins :

```bash
# .NET SDK 8.0
wget https://dot.net/v1/dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh --version 8.0

# Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# SonarScanner for .NET
dotnet tool install --global dotnet-sonarscanner

# OWASP Dependency Check
wget https://github.com/jeremylong/DependencyCheck/releases/download/v8.0.0/dependency-check-8.0.0-release.zip
unzip dependency-check-8.0.0-release.zip -d /opt/dependency-check

# GitLeaks
wget https://github.com/gitleaks/gitleaks/releases/download/v8.18.0/gitleaks_8.18.0_linux_x64.tar.gz
tar -xzf gitleaks_8.18.0_linux_x64.tar.gz -C /usr/local/bin

# Trivy
wget https://github.com/aquasecurity/trivy/releases/download/v0.47.0/trivy_0.47.0_Linux-64bit.tar.gz
tar -xzf trivy_0.47.0_Linux-64bit.tar.gz -C /usr/local/bin

# Playwright (pour tests E2E)
npm install -g playwright
npx playwright install-deps
```

## Utilisation

### 1. Démarrage Manuel

Dans Jenkins, créer un nouveau pipeline :

1. `New Item` → `Pipeline`
2. Nom : `SPF-Invoice-Service-Pipeline`
3. Dans `Pipeline` → `Definition` : choisir `Pipeline script from SCM`
4. SCM : `Git`
5. Repository URL : `https://gitlab.company.local/spf/invoice-service.git`
6. Script Path : `Jenkinsfile`

### 2. Paramètres du Build

Le pipeline accepte les paramètres suivants :

#### DEPLOY_ENVIRONMENT
- **Type** : Choice
- **Valeurs** : TEST, STAGING, PRODUCTION
- **Description** : Environnement cible de déploiement

#### SKIP_TESTS
- **Type** : Boolean
- **Default** : false
- **Description** : Ignorer les tests (déconseillé en production)

#### SKIP_SECURITY_SCAN
- **Type** : Boolean
- **Default** : false
- **Description** : Ignorer les scans de sécurité (déconseillé)

#### ENABLE_AI_ANALYSIS
- **Type** : Boolean
- **Default** : false
- **Description** : Activer l'analyse IA (Phase 2.0)

### 3. Exemple de Déclenchement

#### Via l'interface Jenkins

```
1. Ouvrir le job "SPF-Invoice-Service-Pipeline"
2. Cliquer sur "Build with Parameters"
3. Sélectionner les paramètres :
   - DEPLOY_ENVIRONMENT: TEST
   - SKIP_TESTS: false
   - SKIP_SECURITY_SCAN: false
   - ENABLE_AI_ANALYSIS: false
4. Cliquer sur "Build"
```

#### Via API Jenkins

```bash
# Build vers TEST
curl -X POST http://jenkins:8080/job/SPF-Invoice-Service-Pipeline/buildWithParameters \
  --user admin:token \
  --data "DEPLOY_ENVIRONMENT=TEST" \
  --data "SKIP_TESTS=false" \
  --data "SKIP_SECURITY_SCAN=false" \
  --data "ENABLE_AI_ANALYSIS=false"
```

#### Via GitLab Webhook

Configurer dans GitLab :
1. `Settings` → `Webhooks`
2. URL : `http://jenkins:8080/project/SPF-Invoice-Service-Pipeline`
3. Trigger : `Push events`, `Merge request events`
4. Secret token : `<jenkins-webhook-token>`

## Workflows Recommandés

### Workflow 1 : Développement (Feature Branch)

```yaml
Déclencheur: Push sur feature/*
Environnement: TEST
Tests: Activés
Sécurité: Activée
IA: Désactivée
Déploiement: Automatique vers TEST
```

### Workflow 2 : Pull Request / Merge Request

```yaml
Déclencheur: Création/Update MR
Environnement: TEST
Tests: Activés
Sécurité: Activée
IA: Activée (si disponible)
Déploiement: Aucun
Validation: Quality Gate doit passer
```

### Workflow 3 : Staging

```yaml
Déclencheur: Push sur develop
Environnement: STAGING
Tests: Activés (complets)
Sécurité: Activée
IA: Activée
Déploiement: Manuel (approbation requise)
```

### Workflow 4 : Production

```yaml
Déclencheur: Tag de version (v*.*.*)
Environnement: PRODUCTION
Tests: Activés (complets + smoke tests)
Sécurité: Activée (aucune vulnérabilité critique tolérée)
IA: Activée
Déploiement: Manuel avec approbation double
Stratégie: Blue/Green
Rollback: Automatique si échec
```

## Gestion des Erreurs

### Échec des Tests

```
⚠️ Action : Build marqué comme UNSTABLE
📧 Notification : Email équipe dev
🎯 Recommandation : Corriger avant merge
```

### Vulnérabilités Critiques Détectées

```
❌ Action : Build échoue
🚨 Notification : Email équipe sécurité
🎫 Action automatique : Création ticket Jira (si IA activée)
🔒 Blocage : Déploiement impossible
```

### Échec Quality Gate SonarQube

```
⚠️ Action : Build marqué comme UNSTABLE
📊 Rapport : Lien vers SonarQube
💡 Recommandation : Résoudre issues bloquantes
```

### Secrets Détectés (GitLeaks)

```
❌ Action : Build échoue immédiatement
🚨 Alerte : Notification équipe sécurité
🔐 Action requise : Rotation des secrets
📝 Audit : Entrée dans l'audit trail
```

## Métriques et Monitoring

### Métriques Collectées

Les métriques suivantes sont envoyées vers InfluxDB :

```json
{
  "build_metrics": {
    "project": "SPF-Invoice-Service",
    "build_number": 123,
    "duration": 1200,
    "status": "SUCCESS",
    "branch": "main",
    "commit": "abc1234"
  },
  "quality_metrics": {
    "coverage": 82.5,
    "code_smells": 12,
    "bugs": 2,
    "vulnerabilities": 1,
    "quality_score": 8.5
  },
  "security_metrics": {
    "total_vulnerabilities": 8,
    "critical": 2,
    "high": 3,
    "medium": 3,
    "low": 0
  },
  "ai_metrics": {
    "enabled": true,
    "real_threats": 2,
    "false_positives": 5,
    "needs_review": 1,
    "avg_confidence": 0.87
  }
}
```

### Dashboards Grafana

Créer les dashboards suivants :

1. **Pipeline Overview**
   - Nombre de builds par jour
   - Taux de succès
   - Durée moyenne des builds
   - Tendance de qualité

2. **Security Dashboard**
   - Vulnérabilités par sévérité
   - Évolution dans le temps
   - Temps de correction moyen
   - Ratio REAL_THREAT/FALSE_POSITIVE (IA)

3. **Quality Dashboard**
   - Évolution du score de qualité
   - Couverture de tests
   - Dette technique
   - Code smells

4. **AI Performance** (Phase 2.0)
   - Temps de réponse IA
   - Score de confiance moyen
   - Taux de précision
   - Coûts API

## Intégration Phase 2.0 - Agents IA

### Activation des Agents IA

1. **Prérequis**
   - AI Orchestrator déployé et accessible
   - Token API configuré dans Jenkins credentials
   - Variable `AI_ENABLED=true` dans environment

2. **Configuration**

```groovy
environment {
    AI_ORCHESTRATOR_URL = 'http://ai-orchestrator:8000'
    AI_API_TOKEN = credentials('ai-api-token')
    AI_ENABLED = 'true'
}

parameters {
    booleanParam(
        name: 'ENABLE_AI_ANALYSIS',
        defaultValue: true,
        description: 'Activer l\'analyse IA'
    )
}
```

3. **Agents Disponibles**

#### Security Analyst Agent
```groovy
def securityResults = aiSecurityAnalysis([
    cve_id: "CVE-2024-1234",
    cvss_score: 9.8,
    affected_components: ["System.Text.Json"],
    code_context: anonymizedCode,
    environment: "PRODUCTION",
    data_sensitivity: "CONFIDENTIAL"
])

// Résultat
{
    "classification": "REAL_THREAT",
    "confidence_score": 0.95,
    "risk_level": "CRITICAL",
    "reasoning": "...",
    "recommended_action": "Mise à jour immédiate",
    "estimated_fix_time": "4h",
    "business_impact": "Exposition données financières"
}
```

#### Quality Guardian Agent
```groovy
def qualityResults = aiQualityAnalysis([
    sonar_metrics: readSonarMetrics(),
    project_info: [
        name: PROJECT_NAME,
        language: "C#",
        team_size: 8
    ]
])

// Résultat
{
    "quality_score": 8.5,
    "trend": "IMPROVING",
    "priority_issues": [...],
    "recommendations": [...],
    "estimated_effort": "3 story points"
}
```

#### Deployment Optimizer Agent
```groovy
def deploymentAnalysis = aiDeploymentOptimization([
    build_metrics: [...],
    deployment_info: [...]
])

// Résultat
{
    "bottlenecks": ["Tests d'intégration lents"],
    "recommendations": ["Paralléliser les tests"],
    "estimated_improvement": "30% durée build"
}
```

## Dépannage

### Problème : SonarQube Analysis Failed

```bash
# Vérifier la connexion
curl -u admin:admin http://sonarqube:9000/api/system/health

# Vérifier le token
curl -u ${SONAR_TOKEN}: http://sonarqube:9000/api/authentication/validate

# Logs SonarScanner
cat .sonarqube/out/.sonar/sonar-scanner.log
```

### Problème : OWASP Dependency Check Timeout

```bash
# Augmenter le timeout
timeout: time: 2, unit: 'HOURS'

# Exclure des répertoires
--exclude "**/node_modules/**" --exclude "**/tests/**"
```

### Problème : Docker Build Failed

```bash
# Vérifier l'espace disque
df -h

# Nettoyer les images
docker system prune -a -f

# Vérifier le Dockerfile
docker build --no-cache -t test .
```

### Problème : AI Orchestrator Unreachable

```bash
# Vérifier le service
curl http://ai-orchestrator:8000/health

# Vérifier les logs
docker logs ai-orchestrator

# Tester l'authentification
curl -H "Authorization: Bearer ${AI_API_TOKEN}" \
  http://ai-orchestrator:8000/api/v1/health
```

## Sécurité

### Bonnes Pratiques

1. **Credentials**
   - ✅ Utiliser Jenkins Credentials Store
   - ✅ Rotation régulière des tokens
   - ❌ Jamais de secrets en clair dans le code

2. **Anonymisation**
   - ✅ Anonymiser les données avant envoi à l'IA
   - ✅ Valider les entrées/sorties
   - ✅ Logger toutes les requêtes IA (audit trail)

3. **Quality Gates**
   - ✅ Bloquer si vulnérabilités critiques
   - ✅ Bloquer si couverture < 80%
   - ✅ Bloquer si secrets détectés

4. **Approbations**
   - ✅ Approbation manuelle pour STAGING
   - ✅ Double approbation pour PRODUCTION
   - ✅ Timeout d'approbation : 24h

## Support et Documentation

### Ressources

- **Documentation projet** : `./ai-devsecops-docs/`
- **Architecture** : `./ai-devsecops-docs/ARCHITECTURE.md`
- **Sécurité** : `./ai-devsecops-docs/SECURITY-GUIDELINES.md`
- **APIs** : `./ai-devsecops-docs/APIS-ENDPOINTS.md`

### Contacts

- **DevOps Lead** : devops@company.com
- **Security Team** : security@company.com
- **Support Jenkins** : jenkins-support@company.com

## Feuille de Route

### Phase 1.0 (Actuelle)
- ✅ Pipeline CI/CD de base
- ✅ Tests automatisés
- ✅ Analyse de sécurité (SonarQube, OWASP, GitLeaks)
- ✅ Déploiement multi-environnements
- ✅ Métriques et reporting

### Phase 2.0 (À venir - 3 mois)
- 🚧 Intégration agents IA
- 🚧 Triage intelligent CVEs
- 🚧 Recommandations qualité automatiques
- 🚧 Optimisation déploiements
- 🚧 Actions automatisées (PRs, tickets)

### Phase 3.0 (Futur)
- 📋 Analyse prédictive des incidents
- 📋 Auto-healing automatique
- 📋 Optimisation continue par IA
- 📋 Génération de tests par IA
