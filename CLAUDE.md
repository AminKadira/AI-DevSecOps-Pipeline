# CLAUDE.md - AI Assistant Guide

## Project Overview

**AI DevSecOps Pipeline** is an intelligent CI/CD security automation platform that uses AI agents to analyze security vulnerabilities, code quality, deployment performance, and test results. The project aims to reduce manual security triage time by 87% and improve vulnerability detection accuracy by 70%.

### Quick Facts
- **Target Application**: SPF Invoice Service (.NET 8.0)
- **Primary Goal**: Automate CI/CD security analysis using AI
- **Tech Stack**: Python 3.11 (FastAPI), Claude 3.5 Sonnet, Jenkins, Qdrant, InfluxDB
- **Environment**: On-premise Ubuntu 22.04 VM (8 cores, 32GB RAM)
- **Budget**: €2,500 setup + €100/year recurring
- **Expected ROI**: €26,540/year (v1.0) + €48,360/year (v2.0)

## Repository Structure

```
AI-DevSecOps-Pipeline/
├── .git/                           # Git repository metadata
├── .gitignore                      # Jenkins-specific gitignore (JENKINS_HOME)
├── ai-devsecops-docs/             # Comprehensive documentation
│   ├── PROJECT-CONTEXT.md         # Project overview, stakeholders, scope
│   ├── ARCHITECTURE.md            # Technical architecture (v1.0 + v2.0)
│   ├── TECH-STACK.md              # Technologies, frameworks, configs
│   ├── AI-AGENTS-SPECS.md         # AI agent specifications & prompts
│   ├── DATA-MODELS.md             # JSON schemas, data structures
│   ├── APIS-ENDPOINTS.md          # FastAPI endpoint documentation
│   ├── JENKINS-INTEGRATION.md     # Shared library, Jenkinsfile patterns
│   ├── SECURITY-GUIDELINES.md     # Security standards, compliance
│   ├── DEPLOYMENT-GUIDE.md        # Infrastructure, Docker, deployment
│   ├── EXAMPLES-PROMPTS.md        # AI agent prompt examples
│   └── summary.md                 # Documentation index
└── CLAUDE.md                       # This file - AI assistant guide
```

### Current State
This repository currently contains **documentation only**. The actual implementation (Python code, Jenkins shared libraries, Docker configs) will be developed based on these specifications.

## Architecture Overview

### High-Level System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    AI DevSecOps Pipeline                    │
│                                                             │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────┐   │
│  │   Jenkins   │───▶│ AI Orchestrator│───▶│  AI Agents  │   │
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

### Key Components

1. **Jenkins Pipeline** (Existing - Windows Server 2019)
   - Orchestrates CI/CD workflows
   - Integrates security tools (SonarQube, OWASP Dependency Check, GitLeaks)
   - Triggers AI analysis via API calls

2. **AI Orchestrator** (To Be Built - FastAPI/Python 3.11)
   - Central API gateway for all AI operations
   - Routes requests to specialized AI agents
   - Handles caching, monitoring, and data anonymization
   - Exposes RESTful endpoints at port 8000

3. **AI Agents** (To Be Built - Claude 3.5 Sonnet)
   - **Security Analyst Agent**: Triages CVEs (REAL_THREAT vs FALSE_POSITIVE)
   - **Quality Guardian Agent**: Analyzes SonarQube metrics
   - **Deployment Optimizer Agent**: Identifies pipeline bottlenecks
   - **Test Analyst Agent**: Root cause analysis of test failures
   - **Incident Response Agent**: Production incident analysis
   - **Compliance Monitor Agent**: Compliance violation detection

4. **Data Stores**
   - **Qdrant** (Vector DB): Stores CVE embeddings, code patterns, security rules
   - **InfluxDB** (Time-series): Tracks build metrics, AI performance, costs
   - **Redis**: L1 cache for frequent responses

## AI Agents Specification

### 1. Security Analyst Agent

**Purpose**: Classify vulnerabilities as REAL_THREAT, FALSE_POSITIVE, or NEEDS_REVIEW

**Key Capabilities**:
- Contextual CVE analysis for .NET 8.0 applications
- CVSS score interpretation with business context
- Estimation of fix time and business impact
- Confidence scoring (threshold: 0.85 for auto-action)

**Response Format**:
```json
{
  "classification": "REAL_THREAT|FALSE_POSITIVE|NEEDS_REVIEW",
  "confidence_score": 0.0-1.0,
  "risk_level": "LOW|MEDIUM|HIGH|CRITICAL",
  "reasoning": "Detailed explanation",
  "recommended_action": "Specific action to take",
  "estimated_fix_time": "Hours",
  "business_impact": "Impact description",
  "mitigation_steps": ["Step 1", "Step 2"],
  "related_cves": ["CVE-2024-XXXX"],
  "false_positive_reason": "If applicable"
}
```

**Performance Targets**:
- Precision: >85% classification accuracy
- Response time: <5s per CVE analysis
- False positive reduction: 30% → <10%

### 2. Quality Guardian Agent

**Purpose**: Analyze SonarQube metrics and prioritize technical debt

**Key Capabilities**:
- Code smell analysis (Blocker, Critical, Major, Minor)
- Technical debt quantification and trending
- Coverage gap identification
- Actionable improvement recommendations

**Performance Targets**:
- Recommendation precision: >80%
- Response time: <3s for full analysis
- Quality improvement: +15%/month

### 3. Deployment Optimizer Agent

**Purpose**: Identify CI/CD pipeline bottlenecks

**Key Capabilities**:
- Build stage duration analysis
- Resource utilization monitoring
- Parallelization opportunities detection
- ROI estimation for optimizations

**Performance Targets**:
- Build time reduction: >20%
- Bottleneck detection accuracy: >90%
- ROI on optimizations: >3x

### 4. Test Analyst Agent

**Purpose**: Root cause analysis of test failures

**Key Capabilities**:
- Test failure classification (assertion, timeout, environment, data)
- Flaky test detection
- Coverage analysis and gap identification
- Regression risk assessment

**Performance Targets**:
- Root cause accuracy: >85%
- Time to resolution: -50%
- Flaky test reduction: >60%

## Technology Stack

### Backend (AI Orchestrator)
- **Python 3.11**: Core language
- **FastAPI 0.104.1**: REST API framework
- **Uvicorn**: ASGI server
- **Pydantic 2.5.0**: Data validation
- **httpx 0.25.2**: HTTP client

### AI & Machine Learning
- **Anthropic Claude 3.5 Sonnet**: Primary LLM (model ID: `claude-3-5-sonnet-20241022`)
- **Temperature**: 0.1 (low for consistency)
- **Max tokens**: 4000
- **Confidence thresholds**:
  - Security Analyst: 0.85
  - Quality Guardian: 0.80
  - Deployment Optimizer: 0.75

### Data Storage
- **Qdrant 1.7.0**: Vector database for embeddings (port 6333)
- **InfluxDB 2.7**: Time-series metrics (port 8086)
- **Redis 7.0**: Caching layer (port 6379)

### Monitoring & Observability
- **Prometheus**: Metrics collection (port 8001)
- **Grafana**: Visualization dashboards (port 3000)
- **InfluxDB**: Long-term metric storage

### Security & Compliance
- **JWT Authentication**: API security
- **Bcrypt**: Password hashing
- **Data Anonymization**: PII/credential removal before cloud API calls
- **Audit Trail**: Complete decision logging

### CI/CD Integration
- **Jenkins**: Existing on Windows Server 2019
- **Jenkins Shared Library**: Custom Groovy functions for AI integration
- **SonarQube**: SAST analysis (port 9000)
- **OWASP Dependency Check**: Vulnerability scanning
- **GitLeaks**: Secret detection
- **Playwright**: E2E testing

## Development Workflows

### Typical Development Flow

1. **Documentation First**: All features are spec'd in `ai-devsecops-docs/`
2. **Implementation**: Code developed based on specifications
3. **Testing**: Unit tests (pytest), integration tests, security tests
4. **Jenkins Integration**: Deploy via shared library
5. **Monitoring**: Track metrics in Grafana/InfluxDB

### When Working with This Repository

#### For New Features
1. Read relevant docs in `ai-devsecops-docs/`
2. Understand the AI agent specifications in `AI-AGENTS-SPECS.md`
3. Follow architecture patterns in `ARCHITECTURE.md`
4. Implement with security guidelines from `SECURITY-GUIDELINES.md`
5. Update documentation to reflect changes

#### For Bug Fixes
1. Check `SECURITY-GUIDELINES.md` for compliance requirements
2. Review `DATA-MODELS.md` for correct schemas
3. Test against example payloads in `EXAMPLES-PROMPTS.md`
4. Ensure audit trail is maintained

#### For Agent Modifications
1. Review existing prompts in `AI-AGENTS-SPECS.md`
2. Maintain JSON response format consistency
3. Keep confidence thresholds aligned with specs
4. Update performance metrics documentation

## Key Conventions

### Code Style
- **Python**: PEP 8, type hints, async/await patterns
- **Naming**: snake_case for functions/variables, PascalCase for classes
- **Docstrings**: Google-style docstrings
- **Error Handling**: Explicit exception handling with circuit breakers

### Security Practices

#### Data Anonymization (CRITICAL)
All data sent to external LLM APIs MUST be anonymized:
```python
# Required patterns to remove
patterns = {
    'password': r'password\s*=\s*["\'][^"\']+["\']',
    'api_key': r'api[_-]?key\s*=\s*["\'][^"\']+["\']',
    'connection_string': r'connection[_-]?string\s*=\s*["\'][^"\']+["\']',
    'email': r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
    'credit_card': r'\b(?:\d{4}[-\s]?){3}\d{4}\b'
}
```

#### Confidence Thresholds
- **Auto-action**: confidence ≥ agent threshold (0.75-0.85)
- **Human review**: confidence ≥ 0.60 but < auto-action threshold
- **Reject**: confidence < 0.50

#### Audit Requirements
Every AI decision MUST be logged with:
- Timestamp (UTC)
- Agent identifier
- Input hash (SHA256)
- Output hash (SHA256)
- Confidence score
- User/build ID
- Compliance flags (GDPR, ISO27001, OWASP)

### API Conventions

#### Endpoint Structure
```
/api/v1/{resource}/{action}
```

Examples:
- `POST /api/v1/security/analyze` - Security analysis
- `POST /api/v1/quality/analyze` - Quality analysis
- `GET /api/v1/metrics/dashboard` - Metrics retrieval

#### Response Format
All responses follow this structure:
```json
{
  "success": true,
  "data": { /* result data */ },
  "metadata": {
    "timestamp": "2024-01-01T00:00:00Z",
    "processing_time": 2.5,
    "confidence_score": 0.85
  },
  "errors": []
}
```

### Monitoring Metrics

#### AI Performance KPIs
- **Response Time**: p95 < 10s
- **Confidence Score**: avg > 0.85
- **Classification Accuracy**: >85%
- **API Error Rate**: <5%
- **Cache Hit Rate**: >60%
- **Monthly LLM Cost**: <€100

#### Business KPIs
- **CVE Triage Time**: 4h/week → 0.5h/week (-87%)
- **False Positive Rate**: 30% → <10% (-70%)
- **Time to Fix Critical**: 48h → <8h (-83%)
- **Build Duration Overhead**: <5%

## Compliance & Standards

### Security Standards
- **OWASP Top 10 2021**: Application security baseline
- **ISO 27001**: Information security management
- **RGPD/GDPR**: Data protection and privacy
- **NIST Cybersecurity Framework**: Risk management
- **PCI DSS**: Payment card data security (if applicable)

### AI Ethics & Governance
- **Transparency**: All AI decisions include reasoning
- **Auditability**: Complete decision trail maintained
- **Human Oversight**: Confidence thresholds ensure human review
- **Bias Monitoring**: Track decision patterns for anomalies
- **Privacy**: Data anonymization before cloud API calls

## File Locations & Key Documents

### Essential Documentation
| File | Purpose | When to Read |
|------|---------|--------------|
| `ai-devsecops-docs/PROJECT-CONTEXT.md` | Project goals, stakeholders, metrics | Before starting any work |
| `ai-devsecops-docs/ARCHITECTURE.md` | System architecture, components | When understanding system design |
| `ai-devsecops-docs/AI-AGENTS-SPECS.md` | Agent prompts, examples, metrics | When working with AI agents |
| `ai-devsecops-docs/TECH-STACK.md` | Technologies, libraries, configs | When setting up environment |
| `ai-devsecops-docs/SECURITY-GUIDELINES.md` | Security rules, compliance | Before any implementation |
| `ai-devsecops-docs/APIS-ENDPOINTS.md` | API documentation | When building/consuming APIs |
| `ai-devsecops-docs/DATA-MODELS.md` | JSON schemas, data structures | When handling data |
| `ai-devsecops-docs/JENKINS-INTEGRATION.md` | CI/CD integration patterns | When integrating with Jenkins |
| `ai-devsecops-docs/DEPLOYMENT-GUIDE.md` | Infrastructure, Docker, deploy | When deploying services |

### Configuration Files (To Be Created)
- `.env` - Environment variables (API keys, DB URLs)
- `requirements.txt` - Python dependencies
- `docker-compose.yml` - Container orchestration
- `Dockerfile` - AI Orchestrator container
- `pytest.ini` - Test configuration
- `Jenkinsfile` - Pipeline definition

## Common Tasks

### Adding a New AI Agent

1. **Define Specification** in `ai-devsecops-docs/AI-AGENTS-SPECS.md`:
   - Agent purpose and capabilities
   - System prompt with context
   - Input/output schemas
   - Example requests/responses
   - Performance metrics

2. **Implement Agent Class**:
   ```python
   class NewAgent:
       def __init__(self):
           self.system_prompt = """..."""
           self.model = "claude-3-5-sonnet-20241022"

       async def process(self, data: dict) -> dict:
           # Validate input
           # Call Claude API
           # Validate output
           # Log for audit
           pass
   ```

3. **Add to Orchestrator** routing table

4. **Create Tests** with mock responses

5. **Update Documentation**

### Modifying an Existing Agent

1. **Review Current Spec** in `AI-AGENTS-SPECS.md`
2. **Update System Prompt** if needed
3. **Maintain Response Schema** (breaking changes require API versioning)
4. **Update Tests** to cover new behavior
5. **Document Changes** in agent spec file
6. **Test Confidence Scores** still meet thresholds

### Adding a Security Check

1. **Check Compliance Requirements** in `SECURITY-GUIDELINES.md`
2. **Implement Validation** in data anonymizer or input validator
3. **Add Test Cases** for malicious inputs
4. **Update Audit Trail** if needed
5. **Document Security Control**

### Optimizing AI Costs

1. **Review Cache Strategy** in `TECH-STACK.md`
2. **Implement Semantic Caching** using Qdrant for similar queries
3. **Adjust Confidence Thresholds** to reduce low-confidence API calls
4. **Monitor Metrics** in InfluxDB:
   - `ai_metrics.cost` by agent
   - `ai_metrics.cache_hit_rate`
5. **Set Budget Alerts** at €80/month (80% of budget)

## Environment Setup (Future)

When implementation begins, the setup will involve:

### Prerequisites
- Python 3.11+
- Docker & Docker Compose
- Jenkins (existing)
- Access to Claude API (Anthropic API key)

### Installation Steps
```bash
# 1. Clone repository
git clone <repo-url>
cd AI-DevSecOps-Pipeline

# 2. Create virtual environment
python3.11 -m venv venv
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env
# Edit .env with API keys, DB URLs

# 5. Start infrastructure
docker-compose up -d

# 6. Run migrations
python scripts/init_databases.py

# 7. Run tests
pytest

# 8. Start AI Orchestrator
uvicorn main:app --host 0.0.0.0 --port 8000
```

## Testing Strategy

### Test Pyramid
- **Unit Tests** (70%): Individual functions, data validation
- **Integration Tests** (20%): Agent + database interactions
- **E2E Tests** (10%): Full pipeline workflows

### Critical Test Cases
1. **Security**: Data anonymization, input validation, XSS/injection prevention
2. **AI Decisions**: Mock Claude responses, confidence threshold enforcement
3. **Performance**: Response time <10s, concurrent request handling
4. **Reliability**: Circuit breaker, retry logic, fallback mechanisms
5. **Compliance**: Audit trail completeness, GDPR requirements

### Test Data
- Use anonymized production data snapshots
- Mock CVE examples from NVD database
- Synthetic test failures and build metrics

## Troubleshooting Guide

### Common Issues

#### Low AI Confidence Scores
- **Cause**: Insufficient context in prompt
- **Solution**: Enrich prompt with historical data from Qdrant
- **Location**: `ai-devsecops-docs/AI-AGENTS-SPECS.md` for prompt tuning

#### High LLM API Costs
- **Cause**: Low cache hit rate
- **Solution**: Implement semantic similarity search in Qdrant
- **Threshold**: Alert if >€80/month

#### Slow API Response Times
- **Cause**: Sequential agent calls, database queries
- **Solution**: Implement async/await, connection pooling
- **Target**: p95 < 10s

#### False Positive Rate Still High
- **Cause**: Generic prompts, insufficient context
- **Solution**: Add RAG with historical CVE classifications from Qdrant
- **Target**: <10% false positives

## Performance Optimization

### Caching Strategy
1. **L1 (Redis)**: Exact match cache (TTL: 1 hour)
2. **L2 (Qdrant)**: Semantic similarity cache (>0.95 similarity)
3. **L3 (File)**: Static security rules

### Database Optimization
- **Qdrant**: Index vectors with HNSW algorithm
- **InfluxDB**: Retention policy 90 days, continuous queries for rollups
- **Redis**: Eviction policy LRU, max memory 2GB

### API Rate Limiting
- **Per IP**: 100 requests/minute
- **Per API Key**: 1000 requests/hour
- **Burst**: 20 requests/second

## Deployment Considerations

### Infrastructure Requirements
- **VM**: Ubuntu 22.04, 8 cores, 32GB RAM, 500GB SSD
- **Network**: Access to Jenkins, Claude API (https://api.anthropic.com)
- **Ports**: 8000 (API), 6333 (Qdrant), 8086 (InfluxDB), 6379 (Redis)

### High Availability
- **Single instance** for v1.0 (acceptable downtime: fallback to manual)
- **Multi-instance** for v2.0 with load balancer
- **Backup**: Daily snapshots of Qdrant + InfluxDB

### Disaster Recovery
- **RTO** (Recovery Time Objective): <4 hours
- **RPO** (Recovery Point Objective): <24 hours
- **Fallback**: Jenkins pipeline continues without AI analysis

## Best Practices for AI Assistants

### When Working on This Project

#### DO:
- ✅ Read all documentation in `ai-devsecops-docs/` before implementing
- ✅ Follow security guidelines strictly (data anonymization, audit trail)
- ✅ Maintain JSON response schemas from `DATA-MODELS.md`
- ✅ Add unit tests for every new function
- ✅ Log all AI decisions with confidence scores
- ✅ Use type hints and async/await patterns
- ✅ Document API endpoints in docstrings
- ✅ Monitor LLM costs and cache hit rates
- ✅ Validate input/output with Pydantic models
- ✅ Update relevant documentation after changes

#### DON'T:
- ❌ Send raw user data to Claude API without anonymization
- ❌ Hardcode API keys or credentials
- ❌ Skip confidence threshold checks
- ❌ Change response schemas without versioning
- ❌ Ignore audit trail requirements
- ❌ Use blocking I/O in async functions
- ❌ Deploy without testing security validations
- ❌ Exceed LLM budget without approval
- ❌ Make breaking changes without documentation updates
- ❌ Store sensitive data in vector database

### Code Review Checklist

Before submitting changes, verify:
- [ ] All sensitive data is anonymized
- [ ] Input validation is implemented
- [ ] Response includes confidence score
- [ ] Audit trail is logged
- [ ] Tests pass (>80% coverage)
- [ ] API response time <10s
- [ ] Documentation is updated
- [ ] No hardcoded credentials
- [ ] Error handling includes circuit breaker
- [ ] Prometheus metrics are emitted

## Project Roadmap

### Version 1.0 (Current - Production)
**Status**: Completed, 2 months in production
- ✅ Jenkins pipeline modernized
- ✅ OWASP Dependency Check integration
- ✅ SonarQube SAST
- ✅ GitLeaks secret detection
- ✅ Multi-environment deployment (TEST/STAGING)
- ✅ Playwright E2E tests
- ✅ Complete audit trail

**Benefits**: €26,040/year, 250h saved

### Version 2.0 (In Progress)
**Timeline**: 3 months development
- 🚧 AI Orchestrator (FastAPI + Claude 3.5)
- 🚧 Security Analyst Agent (CVE triage)
- 🚧 Quality Guardian Agent (SonarQube analysis)
- 🚧 Deployment Optimizer Agent (bottleneck detection)
- 🚧 Test Analyst Agent (root cause analysis)

**Expected Benefits**: +€48,360/year, +433h saved

### Future Enhancements (v3.0+)
- Multi-LLM support (GPT-4, Gemini fallback)
- Advanced RAG with company-specific security policies
- Automated PR creation for security fixes
- Real-time production incident analysis
- Predictive vulnerability detection

## Support & Resources

### Internal Documentation
- **Complete Docs**: `ai-devsecops-docs/` directory
- **Architecture Diagrams**: `ai-devsecops-docs/ARCHITECTURE.md`
- **API Specs**: `ai-devsecops-docs/APIS-ENDPOINTS.md`

### External Resources
- **Claude API Docs**: https://docs.anthropic.com/
- **FastAPI Docs**: https://fastapi.tiangolo.com/
- **Qdrant Docs**: https://qdrant.tech/documentation/
- **OWASP Top 10**: https://owasp.org/Top10/

### Contact
- **Project Lead**: QA/DevOps Lead
- **Security Lead**: Security team for compliance questions
- **DevOps Team**: Infrastructure support

## Glossary

- **RAG**: Retrieval Augmented Generation (context enrichment for AI)
- **LLM**: Large Language Model (Claude, GPT)
- **SAST**: Static Application Security Testing (SonarQube)
- **DAST**: Dynamic Application Security Testing
- **CVE**: Common Vulnerabilities and Exposures
- **CVSS**: Common Vulnerability Scoring System (0-10 scale)
- **Vector DB**: Database for embeddings (Qdrant)
- **Time-series DB**: Database for temporal metrics (InfluxDB)
- **Circuit Breaker**: Fault tolerance pattern for external dependencies
- **Confidence Score**: AI's certainty about a decision (0.0-1.0)

---

**Last Updated**: 2024-12-09
**Version**: 1.0
**Maintained By**: AI DevSecOps Team

For questions or improvements to this guide, update this file and commit to the repository.
