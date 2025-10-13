# Guidelines Sécurité - AI DevSecOps Pipeline

## Vue d'Ensemble Sécurité

### Framework de Sécurité IA
```
┌─────────────────────────────────────────────────────────────┐
│                    Sécurité IA                             │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Protection  │  │ Anonymisation│  │ Audit &     │        │
│  │ Données     │  │ & Chiffrement│  │ Compliance  │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Validation  │  │ Monitoring  │  │ Incident    │        │
│  │ IA          │  │ Sécurité    │  │ Response    │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## 1. Standards et Compliance

### Standards Applicables
- **OWASP Top 10 2021**: Vulnérabilités applicatives
- **OWASP AI Security Guidelines**: Sécurité des systèmes IA
- **ISO 27001**: Système de management de la sécurité
- **RGPD**: Protection des données personnelles
- **NIST Cybersecurity Framework**: Gestion des risques cybersécurité
- **PCI DSS**: Sécurité des données de cartes de paiement (si applicable)

### Matrice de Conformité
| Standard | Niveau | Exigences | Implémentation |
|----------|--------|-----------|----------------|
| OWASP Top 10 | Critique | A01-A10 | Validation automatique + IA |
| RGPD | Critique | Art. 25, 32, 35 | Anonymisation + audit trail |
| ISO 27001 | Important | A.12.6, A.14.1 | Monitoring + documentation |
| NIST CSF | Important | PR.AC, PR.DS, DE.CM | Détection + réponse |

## 2. Protection des Données

### Classification des Données
```python
# data_classification.py
class DataClassification:
    PUBLIC = "PUBLIC"           # Données publiques
    INTERNAL = "INTERNAL"       # Données internes
    CONFIDENTIAL = "CONFIDENTIAL"  # Données confidentielles
    RESTRICTED = "RESTRICTED"   # Données restreintes
    
    SENSITIVE_PATTERNS = {
        'financial': [
            r'\b\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}\b',  # Cartes de crédit
            r'\b\d{2}[-\s]?\d{2}[-\s]?\d{4}\b',              # Comptes bancaires
            r'\b\d{3}[-\s]?\d{3}[-\s]?\d{3}\b'               # SIRET/SIREN
        ],
        'personal': [
            r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',  # Emails
            r'\b0[1-9](?:[0-9]{8})\b',                                # Téléphones
            r'\b\d{1,2}[-\s]?\d{1,2}[-\s]?\d{4}\b'                   # Dates de naissance
        ],
        'credentials': [
            r'password\s*=\s*["\'][^"\']+["\']',
            r'api[_-]?key\s*=\s*["\'][^"\']+["\']',
            r'secret\s*=\s*["\'][^"\']+["\']',
            r'token\s*=\s*["\'][^"\']+["\']'
        ]
    }
```

### Anonymisation des Données
```python
# anonymization.py
import re
import hashlib
from typing import Dict, Any

class DataAnonymizer:
    def __init__(self):
        self.patterns = DataClassification.SENSITIVE_PATTERNS
        self.salt = os.getenv('ANONYMIZATION_SALT', 'default-salt')
    
    def anonymize_code(self, code: str) -> str:
        """Anonymise le code source avant envoi à l'IA"""
        anonymized_code = code
        
        for category, patterns in self.patterns.items():
            for pattern in patterns:
                anonymized_code = re.sub(
                    pattern, 
                    f"[{category.upper()}_REDACTED]", 
                    anonymized_code, 
                    flags=re.IGNORECASE
                )
        
        return anonymized_code
    
    def anonymize_metadata(self, metadata: Dict[str, Any]) -> Dict[str, Any]:
        """Anonymise les métadonnées"""
        anonymized = {}
        
        for key, value in metadata.items():
            if isinstance(value, str):
                anonymized[key] = self.anonymize_text(value)
            elif isinstance(value, dict):
                anonymized[key] = self.anonymize_metadata(value)
            elif isinstance(value, list):
                anonymized[key] = [
                    self.anonymize_text(item) if isinstance(item, str) else item
                    for item in value
                ]
            else:
                anonymized[key] = value
        
        return anonymized
    
    def anonymize_text(self, text: str) -> str:
        """Anonymise un texte générique"""
        anonymized_text = text
        
        for category, patterns in self.patterns.items():
            for pattern in patterns:
                anonymized_text = re.sub(
                    pattern, 
                    f"[{category.upper()}_REDACTED]", 
                    anonymized_text, 
                    flags=re.IGNORECASE
                )
        
        return anonymized_text
    
    def hash_sensitive_data(self, data: str) -> str:
        """Crée un hash des données sensibles pour traçabilité"""
        return hashlib.sha256(f"{data}{self.salt}".encode()).hexdigest()[:16]
```

### Chiffrement des Données
```python
# encryption.py
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import base64
import os

class DataEncryption:
    def __init__(self):
        self.key = self._derive_key()
        self.cipher = Fernet(self.key)
    
    def _derive_key(self) -> bytes:
        """Dérive une clé de chiffrement"""
        password = os.getenv('ENCRYPTION_PASSWORD', 'default-password').encode()
        salt = os.getenv('ENCRYPTION_SALT', 'default-salt').encode()
        
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=salt,
            iterations=100000,
        )
        
        key = base64.urlsafe_b64encode(kdf.derive(password))
        return key
    
    def encrypt_data(self, data: str) -> str:
        """Chiffre les données sensibles"""
        encrypted_data = self.cipher.encrypt(data.encode())
        return base64.urlsafe_b64encode(encrypted_data).decode()
    
    def decrypt_data(self, encrypted_data: str) -> str:
        """Déchiffre les données sensibles"""
        encrypted_bytes = base64.urlsafe_b64decode(encrypted_data.encode())
        decrypted_data = self.cipher.decrypt(encrypted_bytes)
        return decrypted_data.decode()
```

## 3. Sécurité des Agents IA

### Validation des Entrées IA
```python
# input_validation.py
from pydantic import BaseModel, validator, Field
from typing import List, Optional
import re

class SecurityAnalysisRequest(BaseModel):
    cve_id: str = Field(..., regex=r"^CVE-\d{4}-\d{4,7}$")
    cvss_score: float = Field(..., ge=0.0, le=10.0)
    affected_components: List[str] = Field(..., min_items=1, max_items=50)
    code_context: Optional[str] = Field(None, max_length=10000)
    environment: Optional[str] = Field(None, regex=r"^(TEST|STAGING|PRODUCTION)$")
    
    @validator('code_context')
    def validate_code_context(cls, v):
        if v:
            # Vérification de la présence de données sensibles
            sensitive_patterns = [
                r'password\s*=\s*["\'][^"\']+["\']',
                r'api[_-]?key\s*=\s*["\'][^"\']+["\']',
                r'secret\s*=\s*["\'][^"\']+["\']'
            ]
            
            for pattern in sensitive_patterns:
                if re.search(pattern, v, re.IGNORECASE):
                    raise ValueError("Données sensibles détectées dans le contexte code")
        
        return v
    
    @validator('affected_components')
    def validate_components(cls, v):
        # Vérification des composants malveillants
        malicious_patterns = [
            r'<script>',
            r'javascript:',
            r'eval\(',
            r'exec\('
        ]
        
        for component in v:
            for pattern in malicious_patterns:
                if re.search(pattern, component, re.IGNORECASE):
                    raise ValueError(f"Composant suspect détecté: {component}")
        
        return v
```

### Validation des Sorties IA
```python
# output_validation.py
class SecurityAnalysisResponse(BaseModel):
    classification: str = Field(..., regex=r"^(REAL_THREAT|FALSE_POSITIVE|NEEDS_REVIEW)$")
    confidence_score: float = Field(..., ge=0.0, le=1.0)
    risk_level: str = Field(..., regex=r"^(LOW|MEDIUM|HIGH|CRITICAL)$")
    reasoning: str = Field(..., max_length=5000)
    recommended_action: str = Field(..., max_length=2000)
    
    @validator('reasoning')
    def validate_reasoning(cls, v):
        # Vérification de la cohérence du raisonnement
        if len(v) < 50:
            raise ValueError("Raisonnement trop court")
        
        # Vérification de l'absence de contenu malveillant
        malicious_patterns = [
            r'<script>',
            r'javascript:',
            r'eval\(',
            r'exec\('
        ]
        
        for pattern in malicious_patterns:
            if re.search(pattern, v, re.IGNORECASE):
                raise ValueError("Contenu malveillant détecté dans le raisonnement")
        
        return v
    
    @validator('recommended_action')
    def validate_recommended_action(cls, v):
        # Vérification de la sécurité des actions recommandées
        dangerous_actions = [
            'rm -rf',
            'del /f',
            'format',
            'shutdown',
            'reboot'
        ]
        
        for action in dangerous_actions:
            if action.lower() in v.lower():
                raise ValueError(f"Action dangereuse détectée: {action}")
        
        return v
```

### Seuils de Confiance
```python
# confidence_thresholds.py
class ConfidenceThresholds:
    # Seuils par type d'agent
    SECURITY_ANALYST = {
        'auto_action': 0.85,      # Action automatique si confiance >= 85%
        'human_review': 0.70,     # Review humaine si confiance >= 70%
        'reject': 0.50            # Rejet si confiance < 50%
    }
    
    QUALITY_GUARDIAN = {
        'auto_action': 0.80,
        'human_review': 0.65,
        'reject': 0.45
    }
    
    DEPLOYMENT_OPTIMIZER = {
        'auto_action': 0.75,
        'human_review': 0.60,
        'reject': 0.40
    }
    
    @classmethod
    def get_threshold(cls, agent_type: str, threshold_type: str) -> float:
        """Récupère le seuil de confiance pour un agent"""
        thresholds = getattr(cls, agent_type.upper(), {})
        return thresholds.get(threshold_type, 0.50)
    
    @classmethod
    def should_auto_action(cls, agent_type: str, confidence: float) -> bool:
        """Détermine si une action automatique est autorisée"""
        threshold = cls.get_threshold(agent_type, 'auto_action')
        return confidence >= threshold
    
    @classmethod
    def requires_human_review(cls, agent_type: str, confidence: float) -> bool:
        """Détermine si une review humaine est requise"""
        auto_threshold = cls.get_threshold(agent_type, 'auto_action')
        review_threshold = cls.get_threshold(agent_type, 'human_review')
        return review_threshold <= confidence < auto_threshold
```

## 4. Monitoring et Détection

### Monitoring de Sécurité IA
```python
# security_monitoring.py
import logging
from datetime import datetime
from typing import Dict, List, Any

class SecurityMonitor:
    def __init__(self):
        self.logger = logging.getLogger('security_monitor')
        self.alert_thresholds = {
            'high_confidence_false_positive': 0.1,  # 10% max de faux positifs avec haute confiance
            'low_confidence_real_threat': 0.05,     # 5% max de vraies menaces avec basse confiance
            'api_error_rate': 0.05,                 # 5% max d'erreurs API
            'response_time_p95': 10.0               # 10s max pour p95
        }
    
    def monitor_ai_decision(self, decision: Dict[str, Any]) -> None:
        """Surveille une décision IA pour détecter des anomalies"""
        try:
            # Vérification des métriques de confiance
            self._check_confidence_metrics(decision)
            
            # Vérification des patterns suspects
            self._check_suspicious_patterns(decision)
            
            # Enregistrement pour audit
            self._log_decision(decision)
            
        except Exception as e:
            self.logger.error(f"Erreur lors du monitoring IA: {e}")
            self._trigger_security_alert("MONITORING_ERROR", str(e))
    
    def _check_confidence_metrics(self, decision: Dict[str, Any]) -> None:
        """Vérifie les métriques de confiance"""
        confidence = decision.get('confidence_score', 0.0)
        classification = decision.get('classification', '')
        
        # Détection de faux positifs avec haute confiance
        if classification == 'FALSE_POSITIVE' and confidence > 0.9:
            self._trigger_security_alert(
                "HIGH_CONFIDENCE_FALSE_POSITIVE",
                f"Faux positif avec confiance élevée: {confidence}"
            )
        
        # Détection de vraies menaces avec basse confiance
        if classification == 'REAL_THREAT' and confidence < 0.6:
            self._trigger_security_alert(
                "LOW_CONFIDENCE_REAL_THREAT",
                f"Vraie menace avec confiance faible: {confidence}"
            )
    
    def _check_suspicious_patterns(self, decision: Dict[str, Any]) -> None:
        """Vérifie les patterns suspects dans les décisions"""
        reasoning = decision.get('reasoning', '')
        
        # Détection de patterns suspects dans le raisonnement
        suspicious_patterns = [
            r'<script>',
            r'javascript:',
            r'eval\(',
            r'exec\(',
            r'rm -rf',
            r'del /f'
        ]
        
        for pattern in suspicious_patterns:
            if re.search(pattern, reasoning, re.IGNORECASE):
                self._trigger_security_alert(
                    "SUSPICIOUS_REASONING",
                    f"Pattern suspect détecté dans le raisonnement: {pattern}"
                )
    
    def _log_decision(self, decision: Dict[str, Any]) -> None:
        """Enregistre la décision pour audit"""
        log_entry = {
            'timestamp': datetime.utcnow().isoformat(),
            'decision': decision,
            'user': decision.get('metadata', {}).get('user', 'unknown'),
            'build_id': decision.get('metadata', {}).get('build_id', 'unknown')
        }
        
        self.logger.info(f"Decision IA: {log_entry}")
    
    def _trigger_security_alert(self, alert_type: str, message: str) -> None:
        """Déclenche une alerte de sécurité"""
        alert = {
            'type': alert_type,
            'message': message,
            'timestamp': datetime.utcnow().isoformat(),
            'severity': 'HIGH'
        }
        
        self.logger.warning(f"ALERTE SÉCURITÉ: {alert}")
        
        # Envoi vers système d'alerte (Slack, email, etc.)
        self._send_alert(alert)
    
    def _send_alert(self, alert: Dict[str, Any]) -> None:
        """Envoie l'alerte vers les systèmes externes"""
        # Implémentation spécifique selon votre setup
        pass
```

### Détection d'Anomalies
```python
# anomaly_detection.py
import numpy as np
from sklearn.ensemble import IsolationForest
from typing import List, Dict, Any

class AnomalyDetector:
    def __init__(self):
        self.models = {
            'confidence_scores': IsolationForest(contamination=0.1),
            'response_times': IsolationForest(contamination=0.1),
            'decision_patterns': IsolationForest(contamination=0.1)
        }
        self.historical_data = {
            'confidence_scores': [],
            'response_times': [],
            'decision_patterns': []
        }
    
    def detect_anomalies(self, decision: Dict[str, Any]) -> List[str]:
        """Détecte les anomalies dans une décision IA"""
        anomalies = []
        
        # Anomalies de confiance
        confidence_anomalies = self._detect_confidence_anomalies(decision)
        anomalies.extend(confidence_anomalies)
        
        # Anomalies de temps de réponse
        response_anomalies = self._detect_response_time_anomalies(decision)
        anomalies.extend(response_anomalies)
        
        # Anomalies de patterns
        pattern_anomalies = self._detect_pattern_anomalies(decision)
        anomalies.extend(pattern_anomalies)
        
        return anomalies
    
    def _detect_confidence_anomalies(self, decision: Dict[str, Any]) -> List[str]:
        """Détecte les anomalies de confiance"""
        confidence = decision.get('confidence_score', 0.0)
        self.historical_data['confidence_scores'].append(confidence)
        
        if len(self.historical_data['confidence_scores']) > 100:
            # Entraînement du modèle
            scores = np.array(self.historical_data['confidence_scores'][-100:])
            self.models['confidence_scores'].fit(scores.reshape(-1, 1))
            
            # Prédiction
            prediction = self.models['confidence_scores'].predict([[confidence]])
            
            if prediction[0] == -1:  # Anomalie détectée
                return [f"Anomalie de confiance détectée: {confidence}"]
        
        return []
    
    def _detect_response_time_anomalies(self, decision: Dict[str, Any]) -> List[str]:
        """Détecte les anomalies de temps de réponse"""
        response_time = decision.get('metadata', {}).get('processing_time', 0.0)
        self.historical_data['response_times'].append(response_time)
        
        if len(self.historical_data['response_times']) > 100:
            times = np.array(self.historical_data['response_times'][-100:])
            self.models['response_times'].fit(times.reshape(-1, 1))
            
            prediction = self.models['response_times'].predict([[response_time]])
            
            if prediction[0] == -1:
                return [f"Anomalie de temps de réponse détectée: {response_time}s"]
        
        return []
    
    def _detect_pattern_anomalies(self, decision: Dict[str, Any]) -> List[str]:
        """Détecte les anomalies de patterns"""
        # Extraction de features du pattern
        features = self._extract_pattern_features(decision)
        self.historical_data['decision_patterns'].append(features)
        
        if len(self.historical_data['decision_patterns']) > 100:
            patterns = np.array(self.historical_data['decision_patterns'][-100:])
            self.models['decision_patterns'].fit(patterns)
            
            prediction = self.models['decision_patterns'].predict([features])
            
            if prediction[0] == -1:
                return ["Anomalie de pattern de décision détectée"]
        
        return []
    
    def _extract_pattern_features(self, decision: Dict[str, Any]) -> List[float]:
        """Extrait les features d'un pattern de décision"""
        return [
            len(decision.get('reasoning', '')),
            len(decision.get('recommended_action', '')),
            decision.get('confidence_score', 0.0),
            len(decision.get('mitigation_steps', [])),
            len(decision.get('related_cves', []))
        ]
```

## 5. Audit et Traçabilité

### Audit Trail
```python
# audit_trail.py
from datetime import datetime
from typing import Dict, Any, List
import json
import hashlib

class AuditTrail:
    def __init__(self):
        self.audit_logs = []
    
    def log_ai_decision(self, decision: Dict[str, Any]) -> str:
        """Enregistre une décision IA dans l'audit trail"""
        audit_entry = {
            'id': self._generate_audit_id(),
            'timestamp': datetime.utcnow().isoformat(),
            'type': 'AI_DECISION',
            'agent': decision.get('agent', 'unknown'),
            'classification': decision.get('classification', 'unknown'),
            'confidence_score': decision.get('confidence_score', 0.0),
            'input_hash': self._hash_input(decision.get('input', {})),
            'output_hash': self._hash_output(decision.get('output', {})),
            'user': decision.get('metadata', {}).get('user', 'unknown'),
            'build_id': decision.get('metadata', {}).get('build_id', 'unknown'),
            'compliance_flags': self._check_compliance(decision)
        }
        
        self.audit_logs.append(audit_entry)
        self._persist_audit_entry(audit_entry)
        
        return audit_entry['id']
    
    def log_data_access(self, user: str, data_type: str, action: str) -> str:
        """Enregistre un accès aux données"""
        audit_entry = {
            'id': self._generate_audit_id(),
            'timestamp': datetime.utcnow().isoformat(),
            'type': 'DATA_ACCESS',
            'user': user,
            'data_type': data_type,
            'action': action,
            'compliance_flags': ['GDPR_ACCESS_LOG']
        }
        
        self.audit_logs.append(audit_entry)
        self._persist_audit_entry(audit_entry)
        
        return audit_entry['id']
    
    def log_configuration_change(self, user: str, config: Dict[str, Any]) -> str:
        """Enregistre un changement de configuration"""
        audit_entry = {
            'id': self._generate_audit_id(),
            'timestamp': datetime.utcnow().isoformat(),
            'type': 'CONFIG_CHANGE',
            'user': user,
            'config_hash': self._hash_config(config),
            'compliance_flags': ['CONFIG_AUDIT']
        }
        
        self.audit_logs.append(audit_entry)
        self._persist_audit_entry(audit_entry)
        
        return audit_entry['id']
    
    def _generate_audit_id(self) -> str:
        """Génère un ID unique pour l'audit"""
        timestamp = datetime.utcnow().strftime('%Y%m%d%H%M%S')
        random_suffix = hashlib.md5(f"{timestamp}{len(self.audit_logs)}".encode()).hexdigest()[:8]
        return f"AUDIT_{timestamp}_{random_suffix}"
    
    def _hash_input(self, input_data: Dict[str, Any]) -> str:
        """Crée un hash des données d'entrée"""
        input_str = json.dumps(input_data, sort_keys=True)
        return hashlib.sha256(input_str.encode()).hexdigest()[:16]
    
    def _hash_output(self, output_data: Dict[str, Any]) -> str:
        """Crée un hash des données de sortie"""
        output_str = json.dumps(output_data, sort_keys=True)
        return hashlib.sha256(output_str.encode()).hexdigest()[:16]
    
    def _hash_config(self, config: Dict[str, Any]) -> str:
        """Crée un hash de la configuration"""
        config_str = json.dumps(config, sort_keys=True)
        return hashlib.sha256(config_str.encode()).hexdigest()[:16]
    
    def _check_compliance(self, decision: Dict[str, Any]) -> List[str]:
        """Vérifie la conformité de la décision"""
        compliance_flags = []
        
        # Vérification RGPD
        if decision.get('data_sensitivity') in ['CONFIDENTIAL', 'RESTRICTED']:
            compliance_flags.append('GDPR_PROCESSING')
        
        # Vérification ISO 27001
        if decision.get('classification') == 'REAL_THREAT':
            compliance_flags.append('ISO27001_INCIDENT')
        
        # Vérification OWASP
        if decision.get('risk_level') == 'CRITICAL':
            compliance_flags.append('OWASP_CRITICAL')
        
        return compliance_flags
    
    def _persist_audit_entry(self, entry: Dict[str, Any]) -> None:
        """Persiste l'entrée d'audit"""
        # Envoi vers base de données d'audit
        # Envoi vers SIEM
        # Envoi vers système de logging centralisé
        pass
    
    def get_audit_report(self, start_date: datetime, end_date: datetime) -> Dict[str, Any]:
        """Génère un rapport d'audit"""
        filtered_logs = [
            log for log in self.audit_logs
            if start_date <= datetime.fromisoformat(log['timestamp']) <= end_date
        ]
        
        return {
            'period': {
                'start': start_date.isoformat(),
                'end': end_date.isoformat()
            },
            'total_entries': len(filtered_logs),
            'by_type': self._group_by_type(filtered_logs),
            'by_user': self._group_by_user(filtered_logs),
            'compliance_summary': self._get_compliance_summary(filtered_logs),
            'entries': filtered_logs
        }
    
    def _group_by_type(self, logs: List[Dict[str, Any]]) -> Dict[str, int]:
        """Groupe les logs par type"""
        types = {}
        for log in logs:
            log_type = log['type']
            types[log_type] = types.get(log_type, 0) + 1
        return types
    
    def _group_by_user(self, logs: List[Dict[str, Any]]) -> Dict[str, int]:
        """Groupe les logs par utilisateur"""
        users = {}
        for log in logs:
            user = log.get('user', 'unknown')
            users[user] = users.get(user, 0) + 1
        return users
    
    def _get_compliance_summary(self, logs: List[Dict[str, Any]]) -> Dict[str, int]:
        """Résumé de conformité"""
        compliance = {}
        for log in logs:
            for flag in log.get('compliance_flags', []):
                compliance[flag] = compliance.get(flag, 0) + 1
        return compliance
```

## 6. Gestion des Incidents

### Plan de Réponse aux Incidents
```python
# incident_response.py
from enum import Enum
from datetime import datetime
from typing import Dict, List, Any

class IncidentSeverity(Enum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"
    CRITICAL = "CRITICAL"

class IncidentType(Enum):
    SECURITY_BREACH = "SECURITY_BREACH"
    DATA_LEAK = "DATA_LEAK"
    AI_MANIPULATION = "AI_MANIPULATION"
    SYSTEM_COMPROMISE = "SYSTEM_COMPROMISE"
    COMPLIANCE_VIOLATION = "COMPLIANCE_VIOLATION"

class IncidentResponse:
    def __init__(self):
        self.incidents = []
        self.response_team = {
            'security_lead': 'security@company.com',
            'devops_lead': 'devops@company.com',
            'compliance_officer': 'compliance@company.com',
            'cto': 'cto@company.com'
        }
    
    def create_incident(self, incident_type: IncidentType, severity: IncidentSeverity, 
                       description: str, evidence: Dict[str, Any]) -> str:
        """Crée un incident de sécurité"""
        incident = {
            'id': self._generate_incident_id(),
            'type': incident_type.value,
            'severity': severity.value,
            'description': description,
            'evidence': evidence,
            'status': 'OPEN',
            'created_at': datetime.utcnow().isoformat(),
            'assigned_to': self._assign_incident(severity),
            'timeline': []
        }
        
        self.incidents.append(incident)
        self._notify_response_team(incident)
        
        return incident['id']
    
    def handle_ai_security_incident(self, decision: Dict[str, Any], anomaly: str) -> str:
        """Gère un incident de sécurité IA"""
        incident_type = IncidentType.AI_MANIPULATION
        severity = self._determine_severity(decision, anomaly)
        
        evidence = {
            'ai_decision': decision,
            'anomaly': anomaly,
            'confidence_score': decision.get('confidence_score', 0.0),
            'classification': decision.get('classification', 'unknown'),
            'timestamp': datetime.utcnow().isoformat()
        }
        
        description = f"Incident IA détecté: {anomaly}"
        
        return self.create_incident(incident_type, severity, description, evidence)
    
    def _determine_severity(self, decision: Dict[str, Any], anomaly: str) -> IncidentSeverity:
        """Détermine la sévérité de l'incident"""
        confidence = decision.get('confidence_score', 0.0)
        classification = decision.get('classification', '')
        
        # Logique de détermination de sévérité
        if 'HIGH_CONFIDENCE_FALSE_POSITIVE' in anomaly:
            return IncidentSeverity.HIGH
        elif 'LOW_CONFIDENCE_REAL_THREAT' in anomaly:
            return IncidentSeverity.CRITICAL
        elif classification == 'REAL_THREAT' and confidence < 0.6:
            return IncidentSeverity.HIGH
        else:
            return IncidentSeverity.MEDIUM
    
    def _assign_incident(self, severity: IncidentSeverity) -> str:
        """Assigne l'incident à l'équipe appropriée"""
        if severity == IncidentSeverity.CRITICAL:
            return self.response_team['cto']
        elif severity == IncidentSeverity.HIGH:
            return self.response_team['security_lead']
        else:
            return self.response_team['devops_lead']
    
    def _notify_response_team(self, incident: Dict[str, Any]) -> None:
        """Notifie l'équipe de réponse"""
        # Envoi d'email d'alerte
        # Notification Slack
        # Création de ticket Jira
        pass
    
    def _generate_incident_id(self) -> str:
        """Génère un ID unique pour l'incident"""
        timestamp = datetime.utcnow().strftime('%Y%m%d%H%M%S')
        return f"INC_{timestamp}"
```

## 7. Configuration Sécurité

### Configuration Sécurisée
```python
# security_config.py
import os
from typing import Dict, Any

class SecurityConfig:
    def __init__(self):
        self.config = {
            'data_protection': {
                'anonymization_enabled': True,
                'encryption_enabled': True,
                'data_retention_days': 90,
                'sensitive_data_patterns': [
                    r'password\s*=\s*["\'][^"\']+["\']',
                    r'api[_-]?key\s*=\s*["\'][^"\']+["\']',
                    r'secret\s*=\s*["\'][^"\']+["\']'
                ]
            },
            'ai_security': {
                'confidence_thresholds': {
                    'security_analyst': 0.85,
                    'quality_guardian': 0.80,
                    'deployment_optimizer': 0.75
                },
                'max_retry_attempts': 3,
                'timeout_seconds': 30,
                'rate_limiting': {
                    'requests_per_minute': 100,
                    'burst_limit': 20
                }
            },
            'monitoring': {
                'anomaly_detection_enabled': True,
                'audit_logging_enabled': True,
                'real_time_alerts': True,
                'alert_channels': ['email', 'slack', 'jira']
            },
            'compliance': {
                'gdpr_enabled': True,
                'iso27001_enabled': True,
                'owasp_enabled': True,
                'audit_retention_years': 7
            }
        }
    
    def get_config(self, section: str) -> Dict[str, Any]:
        """Récupère la configuration d'une section"""
        return self.config.get(section, {})
    
    def update_config(self, section: str, key: str, value: Any) -> None:
        """Met à jour la configuration"""
        if section in self.config:
            self.config[section][key] = value
        else:
            self.config[section] = {key: value}
    
    def validate_config(self) -> List[str]:
        """Valide la configuration de sécurité"""
        errors = []
        
        # Validation des seuils de confiance
        thresholds = self.config['ai_security']['confidence_thresholds']
        for agent, threshold in thresholds.items():
            if not 0.0 <= threshold <= 1.0:
                errors.append(f"Seuil de confiance invalide pour {agent}: {threshold}")
        
        # Validation de la rétention des données
        retention = self.config['data_protection']['data_retention_days']
        if retention < 30 or retention > 365:
            errors.append(f"Rétention des données invalide: {retention} jours")
        
        return errors
```

## 8. Tests de Sécurité

### Tests de Sécurité IA
```python
# security_tests.py
import pytest
from unittest.mock import Mock, patch

class TestAISecurity:
    
    def test_data_anonymization(self):
        """Test de l'anonymisation des données"""
        anonymizer = DataAnonymizer()
        
        # Test avec données sensibles
        sensitive_code = """
        password = "secret123"
        api_key = "sk-1234567890"
        email = "user@company.com"
        """
        
        anonymized = anonymizer.anonymize_code(sensitive_code)
        
        assert "password" not in anonymized
        assert "secret123" not in anonymized
        assert "api_key" not in anonymized
        assert "sk-1234567890" not in anonymized
        assert "user@company.com" not in anonymized
        assert "CREDENTIALS_REDACTED" in anonymized
        assert "PERSONAL_REDACTED" in anonymized
    
    def test_input_validation(self):
        """Test de validation des entrées"""
        from input_validation import SecurityAnalysisRequest
        
        # Test avec données valides
        valid_data = {
            "cve_id": "CVE-2024-1234",
            "cvss_score": 9.8,
            "affected_components": ["System.Text.Json"],
            "code_context": "JSON parsing code"
        }
        
        request = SecurityAnalysisRequest(**valid_data)
        assert request.cve_id == "CVE-2024-1234"
        assert request.cvss_score == 9.8
        
        # Test avec données invalides
        with pytest.raises(ValueError):
            SecurityAnalysisRequest(
                cve_id="INVALID-CVE",
                cvss_score=9.8,
                affected_components=["System.Text.Json"]
            )
    
    def test_confidence_thresholds(self):
        """Test des seuils de confiance"""
        from confidence_thresholds import ConfidenceThresholds
        
        # Test seuil d'action automatique
        assert ConfidenceThresholds.should_auto_action('security_analyst', 0.9) == True
        assert ConfidenceThresholds.should_auto_action('security_analyst', 0.8) == False
        
        # Test seuil de review humaine
        assert ConfidenceThresholds.requires_human_review('security_analyst', 0.75) == True
        assert ConfidenceThresholds.requires_human_review('security_analyst', 0.9) == False
    
    def test_anomaly_detection(self):
        """Test de détection d'anomalies"""
        detector = AnomalyDetector()
        
        # Test avec décision normale
        normal_decision = {
            'confidence_score': 0.85,
            'classification': 'REAL_THREAT',
            'reasoning': 'Vulnérabilité exploitable',
            'metadata': {'processing_time': 3.2}
        }
        
        anomalies = detector.detect_anomalies(normal_decision)
        assert len(anomalies) == 0
        
        # Test avec décision anormale
        abnormal_decision = {
            'confidence_score': 0.95,
            'classification': 'FALSE_POSITIVE',
            'reasoning': 'Vulnérabilité non applicable',
            'metadata': {'processing_time': 15.0}
        }
        
        anomalies = detector.detect_anomalies(abnormal_decision)
        assert len(anomalies) > 0
    
    def test_audit_trail(self):
        """Test de l'audit trail"""
        audit = AuditTrail()
        
        decision = {
            'agent': 'security_analyst',
            'classification': 'REAL_THREAT',
            'confidence_score': 0.85,
            'input': {'cve_id': 'CVE-2024-1234'},
            'output': {'recommended_action': 'Update immediately'},
            'metadata': {'user': 'jenkins-bot', 'build_id': 'BUILD-123'}
        }
        
        audit_id = audit.log_ai_decision(decision)
        assert audit_id.startswith('AUDIT_')
        assert len(audit.audit_logs) == 1
        
        # Vérification des flags de conformité
        log_entry = audit.audit_logs[0]
        assert 'compliance_flags' in log_entry
        assert 'GDPR_PROCESSING' in log_entry['compliance_flags']
```

Ces guidelines de sécurité complètes assurent la protection des données, la conformité réglementaire et la sécurité des agents IA dans votre pipeline DevSecOps.
