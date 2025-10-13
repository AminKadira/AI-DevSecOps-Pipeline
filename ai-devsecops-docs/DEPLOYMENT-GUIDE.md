# Guide de Déploiement - AI DevSecOps Pipeline

## Vue d'Ensemble du Déploiement

### Architecture de Déploiement
```
┌─────────────────────────────────────────────────────────────┐
│                    Infrastructure                           │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ VM Ubuntu   │  │ Jenkins     │  │ Monitoring  │        │
│  │ 22.04       │  │ Windows     │  │ Stack       │        │
│  │ (8c, 32GB)  │  │ Server 2019 │  │ (Grafana)   │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ AI          │  │ Vector DB   │  │ Time-series │        │
│  │ Orchestrator│  │ (Qdrant)    │  │ DB (Influx) │        │
│  │ (FastAPI)   │  │             │  │             │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## 1. Prérequis Infrastructure

### Spécifications Serveur
```bash
# VM Ubuntu 22.04 LTS
CPU: 8 cores (Intel Xeon ou AMD EPYC)
RAM: 32GB DDR4
Storage: 500GB SSD (NVMe recommandé)
Network: 1Gbps
OS: Ubuntu 22.04 LTS

# Jenkins (existant)
OS: Windows Server 2019
RAM: 16GB minimum
Storage: 100GB disponible
```

### Logiciels Requis
```bash
# Sur VM Ubuntu
Docker Engine 24.0+
Docker Compose 2.20+
Python 3.11+
Git 2.40+
curl, wget, unzip

# Sur Jenkins
Jenkins 2.400+
Java 11+
Git for Windows
Docker Desktop (optionnel)
```

## 2. Installation et Configuration

### Étape 1: Préparation de la VM Ubuntu
```bash
# Mise à jour du système
sudo apt update && sudo apt upgrade -y

# Installation des dépendances
sudo apt install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    software-properties-common \
    python3.11 \
    python3.11-pip \
    python3.11-venv \
    git \
    wget \
    unzip

# Installation de Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Ajout de l'utilisateur au groupe docker
sudo usermod -aG docker $USER
newgrp docker

# Vérification de l'installation
docker --version
docker compose version
```

### Étape 2: Configuration du Réseau
```bash
# Configuration des ports
sudo ufw allow 8000/tcp  # AI Orchestrator
sudo ufw allow 6333/tcp  # Qdrant
sudo ufw allow 8086/tcp  # InfluxDB
sudo ufw allow 3000/tcp  # Grafana
sudo ufw allow 22/tcp    # SSH
sudo ufw enable

# Configuration des hosts locaux
echo "127.0.0.1 ai-orchestrator" | sudo tee -a /etc/hosts
echo "127.0.0.1 qdrant" | sudo tee -a /etc/hosts
echo "127.0.0.1 influxdb" | sudo tee -a /etc/hosts
echo "127.0.0.1 grafana" | sudo tee -a /etc/hosts
```

### Étape 3: Déploiement avec Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  ai-orchestrator:
    build: 
      context: ./ai-orchestrator
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - QDRANT_URL=http://qdrant:6333
      - INFLUX_URL=http://influxdb:8086
      - INFLUX_TOKEN=${INFLUX_TOKEN}
      - INFLUX_ORG=${INFLUX_ORG}
      - INFLUX_BUCKET=${INFLUX_BUCKET}
      - CLAUDE_API_KEY=${CLAUDE_API_KEY}
      - REDIS_URL=redis://redis:6379
      - LOG_LEVEL=INFO
    depends_on:
      - qdrant
      - influxdb
      - redis
    volumes:
      - ./logs:/app/logs
      - ./config:/app/config
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage
      - ./qdrant/config:/qdrant/config
    environment:
      - QDRANT__SERVICE__HTTP_PORT=6333
      - QDRANT__SERVICE__GRPC_PORT=6334
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:6333/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  influxdb:
    image: influxdb:2.7
    ports:
      - "8086:8086"
    environment:
      - INFLUXDB_DB=${INFLUX_BUCKET}
      - INFLUXDB_ADMIN_USER=${INFLUX_ADMIN_USER}
      - INFLUXDB_ADMIN_PASSWORD=${INFLUX_ADMIN_PASSWORD}
      - INFLUXDB_USER=${INFLUX_USER}
      - INFLUXDB_USER_PASSWORD=${INFLUX_USER_PASSWORD}
    volumes:
      - influx_data:/var/lib/influxdb2
      - influx_config:/etc/influxdb2
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8086/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 30s
      timeout: 10s
      retries: 3

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
      - GF_INSTALL_PLUGINS=grafana-clock-panel,grafana-simple-json-datasource
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
      - ./grafana/dashboards:/var/lib/grafana/dashboards
    restart: unless-stopped
    depends_on:
      - influxdb

volumes:
  qdrant_data:
  influx_data:
  influx_config:
  redis_data:
  grafana_data:
```

### Étape 4: Configuration des Variables d'Environnement
```bash
# .env
# InfluxDB Configuration
INFLUX_TOKEN=your-influx-token
INFLUX_ORG=devsecops
INFLUX_BUCKET=metrics
INFLUX_ADMIN_USER=admin
INFLUX_ADMIN_PASSWORD=secure-password
INFLUX_USER=ai-orchestrator
INFLUX_USER_PASSWORD=ai-password

# Redis Configuration
REDIS_PASSWORD=redis-secure-password

# Claude API Configuration
CLAUDE_API_KEY=sk-ant-your-claude-api-key

# Grafana Configuration
GRAFANA_PASSWORD=grafana-secure-password

# Security Configuration
ENCRYPTION_PASSWORD=encryption-secure-password
ENCRYPTION_SALT=encryption-salt
ANONYMIZATION_SALT=anonymization-salt

# Jenkins Integration
JENKINS_URL=http://jenkins.company.local
JENKINS_TOKEN=jenkins-api-token
```

### Étape 5: Déploiement des Services
```bash
# Création des répertoires
mkdir -p ai-devsecops-pipeline/{ai-orchestrator,qdrant,grafana,logs,config}
cd ai-devsecops-pipeline

# Copie des fichiers de configuration
cp docker-compose.yml .
cp .env .

# Démarrage des services
docker compose up -d

# Vérification du statut
docker compose ps

# Logs des services
docker compose logs -f ai-orchestrator
```

## 3. Configuration des Services

### Configuration Qdrant
```bash
# Création des collections
curl -X PUT "http://localhost:6333/collections/cve_embeddings" \
  -H "Content-Type: application/json" \
  -d '{
    "vectors": {
      "size": 1536,
      "distance": "Cosine"
    }
  }'

curl -X PUT "http://localhost:6333/collections/code_patterns" \
  -H "Content-Type: application/json" \
  -d '{
    "vectors": {
      "size": 1536,
      "distance": "Cosine"
    }
  }'

curl -X PUT "http://localhost:6333/collections/security_rules" \
  -H "Content-Type: application/json" \
  -d '{
    "vectors": {
      "size": 1536,
      "distance": "Cosine"
    }
  }'
```

### Configuration InfluxDB
```bash
# Initialisation d'InfluxDB
docker exec -it influxdb influx setup \
  --username admin \
  --password secure-password \
  --org devsecops \
  --bucket metrics \
  --force

# Création des buckets supplémentaires
docker exec -it influxdb influx bucket create \
  --name ai_metrics \
  --org devsecops \
  --retention 90d

docker exec -it influxdb influx bucket create \
  --name security_metrics \
  --org devsecops \
  --retention 1y

docker exec -it influxdb influx bucket create \
  --name quality_metrics \
  --org devsecops \
  --retention 1y
```

### Configuration Grafana
```bash
# Configuration des datasources
cat > grafana/provisioning/datasources/influxdb.yml << EOF
apiVersion: 1

datasources:
  - name: InfluxDB
    type: influxdb
    access: proxy
    url: http://influxdb:8086
    database: metrics
    user: ai-orchestrator
    secureJsonData:
      password: ai-password
    jsonData:
      httpMode: GET
      organization: devsecops
      defaultBucket: metrics
EOF

# Import des dashboards
cp -r dashboards/* grafana/dashboards/
```

## 4. Configuration Jenkins

### Installation de la Shared Library
```bash
# Dans Jenkins > Manage Jenkins > Configure System > Global Pipeline Libraries
Name: ai-devsecops-shared-library
Default version: main
Source Code Management: Git
Repository URL: https://github.com/company/ai-devsecops-shared-library.git
Credentials: <git-credentials>
```

### Configuration des Credentials
```bash
# Dans Jenkins > Manage Jenkins > Manage Credentials
# Ajout des credentials suivants:

# 1. ai-api-token (Secret text)
# Token: your-ai-api-token

# 2. sonar-token (Secret text)  
# Token: your-sonar-token

# 3. influx-token (Secret text)
# Token: your-influx-token

# 4. claude-api-key (Secret text)
# Token: sk-ant-your-claude-api-key
```

### Configuration des Variables d'Environnement
```bash
# Dans Jenkins > Manage Jenkins > Configure System > Global Properties
# Ajout des variables:

AI_ORCHESTRATOR_URL=http://ai-orchestrator:8000
AI_API_TOKEN=<ai-api-token>
SONAR_TOKEN=<sonar-token>
INFLUX_URL=http://influxdb:8086
INFLUX_TOKEN=<influx-token>
CLAUDE_API_KEY=<claude-api-key>
```

## 5. Tests de Déploiement

### Tests de Connectivité
```bash
# Test AI Orchestrator
curl -f http://localhost:8000/health
curl -f http://localhost:8000/docs

# Test Qdrant
curl -f http://localhost:6333/health
curl -f http://localhost:6333/collections

# Test InfluxDB
curl -f http://localhost:8086/health
curl -f http://localhost:8086/api/v2/buckets

# Test Redis
redis-cli -h localhost -p 6379 ping

# Test Grafana
curl -f http://localhost:3000/api/health
```

### Tests Fonctionnels
```bash
# Test d'analyse de sécurité
curl -X POST "http://localhost:8000/api/v1/security/analyze" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-token" \
  -d '{
    "cve_id": "CVE-2024-1234",
    "cvss_score": 9.8,
    "affected_components": ["System.Text.Json"],
    "code_context": "JSON parsing in invoice service",
    "environment": "PRODUCTION",
    "data_sensitivity": "CONFIDENTIAL"
  }'

# Test d'analyse de qualité
curl -X POST "http://localhost:8000/api/v1/quality/analyze" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-token" \
  -d '{
    "sonar_metrics": {
      "code_smells": 45,
      "bugs": 3,
      "vulnerabilities": 1,
      "coverage": 65
    },
    "project_info": {
      "name": "SPF Invoice Service",
      "language": "C#",
      "team_size": 8
    }
  }'
```

## 6. Monitoring et Observabilité

### Configuration Prometheus
```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'ai-orchestrator'
    static_configs:
      - targets: ['ai-orchestrator:8001']
    metrics_path: /metrics
    scrape_interval: 30s

  - job_name: 'influxdb'
    static_configs:
      - targets: ['influxdb:8086']
    metrics_path: /metrics

  - job_name: 'qdrant'
    static_configs:
      - targets: ['qdrant:6333']
    metrics_path: /metrics
```

### Dashboards Grafana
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
      },
      {
        "title": "Security Classifications",
        "type": "pie",
        "targets": [
          {
            "expr": "sum by (classification) (security_analysis_total)",
            "legendFormat": "{{classification}}"
          }
        ]
      }
    ]
  }
}
```

## 7. Sauvegarde et Récupération

### Script de Sauvegarde
```bash
#!/bin/bash
# backup.sh

BACKUP_DIR="/backup/ai-devsecops"
DATE=$(date +%Y%m%d_%H%M%S)

# Création du répertoire de sauvegarde
mkdir -p $BACKUP_DIR/$DATE

# Sauvegarde des volumes Docker
docker run --rm -v qdrant_data:/data -v $BACKUP_DIR/$DATE:/backup alpine tar czf /backup/qdrant_data.tar.gz -C /data .
docker run --rm -v influx_data:/data -v $BACKUP_DIR/$DATE:/backup alpine tar czf /backup/influx_data.tar.gz -C /data .
docker run --rm -v redis_data:/data -v $BACKUP_DIR/$DATE:/backup alpine tar czf /backup/redis_data.tar.gz -C /data .
docker run --rm -v grafana_data:/data -v $BACKUP_DIR/$DATE:/backup alpine tar czf /backup/grafana_data.tar.gz -C /data .

# Sauvegarde des configurations
cp -r config $BACKUP_DIR/$DATE/
cp docker-compose.yml $BACKUP_DIR/$DATE/
cp .env $BACKUP_DIR/$DATE/

# Sauvegarde des logs
cp -r logs $BACKUP_DIR/$DATE/

# Compression de la sauvegarde
cd $BACKUP_DIR
tar czf ai-devsecops-backup-$DATE.tar.gz $DATE/
rm -rf $DATE/

# Nettoyage des anciennes sauvegardes (garde 7 jours)
find $BACKUP_DIR -name "ai-devsecops-backup-*.tar.gz" -mtime +7 -delete

echo "Sauvegarde terminée: ai-devsecops-backup-$DATE.tar.gz"
```

### Script de Récupération
```bash
#!/bin/bash
# restore.sh

BACKUP_FILE=$1
BACKUP_DIR="/backup/ai-devsecops"
RESTORE_DIR="/tmp/restore"

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup-file>"
    exit 1
fi

# Arrêt des services
docker compose down

# Extraction de la sauvegarde
mkdir -p $RESTORE_DIR
tar xzf $BACKUP_FILE -C $RESTORE_DIR
cd $RESTORE_DIR/*

# Restauration des volumes
docker run --rm -v qdrant_data:/data -v $(pwd):/backup alpine tar xzf /backup/qdrant_data.tar.gz -C /data
docker run --rm -v influx_data:/data -v $(pwd):/backup alpine tar xzf /backup/influx_data.tar.gz -C /data
docker run --rm -v redis_data:/data -v $(pwd):/backup alpine tar xzf /backup/redis_data.tar.gz -C /data
docker run --rm -v grafana_data:/data -v $(pwd):/backup alpine tar xzf /backup/grafana_data.tar.gz -C /data

# Restauration des configurations
cp -r config/* /path/to/ai-devsecops-pipeline/config/
cp docker-compose.yml /path/to/ai-devsecops-pipeline/
cp .env /path/to/ai-devsecops-pipeline/

# Redémarrage des services
cd /path/to/ai-devsecops-pipeline
docker compose up -d

# Nettoyage
rm -rf $RESTORE_DIR

echo "Récupération terminée"
```

## 8. Maintenance et Mises à Jour

### Script de Mise à Jour
```bash
#!/bin/bash
# update.sh

# Sauvegarde avant mise à jour
./backup.sh

# Mise à jour des images Docker
docker compose pull

# Redémarrage des services
docker compose up -d

# Vérification du statut
docker compose ps

# Tests de santé
curl -f http://localhost:8000/health
curl -f http://localhost:6333/health
curl -f http://localhost:8086/health

echo "Mise à jour terminée"
```

### Monitoring des Performances
```bash
# Surveillance des ressources
docker stats

# Surveillance des logs
docker compose logs -f --tail=100

# Surveillance des métriques
curl -s http://localhost:8000/metrics | grep ai_

# Surveillance de l'espace disque
df -h
du -sh /var/lib/docker/volumes/
```

## 9. Dépannage

### Problèmes Courants

#### Service AI Orchestrator ne démarre pas
```bash
# Vérification des logs
docker compose logs ai-orchestrator

# Vérification des variables d'environnement
docker compose config

# Test de connectivité aux dépendances
docker exec ai-orchestrator curl -f http://qdrant:6333/health
docker exec ai-orchestrator curl -f http://influxdb:8086/health
```

#### Problèmes de Performance
```bash
# Vérification des ressources
docker stats

# Optimisation de la mémoire
# Ajout dans docker-compose.yml:
# deploy:
#   resources:
#     limits:
#       memory: 2G
#     reservations:
#       memory: 1G

# Optimisation du cache Redis
redis-cli config set maxmemory 1gb
redis-cli config set maxmemory-policy allkeys-lru
```

#### Problèmes de Connectivité Jenkins
```bash
# Test de connectivité depuis Jenkins
curl -f http://ai-orchestrator:8000/health

# Vérification des credentials
# Dans Jenkins > Manage Jenkins > Manage Credentials

# Test d'authentification
curl -X POST "http://ai-orchestrator:8000/api/v1/security/analyze" \
  -H "Authorization: Bearer your-token" \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}'
```

### Logs et Debugging
```bash
# Activation du mode debug
# Dans .env:
LOG_LEVEL=DEBUG

# Redémarrage avec logs détaillés
docker compose down
docker compose up -d
docker compose logs -f ai-orchestrator

# Logs spécifiques par service
docker compose logs -f qdrant
docker compose logs -f influxdb
docker compose logs -f redis
```

## 10. Sécurité du Déploiement

### Hardening du Système
```bash
# Configuration du pare-feu
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 8000/tcp
sudo ufw allow 6333/tcp
sudo ufw allow 8086/tcp
sudo ufw allow 3000/tcp
sudo ufw enable

# Configuration SSL/TLS (optionnel)
# Installation de certbot
sudo apt install certbot

# Génération de certificats
sudo certbot certonly --standalone -d ai-orchestrator.company.local

# Configuration nginx reverse proxy
sudo apt install nginx
# Configuration nginx avec SSL
```

### Sécurisation des Données
```bash
# Chiffrement des volumes
# Installation de LUKS
sudo apt install cryptsetup

# Chiffrement du volume de données
sudo cryptsetup luksFormat /dev/sdb
sudo cryptsetup luksOpen /dev/sdb encrypted_data

# Montage du volume chiffré
sudo mkfs.ext4 /dev/mapper/encrypted_data
sudo mount /dev/mapper/encrypted_data /data
```

Ce guide de déploiement complet vous permet de déployer et maintenir votre pipeline AI DevSecOps de manière sécurisée et efficace.
