# Intégration Jenkins - AI DevSecOps Pipeline

## Vue d'Ensemble de l'Intégration

### Architecture Jenkins + IA
```
┌─────────────────────────────────────────────────────────────┐
│                    Jenkins Pipeline                        │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Build       │  │ Security    │  │ Quality     │        │
│  │ Stage       │  │ Analysis    │  │ Analysis    │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│         │                    │                    │        │
│         ▼                    ▼                    ▼        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ SonarQube   │  │ AI          │  │ AI          │        │
│  │ OWASP DC    │  │ Security    │  │ Quality     │        │
│  │ GitLeaks    │  │ Agent       │  │ Agent       │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Deploy      │  │ AI          │  │ Notify     │        │
│  │ Stage       │  │ Deployment  │  │ Team       │        │
│  │             │  │ Optimizer   │  │            │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## 1. Shared Library Structure

### Organisation des Fichiers
```
jenkins-shared-library/
├── src/
│   └── com/
│       └── company/
│           └── devsecops/
│               ├── AISecurityAnalysis.groovy
│               ├── AIQualityAnalysis.groovy
│               ├── AIDeploymentOptimization.groovy
│               ├── AIOrchestratorClient.groovy
│               ├── DataAnonymizer.groovy
│               └── MetricsCollector.groovy
├── vars/
│   ├── aiSecurityAnalysis.groovy
│   ├── aiQualityAnalysis.groovy
│   ├── aiDeploymentOptimization.groovy
│   ├── aiTestAnalysis.groovy
│   └── sendMetricsToInflux.groovy
├── resources/
│   ├── prompts/
│   │   ├── security_analyst_prompt.txt
│   │   ├── quality_guardian_prompt.txt
│   │   └── deployment_optimizer_prompt.txt
│   └── config/
│       ├── ai_config.json
│       └── anonymization_rules.json
└── test/
    ├── AISecurityAnalysisTest.groovy
    ├── AIQualityAnalysisTest.groovy
    └── AIOrchestratorClientTest.groovy
```

## 2. Client AI Orchestrator

### AISecurityAnalysis.groovy
```groovy
package com.company.devsecops

import groovy.json.JsonBuilder
import groovy.json.JsonSlurper
import groovy.transform.Field

@Field
private final String AI_ORCHESTRATOR_URL = System.getenv('AI_ORCHESTRATOR_URL') ?: 'http://ai-orchestrator:8000'
@Field
private final String AI_API_TOKEN = System.getenv('AI_API_TOKEN') ?: ''

class AISecurityAnalysis {
    
    /**
     * Analyse une vulnérabilité de sécurité avec l'IA
     * @param cveData Données de la CVE à analyser
     * @return Résultat de l'analyse IA
     */
    static Map analyzeCVE(Map cveData) {
        try {
            // Anonymisation des données sensibles
            Map anonymizedData = DataAnonymizer.anonymizeSecurityData(cveData)
            
            // Préparation de la requête
            Map request = [
                cve_id: cveData.cve_id,
                cvss_score: cveData.cvss_score,
                affected_components: cveData.affected_components,
                code_context: anonymizedData.code_context,
                environment: cveData.environment ?: 'PRODUCTION',
                data_sensitivity: cveData.data_sensitivity ?: 'CONFIDENTIAL',
                historical_data: cveData.historical_data ?: [:],
                metadata: [
                    build_id: env.BUILD_ID,
                    commit_hash: env.GIT_COMMIT,
                    timestamp: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'"),
                    user: 'jenkins-bot'
                ]
            ]
            
            // Appel API IA
            Map response = AIOrchestratorClient.post('/security/analyze', request)
            
            // Validation de la réponse
            validateSecurityResponse(response)
            
            // Logging et métriques
            logSecurityAnalysis(cveData.cve_id, response)
            
            return response
            
        } catch (Exception e) {
            echo "Erreur lors de l'analyse IA de sécurité: ${e.message}"
            return [
                classification: 'NEEDS_REVIEW',
                confidence_score: 0.0,
                reasoning: "Erreur IA: ${e.message}",
                recommended_action: 'Analyse manuelle requise'
            ]
        }
    }
    
    /**
     * Valide la réponse de l'agent de sécurité
     */
    private static void validateSecurityResponse(Map response) {
        if (!response.classification) {
            throw new IllegalArgumentException("Classification manquante dans la réponse IA")
        }
        
        if (!['REAL_THREAT', 'FALSE_POSITIVE', 'NEEDS_REVIEW'].contains(response.classification)) {
            throw new IllegalArgumentException("Classification invalide: ${response.classification}")
        }
        
        if (response.confidence_score < 0.0 || response.confidence_score > 1.0) {
            throw new IllegalArgumentException("Score de confiance invalide: ${response.confidence_score}")
        }
    }
    
    /**
     * Log l'analyse de sécurité pour audit
     */
    private static void logSecurityAnalysis(String cveId, Map response) {
        Map logEntry = [
            timestamp: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'"),
            cve_id: cveId,
            classification: response.classification,
            confidence_score: response.confidence_score,
            build_id: env.BUILD_ID,
            user: 'jenkins-bot'
        ]
        
        // Envoi vers système de logging centralisé
        writeFile file: "security-analysis-${cveId}.json", text: new JsonBuilder(logEntry).toPrettyString()
        
        // Métriques Prometheus
        MetricsCollector.recordSecurityAnalysis(cveId, response.classification, response.confidence_score)
    }
}
```

### AIQualityAnalysis.groovy
```groovy
package com.company.devsecops

import groovy.json.JsonBuilder
import groovy.json.JsonSlurper

class AIQualityAnalysis {
    
    /**
     * Analyse la qualité du code avec l'IA
     * @param sonarData Données SonarQube
     * @return Résultat de l'analyse IA
     */
    static Map analyzeQuality(Map sonarData) {
        try {
            // Préparation de la requête
            Map request = [
                sonar_metrics: [
                    code_smells: sonarData.code_smells ?: 0,
                    bugs: sonarData.bugs ?: 0,
                    vulnerabilities: sonarData.vulnerabilities ?: 0,
                    security_hotspots: sonarData.security_hotspots ?: 0,
                    technical_debt: sonarData.technical_debt ?: "0d 0h",
                    coverage: sonarData.coverage ?: 0,
                    duplicated_lines: sonarData.duplicated_lines ?: 0
                ],
                project_info: [
                    name: env.JOB_NAME,
                    language: 'C#',
                    size: sonarData.lines_of_code ?: 0,
                    team_size: 8,
                    release_cycle: '2 weeks'
                ],
                critical_issues: sonarData.critical_issues ?: []
            ]
            
            // Appel API IA
            Map response = AIOrchestratorClient.post('/quality/analyze', request)
            
            // Validation de la réponse
            validateQualityResponse(response)
            
            // Logging et métriques
            logQualityAnalysis(response)
            
            return response
            
        } catch (Exception e) {
            echo "Erreur lors de l'analyse IA de qualité: ${e.message}"
            return [
                quality_score: 5.0,
                trend: 'STABLE',
                priority_issues: [],
                recommendations: [
                    [action: "Analyse manuelle requise", priority: "HIGH"]
                ]
            ]
        }
    }
    
    /**
     * Valide la réponse de l'agent de qualité
     */
    private static void validateQualityResponse(Map response) {
        if (response.quality_score < 0.0 || response.quality_score > 10.0) {
            throw new IllegalArgumentException("Score de qualité invalide: ${response.quality_score}")
        }
        
        if (!['IMPROVING', 'STABLE', 'DEGRADING'].contains(response.trend)) {
            throw new IllegalArgumentException("Tendance invalide: ${response.trend}")
        }
    }
    
    /**
     * Log l'analyse de qualité pour audit
     */
    private static void logQualityAnalysis(Map response) {
        Map logEntry = [
            timestamp: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'"),
            quality_score: response.quality_score,
            trend: response.trend,
            build_id: env.BUILD_ID,
            user: 'jenkins-bot'
        ]
        
        writeFile file: "quality-analysis.json", text: new JsonBuilder(logEntry).toPrettyString()
        
        // Métriques Prometheus
        MetricsCollector.recordQualityAnalysis(response.quality_score, response.trend)
    }
}
```

### AIOrchestratorClient.groovy
```groovy
package com.company.devsecops

import groovy.json.JsonBuilder
import groovy.json.JsonSlurper
import java.net.http.HttpClient
import java.net.http.HttpRequest
import java.net.http.HttpResponse
import java.net.URI

class AIOrchestratorClient {
    
    private static final String BASE_URL = System.getenv('AI_ORCHESTRATOR_URL') ?: 'http://ai-orchestrator:8000'
    private static final String API_TOKEN = System.getenv('AI_API_TOKEN') ?: ''
    private static final int TIMEOUT_SECONDS = 30
    
    /**
     * Effectue une requête POST vers l'API IA
     * @param endpoint Endpoint API
     * @param data Données à envoyer
     * @return Réponse JSON
     */
    static Map post(String endpoint, Map data) {
        try {
            HttpClient client = HttpClient.newBuilder()
                .connectTimeout(java.time.Duration.ofSeconds(TIMEOUT_SECONDS))
                .build()
            
            String url = "${BASE_URL}/api/v1${endpoint}"
            String jsonData = new JsonBuilder(data).toString()
            
            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .header('Content-Type', 'application/json')
                .header('Authorization', "Bearer ${API_TOKEN}")
                .timeout(java.time.Duration.ofSeconds(TIMEOUT_SECONDS))
                .POST(HttpRequest.BodyPublishers.ofString(jsonData))
                .build()
            
            HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString())
            
            if (response.statusCode() >= 400) {
                throw new RuntimeException("Erreur API IA: ${response.statusCode()} - ${response.body()}")
            }
            
            JsonSlurper jsonSlurper = new JsonSlurper()
            return jsonSlurper.parseText(response.body()) as Map
            
        } catch (Exception e) {
            echo "Erreur lors de l'appel API IA: ${e.message}"
            throw new RuntimeException("Impossible de contacter l'API IA: ${e.message}")
        }
    }
    
    /**
     * Effectue une requête GET vers l'API IA
     * @param endpoint Endpoint API
     * @return Réponse JSON
     */
    static Map get(String endpoint) {
        try {
            HttpClient client = HttpClient.newBuilder()
                .connectTimeout(java.time.Duration.ofSeconds(TIMEOUT_SECONDS))
                .build()
            
            String url = "${BASE_URL}/api/v1${endpoint}"
            
            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .header('Authorization', "Bearer ${API_TOKEN}")
                .timeout(java.time.Duration.ofSeconds(TIMEOUT_SECONDS))
                .GET()
                .build()
            
            HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString())
            
            if (response.statusCode() >= 400) {
                throw new RuntimeException("Erreur API IA: ${response.statusCode()} - ${response.body()}")
            }
            
            JsonSlurper jsonSlurper = new JsonSlurper()
            return jsonSlurper.parseText(response.body()) as Map
            
        } catch (Exception e) {
            echo "Erreur lors de l'appel API IA: ${e.message}"
            throw new RuntimeException("Impossible de contacter l'API IA: ${e.message}")
        }
    }
    
    /**
     * Vérifie la santé de l'API IA
     * @return true si l'API est disponible
     */
    static boolean healthCheck() {
        try {
            Map response = get('/health')
            return response.status == 'healthy'
        } catch (Exception e) {
            echo "Health check IA échoué: ${e.message}"
            return false
        }
    }
}
```

## 3. Variables Globales (vars/)

### aiSecurityAnalysis.groovy
```groovy
#!/usr/bin/env groovy

/**
 * Variable globale pour l'analyse de sécurité IA
 * @param params Paramètres d'analyse
 * @return Résultat de l'analyse
 */
def call(Map params) {
    try {
        echo "🔍 Démarrage analyse IA de sécurité..."
        
        // Validation des paramètres requis
        if (!params.cve_id) {
            error "Paramètre 'cve_id' requis pour l'analyse de sécurité"
        }
        
        if (!params.cvss_score) {
            error "Paramètre 'cvss_score' requis pour l'analyse de sécurité"
        }
        
        // Analyse IA
        Map result = com.company.devsecops.AISecurityAnalysis.analyzeCVE(params)
        
        // Actions automatiques selon la classification
        switch (result.classification) {
            case 'REAL_THREAT':
                handleRealThreat(result, params)
                break
            case 'FALSE_POSITIVE':
                handleFalsePositive(result, params)
                break
            case 'NEEDS_REVIEW':
                handleNeedsReview(result, params)
                break
        }
        
        // Stockage du résultat pour les étapes suivantes
        env.AI_SECURITY_RESULT = new groovy.json.JsonBuilder(result).toString()
        
        echo "✅ Analyse IA de sécurité terminée: ${result.classification} (confiance: ${result.confidence_score})"
        return result
        
    } catch (Exception e) {
        echo "❌ Erreur lors de l'analyse IA de sécurité: ${e.message}"
        currentBuild.result = 'UNSTABLE'
        throw e
    }
}

/**
 * Gère une vraie menace de sécurité
 */
private void handleRealThreat(Map result, Map params) {
    echo "🚨 VRAIE MENACE DÉTECTÉE: ${params.cve_id}"
    
    // Création d'un ticket Jira automatique
    if (result.confidence_score >= 0.85) {
        createSecurityTicket(result, params)
    }
    
    // Notification équipe sécurité
    notifySecurityTeam(result, params)
    
    // Échec du build si critique
    if (result.risk_level == 'CRITICAL') {
        currentBuild.result = 'FAILURE'
        error "Vulnérabilité critique détectée: ${params.cve_id}"
    }
}

/**
 * Gère un faux positif
 */
private void handleFalsePositive(Map result, Map params) {
    echo "✅ FAUX POSITIF CONFIRMÉ: ${params.cve_id}"
    
    // Suppression automatique de l'alerte
    suppressSecurityAlert(params.cve_id)
    
    // Logging pour amélioration continue
    logFalsePositive(params.cve_id, result.reasoning)
}

/**
 * Gère un cas nécessitant une review
 */
private void handleNeedsReview(Map result, Map params) {
    echo "⚠️ REVIEW MANUELLE REQUISE: ${params.cve_id}"
    
    // Création d'un ticket pour review
    createReviewTicket(result, params)
    
    // Notification équipe développement
    notifyDevTeam(result, params)
}

/**
 * Crée un ticket de sécurité dans Jira
 */
private void createSecurityTicket(Map result, Map params) {
    try {
        Map ticketData = [
            project: 'SEC',
            issuetype: 'Bug',
            summary: "Vulnérabilité critique: ${params.cve_id}",
            description: """
                **CVE:** ${params.cve_id}
                **CVSS Score:** ${params.cvss_score}
                **Classification IA:** ${result.classification}
                **Confiance:** ${result.confidence_score}
                **Raison:** ${result.reasoning}
                **Action recommandée:** ${result.recommended_action}
                **Impact métier:** ${result.business_impact}
                
                **Build:** ${env.BUILD_ID}
                **Commit:** ${env.GIT_COMMIT}
                **Branche:** ${env.BRANCH_NAME}
            """,
            priority: result.risk_level == 'CRITICAL' ? 'Highest' : 'High',
            labels: ['security', 'ai-detected', 'cve-${params.cve_id}']
        ]
        
        // Appel API Jira (implémentation spécifique à votre Jira)
        // jiraCreateIssue(ticketData)
        
        echo "🎫 Ticket de sécurité créé pour ${params.cve_id}"
        
    } catch (Exception e) {
        echo "Erreur lors de la création du ticket: ${e.message}"
    }
}

/**
 * Supprime une alerte de sécurité
 */
private void suppressSecurityAlert(String cveId) {
    try {
        // Suppression dans SonarQube
        // sonarQubeSuppressIssue(cveId)
        
        // Suppression dans OWASP Dependency Check
        // owaspSuppressCVE(cveId)
        
        echo "🔇 Alerte supprimée pour ${cveId}"
        
    } catch (Exception e) {
        echo "Erreur lors de la suppression de l'alerte: ${e.message}"
    }
}
```

### aiQualityAnalysis.groovy
```groovy
#!/usr/bin/env groovy

/**
 * Variable globale pour l'analyse de qualité IA
 * @param params Paramètres d'analyse
 * @return Résultat de l'analyse
 */
def call(Map params) {
    try {
        echo "📊 Démarrage analyse IA de qualité..."
        
        // Lecture des métriques SonarQube
        Map sonarData = readSonarMetrics()
        
        // Analyse IA
        Map result = com.company.devsecops.AIQualityAnalysis.analyzeQuality(sonarData)
        
        // Actions automatiques selon le score
        if (result.quality_score < 6.0) {
            handleLowQuality(result)
        }
        
        // Stockage du résultat
        env.AI_QUALITY_RESULT = new groovy.json.JsonBuilder(result).toString()
        
        echo "✅ Analyse IA de qualité terminée: Score ${result.quality_score}/10 (${result.trend})"
        return result
        
    } catch (Exception e) {
        echo "❌ Erreur lors de l'analyse IA de qualité: ${e.message}"
        currentBuild.result = 'UNSTABLE'
        throw e
    }
}

/**
 * Lit les métriques SonarQube
 */
private Map readSonarMetrics() {
    try {
        // Lecture du rapport SonarQube
        String sonarReport = readFile('target/sonar/report-task.txt')
        
        // Parsing des métriques (implémentation spécifique)
        Map metrics = [
            code_smells: extractMetric(sonarReport, 'code_smells'),
            bugs: extractMetric(sonarReport, 'bugs'),
            vulnerabilities: extractMetric(sonarReport, 'vulnerabilities'),
            coverage: extractMetric(sonarReport, 'coverage'),
            technical_debt: extractMetric(sonarReport, 'technical_debt')
        ]
        
        return metrics
        
    } catch (Exception e) {
        echo "Erreur lors de la lecture des métriques SonarQube: ${e.message}"
        return [:]
    }
}

/**
 * Extrait une métrique du rapport SonarQube
 */
private int extractMetric(String report, String metricName) {
    // Implémentation spécifique selon le format du rapport
    def pattern = /${metricName}=(\d+)/
    def matcher = report =~ pattern
    return matcher ? matcher[0][1] as int : 0
}

/**
 * Gère une qualité faible
 */
private void handleLowQuality(Map result) {
    echo "⚠️ QUALITÉ FAIBLE DÉTECTÉE: Score ${result.quality_score}/10"
    
    // Création d'un PR automatique avec améliorations
    if (result.recommendations) {
        createQualityPR(result.recommendations)
    }
    
    // Notification équipe développement
    notifyDevTeamQuality(result)
}
```

## 4. Jenkinsfile Principal

### Jenkinsfile avec Intégration IA
```groovy
@Library('ai-devsecops-shared-library') _

pipeline {
    agent any
    
    environment {
        AI_ORCHESTRATOR_URL = 'http://ai-orchestrator:8000'
        AI_API_TOKEN = credentials('ai-api-token')
        SONAR_TOKEN = credentials('sonar-token')
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: "git rev-parse --short HEAD",
                        returnStdout: true
                    ).trim()
                }
            }
        }
        
        stage('Build') {
            steps {
                echo "🔨 Building SPF Invoice Service..."
                bat '''
                    dotnet restore
                    dotnet build --configuration Release --no-restore
                '''
            }
        }
        
        stage('Unit Tests') {
            steps {
                echo "🧪 Running unit tests..."
                bat '''
                    dotnet test --configuration Release --no-build --verbosity normal --logger trx --results-directory TestResults
                '''
            }
            post {
                always {
                    publishTestResults testResultsPattern: 'TestResults/*.trx'
                }
            }
        }
        
        stage('Security Analysis') {
            parallel {
                stage('SonarQube SAST') {
                    steps {
                        echo "🔍 Running SonarQube analysis..."
                        bat '''
                            dotnet sonarscanner begin /k:"SPF-Invoice-Service" /d:sonar.token="%SONAR_TOKEN%" /d:sonar.host.url="http://sonarqube:9000"
                            dotnet build --configuration Release
                            dotnet sonarscanner end /d:sonar.token="%SONAR_TOKEN%"
                        '''
                    }
                }
                
                stage('OWASP Dependency Check') {
                    steps {
                        echo "🔍 Running OWASP Dependency Check..."
                        bat '''
                            dependency-check.bat --project "SPF Invoice Service" --scan . --format XML --out dependency-check-report.xml
                        '''
                    }
                }
                
                stage('GitLeaks Secret Detection') {
                    steps {
                        echo "🔍 Running GitLeaks secret detection..."
                        bat '''
                            gitleaks detect --source . --report-format json --report-path gitleaks-report.json
                        '''
                    }
                }
            }
        }
        
        stage('AI Security Analysis') {
            steps {
                script {
                    echo "🤖 Démarrage analyse IA de sécurité..."
                    
                    // Lecture des rapports de sécurité
                    Map securityReports = [
                        sonar: readSonarSecurityReport(),
                        owasp: readOWASPDependencyReport(),
                        gitleaks: readGitLeaksReport()
                    ]
                    
                    // Analyse IA pour chaque vulnérabilité détectée
                    List<Map> aiResults = []
                    
                    securityReports.owasp.vulnerabilities.each { vuln ->
                        Map cveData = [
                            cve_id: vuln.cve_id,
                            cvss_score: vuln.cvss_score,
                            affected_components: vuln.affected_components,
                            code_context: vuln.description,
                            environment: 'PRODUCTION',
                            data_sensitivity: 'CONFIDENTIAL'
                        ]
                        
                        Map aiResult = aiSecurityAnalysis(cveData)
                        aiResults.add(aiResult)
                    }
                    
                    // Stockage des résultats pour les étapes suivantes
                    env.AI_SECURITY_RESULTS = new groovy.json.JsonBuilder(aiResults).toString()
                    
                    // Vérification des menaces critiques
                    boolean hasCriticalThreats = aiResults.any { it.classification == 'REAL_THREAT' && it.risk_level == 'CRITICAL' }
                    
                    if (hasCriticalThreats) {
                        error "🚨 Menaces critiques détectées par l'IA - Build échoué"
                    }
                }
            }
        }
        
        stage('AI Quality Analysis') {
            steps {
                script {
                    echo "🤖 Démarrage analyse IA de qualité..."
                    
                    // Lecture des métriques SonarQube
                    Map sonarMetrics = readSonarMetrics()
                    
                    // Analyse IA de qualité
                    Map qualityResult = aiQualityAnalysis([
                        sonar_metrics: sonarMetrics,
                        project_info: [
                            name: env.JOB_NAME,
                            language: 'C#',
                            team_size: 8
                        ]
                    ])
                    
                    // Actions automatiques si qualité faible
                    if (qualityResult.quality_score < 6.0) {
                        echo "⚠️ Qualité faible détectée - Création de recommandations"
                        
                        // Création d'un PR avec améliorations suggérées
                        if (qualityResult.recommendations) {
                            createQualityImprovementPR(qualityResult.recommendations)
                        }
                    }
                }
            }
        }
        
        stage('Integration Tests') {
            steps {
                echo "🧪 Running integration tests..."
                bat '''
                    dotnet test --configuration Release --no-build --filter "Category=Integration" --logger trx --results-directory IntegrationTestResults
                '''
            }
            post {
                always {
                    publishTestResults testResultsPattern: 'IntegrationTestResults/*.trx'
                }
            }
        }
        
        stage('AI Test Analysis') {
            steps {
                script {
                    echo "🤖 Analyse IA des résultats de tests..."
                    
                    // Lecture des résultats de tests
                    Map testResults = readTestResults()
                    
                    // Analyse IA des échecs
                    if (testResults.failed_tests.size() > 0) {
                        Map testAnalysis = aiTestAnalysis([
                            test_results: testResults,
                            coverage_report: readCoverageReport()
                        ])
                        
                        // Actions automatiques selon l'analyse
                        if (testAnalysis.failure_analysis) {
                            handleTestFailures(testAnalysis.failure_analysis)
                        }
                    }
                }
            }
        }
        
        stage('Deploy to TEST') {
            steps {
                script {
                    echo "🚀 Deploying to TEST environment..."
                    
                    // Déploiement standard
                    bat '''
                        docker build -t spf-invoice-service:${BUILD_NUMBER} .
                        docker tag spf-invoice-service:${BUILD_NUMBER} registry.company.local/spf-invoice-service:${BUILD_NUMBER}
                        docker push registry.company.local/spf-invoice-service:${BUILD_NUMBER}
                    '''
                    
                    // Analyse IA des performances de déploiement
                    Map deploymentMetrics = [
                        build_metrics: [
                            total_duration: "${currentBuild.durationString}",
                            stages: [
                                checkout: "1m",
                                build: "5m",
                                test: "8m",
                                security_scan: "3m",
                                deploy: "2m"
                            ]
                        ],
                        deployment_info: [
                            environment: 'TEST',
                            strategy: 'BLUE_GREEN',
                            success_rate: 95
                        ]
                    ]
                    
                    Map deploymentAnalysis = aiDeploymentOptimization(deploymentMetrics)
                    
                    // Optimisations suggérées
                    if (deploymentAnalysis.recommendations) {
                        logDeploymentOptimizations(deploymentAnalysis.recommendations)
                    }
                }
            }
        }
        
        stage('E2E Tests') {
            steps {
                echo "🎭 Running E2E tests with Playwright..."
                bat '''
                    npm install
                    npx playwright install
                    npx playwright test --reporter=html
                '''
            }
            post {
                always {
                    publishHTML([
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'playwright-report',
                        reportFiles: 'index.html',
                        reportName: 'Playwright Report'
                    ])
                }
            }
        }
    }
    
    post {
        always {
            script {
                echo "📊 Envoi des métriques vers InfluxDB..."
                
                // Collecte des métriques de build
                Map buildMetrics = [
                    project: env.JOB_NAME,
                    branch: env.BRANCH_NAME,
                    status: currentBuild.result ?: 'SUCCESS',
                    duration: currentBuild.duration,
                    security_issues: countSecurityIssues(),
                    quality_score: extractQualityScore(),
                    coverage: extractCoverage(),
                    timestamp: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'")
                ]
                
                // Envoi vers InfluxDB
                sendMetricsToInflux(buildMetrics)
                
                // Envoi des métriques IA
                if (env.AI_SECURITY_RESULTS) {
                    List<Map> securityResults = new groovy.json.JsonSlurper().parseText(env.AI_SECURITY_RESULTS)
                    securityResults.each { result ->
                        Map aiMetrics = [
                            agent: 'security_analyst',
                            model: 'claude-3-5-sonnet',
                            response_time: result.processing_time ?: 0,
                            confidence_score: result.confidence_score,
                            cost: calculateAICost(result),
                            cache_hit: result.from_cache ?: false,
                            timestamp: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'")
                        ]
                        sendMetricsToInflux(aiMetrics)
                    }
                }
            }
        }
        
        success {
            echo "✅ Build réussi avec analyse IA complète"
            // Notification équipe de succès
        }
        
        failure {
            echo "❌ Build échoué"
            // Notification équipe d'échec avec détails IA
        }
        
        unstable {
            echo "⚠️ Build instable - Vérifier les recommandations IA"
            // Notification équipe avec recommandations
        }
    }
}
```

## 5. Fonctions Utilitaires

### DataAnonymizer.groovy
```groovy
package com.company.devsecops

class DataAnonymizer {
    
    private static final Map ANONYMIZATION_PATTERNS = [
        'password': ~/password\s*=\s*["\'][^"\']+["\']/i,
        'api_key': ~/api[_-]?key\s*=\s*["\'][^"\']+["\']/i,
        'connection_string': ~/connection[_-]?string\s*=\s*["\'][^"\']+["\']/i,
        'secret': ~/secret\s*=\s*["\'][^"\']+["\']/i,
        'token': ~/token\s*=\s*["\'][^"\']+["\']/i,
        'email': ~/\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b/,
        'ip_address': ~/\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b/,
        'credit_card': ~/\b(?:\d{4}[-\s]?){3}\d{4}\b/
    ]
    
    /**
     * Anonymise les données de sécurité
     */
    static Map anonymizeSecurityData(Map data) {
        Map anonymizedData = data.clone()
        
        if (anonymizedData.code_context) {
            anonymizedData.code_context = anonymizeText(anonymizedData.code_context)
        }
        
        return anonymizedData
    }
    
    /**
     * Anonymise un texte
     */
    static String anonymizeText(String text) {
        String anonymizedText = text
        
        ANONYMIZATION_PATTERNS.each { patternName, pattern ->
            anonymizedText = anonymizedText.replaceAll(pattern) { match ->
                "[${patternName.toUpperCase()}_REDACTED]"
            }
        }
        
        return anonymizedText
    }
}
```

### MetricsCollector.groovy
```groovy
package com.company.devsecops

class MetricsCollector {
    
    /**
     * Enregistre une analyse de sécurité
     */
    static void recordSecurityAnalysis(String cveId, String classification, double confidenceScore) {
        try {
            Map metrics = [
                metric: 'security_analysis_total',
                labels: [
                    cve_id: cveId,
                    classification: classification,
                    confidence_range: getConfidenceRange(confidenceScore)
                ],
                value: 1,
                timestamp: System.currentTimeMillis()
            ]
            
            // Envoi vers Prometheus (implémentation spécifique)
            sendToPrometheus(metrics)
            
        } catch (Exception e) {
            echo "Erreur lors de l'enregistrement des métriques sécurité: ${e.message}"
        }
    }
    
    /**
     * Enregistre une analyse de qualité
     */
    static void recordQualityAnalysis(double qualityScore, String trend) {
        try {
            Map metrics = [
                metric: 'quality_analysis_score',
                labels: [
                    trend: trend,
                    score_range: getScoreRange(qualityScore)
                ],
                value: qualityScore,
                timestamp: System.currentTimeMillis()
            ]
            
            sendToPrometheus(metrics)
            
        } catch (Exception e) {
            echo "Erreur lors de l'enregistrement des métriques qualité: ${e.message}"
        }
    }
    
    /**
     * Détermine la plage de confiance
     */
    private static String getConfidenceRange(double score) {
        if (score >= 0.9) return 'high'
        if (score >= 0.7) return 'medium'
        return 'low'
    }
    
    /**
     * Détermine la plage de score
     */
    private static String getScoreRange(double score) {
        if (score >= 8.0) return 'excellent'
        if (score >= 6.0) return 'good'
        if (score >= 4.0) return 'fair'
        return 'poor'
    }
    
    /**
     * Envoie les métriques vers Prometheus
     */
    private static void sendToPrometheus(Map metrics) {
        // Implémentation spécifique selon votre setup Prometheus
        // Ex: Pushgateway, exposition métriques, etc.
    }
}
```

## 6. Configuration Jenkins

### Configuration Shared Library
```groovy
// Dans Jenkins > Manage Jenkins > Configure System > Global Pipeline Libraries
Name: ai-devsecops-shared-library
Default version: main
Source Code Management: Git
Repository URL: https://github.com/company/ai-devsecops-shared-library.git
Credentials: <git-credentials>
```

### Variables d'Environnement
```bash
# Dans Jenkins > Manage Jenkins > Configure System > Global Properties
AI_ORCHESTRATOR_URL=http://ai-orchestrator:8000
AI_API_TOKEN=<secure-token>
SONAR_TOKEN=<sonar-token>
INFLUX_URL=http://influxdb:8086
INFLUX_TOKEN=<influx-token>
```

### Credentials Jenkins
```bash
# Dans Jenkins > Manage Jenkins > Manage Credentials
ai-api-token: Secret text (token API IA)
sonar-token: Secret text (token SonarQube)
influx-token: Secret text (token InfluxDB)
jira-credentials: Username with password (Jira)
```

Cette intégration Jenkins complète permet d'automatiser l'analyse IA dans votre pipeline DevSecOps, avec gestion d'erreurs robuste et actions automatiques selon les résultats de l'IA.
