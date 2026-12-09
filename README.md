# Notification Email Service Template

A production-ready email notification service template for rapid project initialization. This template provides a solid foundation for building scalable, high-deliverability email services with industry best practices.

## Features

- **Multi-language Support**: Templates for Go, Java, Python, Node.js, and Rust
- **Providers**: SendGrid, Mailgun, Postmark, Amazon SES, SparkPost, Mailjet, Brevo, SMTP
- **Features**: Templates, scheduling, batching, tracking, suppressions, webhooks, dedicated IPs
- **Deliverability**: SPF, DKIM, DMARC, BIMI, warm-up, reputation monitoring
- **Compliance**: CAN-SPAM, GDPR, CASL, PECR, unsubscribe handling
- **Cloud-Native Ready**: Docker, Kubernetes, and Helm configurations
- **Observability Built-in**: Logging, metrics, tracing, delivery tracking
- **CI/CD Pipeline**: GitHub Actions with test, build, security scan, and deploy stages
- **Developer Experience**: Makefile, dev containers, and local tooling

## Quick Start

### Using as a Template

1. Click **"Use this template"** on GitHub
2. Choose your target stack:
   - `go-email` - Go with multiple provider SDKs
   - `java-email` - Java 21 with Spring Boot 3, JavaMail
   - `python-email` - Python 3.11 with FastAPI, aiosmtplib, sendgrid
   - `node-email` - Node.js 20 with Fastify, nodemailer, @sendgrid/mail
   - `rust-email` - Rust with Axum, lettre, sendgrid
3. Clone your new repository
4. Follow stack-specific README

### Local Development

```bash
# Clone the template
git clone https://github.com/RasimAghayev/notification-email-service.git my-email-service
cd my-email-service

# Choose your stack (example: Go)
cp -r templates/go-email/* .

# Install dependencies
make deps

# Run locally with Docker Compose
docker-compose up -d

# Run tests
make test
```

## Project Structure

```
notification-email-service/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml      # Dependency updates
├── templates/
│   ├── go-email/           # Go template
│   ├── java-email/         # Java/Spring Boot template
│   ├── python-email/       # Python/FastAPI template
│   ├── node-email/         # Node.js/Fastify template
│   └── rust-email/         # Rust/Axum template
├── kubernetes/             # K8s manifests (base + overlays)
├── docker/                 # Dockerfiles and compose
├── docs/
│   ├── architecture/       # ADRs and diagrams
│   ├── api/                # OpenAPI specs
│   └── runbooks/           # Operational procedures
├── Makefile                # Common development tasks
├── .devcontainer/          # VS Code dev container
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── SUPPORT.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── CODEOWNERS
```

## Available Stacks

| Stack | Language | Framework | Providers | Status |
|-------|----------|-----------|-----------|--------|
| Go | Go 1.22+ | Chi | SendGrid, Mailgun, Postmark, SES, SMTP | ✅ Stable |
| Java | Java 21 | Spring Boot 3 | JavaMail, SendGrid, Mailgun, SES, SMTP | ✅ Stable |
| Python | Python 3.11+ | FastAPI | aiosmtplib, sendgrid, mailgun, postmark | ✅ Stable |
| Node.js | Node.js 20+ | Fastify | nodemailer, @sendgrid/mail, mailgun-js | ✅ Stable |
| Rust | Rust 1.75+ | Axum | lettre, sendgrid, mailgun | 🚧 Beta |

Each stack includes:
- Multi-provider support with failover
- Template engine (Handlebars, Jinja2, Thymeleaf)
- Personalization and dynamic content
- Batch sending with rate limiting
- Scheduling and delayed delivery
- Open/click tracking (pixel, link wrapping)
- Bounce/complaint handling (webhooks)
- Suppression list management
- Unsubscribe handling (one-click, list-unsubscribe)
- Dedicated IP warm-up
- SPF/DKIM/DMARC configuration
- CAN-SPAM/GDPR/CASL compliance
- Comprehensive audit logging
- OpenAPI/Swagger documentation
- Complete test suite

## Email Features

### Providers
- **SendGrid**: Web API, SMTP, dedicated IPs, subusers
- **Mailgun**: HTTP API, SMTP, routes, webhooks
- **Postmark**: Transactional focus, high deliverability
- **Amazon SES**: Cost-effective, dedicated IPs, configuration sets
- **SparkPost**: Predictive delivery, subaccounts
- **Mailjet**: Marketing + transactional, collaboration
- **Brevo (Sendinblue)**: Marketing automation, SMS
- **SMTP**: Generic fallback, custom servers

### Templates
- **Engine**: Handlebars (Go/Node), Jinja2 (Python), Thymeleaf (Java), Tera (Rust)
- **Variables**: User data, custom fields, localization
- **Layouts**: Base templates, partials, components
- **Preview**: Render preview before sending
- **Versioning**: Template versions, A/B testing

### Deliverability
- **Authentication**: SPF, DKIM, DMARC, BIMI
- **Warm-up**: Gradual volume increase for new IPs
- **Reputation**: Sender score monitoring, blocklist checking
- **Feedback Loops**: Complaint processing (AOL, Yahoo, Microsoft)
- **Bounce Handling**: Hard/soft bounce classification, retry logic
- **Suppression**: Automatic suppression on bounce/complaint/unsubscribe

### Compliance
- **CAN-SPAM**: Physical address, clear identification, opt-out
- **GDPR**: Consent, right to erasure, data portability
- **CASL**: Express/implied consent, identification, unsubscribe
- **PECR**: Soft opt-in, clear sender identity
- **List-Unsubscribe**: RFC 8058 header, one-click unsubscribe

## Development Workflow

### Prerequisites

- Docker & Docker Compose
- Make
- Stack-specific tools (Go, Java, Python, Node.js, Rust)
- kubectl (for Kubernetes deployment)
- helm (for Helm charts)
- Email provider test accounts (SendGrid, Mailgun, etc.)

### Common Commands

```bash
# Show all available commands
make help

# Install dependencies for all stacks
make deps-all

# Run tests for all stacks
make test-all

# Build Docker images for all stacks
make docker-build-all

# Lint all stacks
make lint-all

# Security scan
make security-scan

# Run database migrations
make migrate

# Generate documentation
make docs
```

## CI/CD Pipeline

The template includes a comprehensive GitHub Actions workflow:

1. **Validate** - Lint, format, security scan, secret detection
2. **Test** - Unit, integration, contract, deliverability tests
3. **Build** - Multi-arch Docker images with SBOM
4. **Scan** - Vulnerability scanning (Trivy, Grype, Snyk)
5. **Deploy** - Staging and production deployments
6. **Release** - Automated semantic versioning

### Branch Strategy

- `main` - Protected, production-ready
- `develop` - Integration branch
- `feature/*` - Feature branches
- `release/*` - Release preparation
- `hotfix/*` - Emergency fixes

## Configuration

### Environment Variables

```bash
# Application
SERVICE_NAME=notification-email
ENVIRONMENT=development
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/email_db
DATABASE_POOL_SIZE=20

# Redis (queues, cache, rate limiting, suppressions)
REDIS_URL=redis://localhost:6379/0

# Primary Provider (SendGrid)
SENDGRID_API_KEY=SG.xxx
SENDGRID_FROM_EMAIL=noreply@example.com
SENDGRID_FROM_NAME=Example App

# Fallback Provider (Mailgun)
MAILGUN_API_KEY=xxx
MAILGUN_DOMAIN=mg.example.com
MAILGUN_FROM_EMAIL=noreply@mg.example.com

# Alternative: Postmark
POSTMARK_SERVER_TOKEN=xxx
POSTMARK_FROM_EMAIL=noreply@example.com

# Alternative: Amazon SES
SES_ACCESS_KEY=xxx
SES_SECRET_KEY=xxx
SES_REGION=us-east-1
SES_FROM_EMAIL=noreply@example.com
SES_CONFIGURATION_SET=email-tracking

# SMTP Fallback
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=xxx
SMTP_PASSWORD=xxx
SMTP_FROM_EMAIL=noreply@example.com

# Tracking
TRACKING_DOMAIN=track.example.com
TRACK_OPEN=true
TRACK_CLICK=true
UNSUBSCRIBE_DOMAIN=unsub.example.com

# Suppression
SUPPRESSION_BOUNCE=true
SUPPRESSION_COMPLAINT=true
SUPPRESSION_UNSUBSCRIBE=true
SUPPRESSION_LIST_ID=suppression-list-id

# Deliverability
DKIM_PRIVATE_KEY_PATH=./keys/dkim_private.pem
DKIM_SELECTOR=default
DMARC_POLICY=quarantine
DMARC_RUA=mailto:dmarc@example.com

# Rate Limiting
RATE_LIMIT_SEND=1000/min
RATE_LIMIT_BATCH=10000/hour
RATE_LIMIT_API=500/min

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
PROMETHEUS_PORT=9090

# Features
ENABLE_TRACKING=true
ENABLE_SCHEDULING=true
ENABLE_BATCHING=true
ENABLE_SUPPRESSIONS=true
ENABLE_DELIVERABILITY=true
```

## Deployment

### Docker Compose (Local)

```bash
docker-compose up -d
docker-compose logs -f email-service
docker-compose down
```

### Kubernetes

```bash
kubectl apply -k kubernetes/overlays/dev
kubectl apply -k kubernetes/overlays/prod
kubectl get pods -n notifications
```

### Helm

```bash
helm install notification-email ./kubernetes/helm/notification-email \
  --namespace notifications --create-namespace \
  --values ./kubernetes/helm/notification-email/values-dev.yaml
```

## Observability

### Metrics
- Prometheus metrics at `/metrics`
- Delivery metrics (sent, delivered, bounced, complained)
- Open/click rates
- Bounce/complaint rates by type
- Suppression list size
- Latency histograms
- Queue depth

### Logging
- Structured JSON logging
- Correlation IDs for request tracing
- Log levels: debug, info, warn, error
- Delivery audit logging
- PII masking in logs (email hashing)

### Tracing
- OpenTelemetry instrumentation
- Distributed tracing with Jaeger/Tempo
- Custom spans for email operations

### Health Checks
- Liveness probe at `/health/live`
- Readiness probe at `/health/ready`
- Startup probe at `/health/startup`
- Dependency health checks (DB, Redis, providers)

## Security

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- Dependency scanning
- SBOM generation
- Secret detection
- API key encryption at rest
- TLS for all provider communications
- Rate limiting and abuse prevention
- PII protection (email hashing in logs)

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## API Reference

### Email Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/emails` | Send single email |
| POST | `/api/v1/emails/batch` | Send batch emails |
| GET | `/api/v1/emails/{id}` | Get email status |
| GET | `/api/v1/emails` | List emails (paginated) |
| POST | `/api/v1/emails/{id}/retry` | Retry failed email |
| POST | `/api/v1/emails/{id}/cancel` | Cancel scheduled email |

### Template Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/templates` | Create template |
| GET | `/api/v1/templates` | List templates |
| GET | `/api/v1/templates/{id}` | Get template |
| PATCH | `/api/v1/templates/{id}` | Update template |
| DELETE | `/api/v1/templates/{id}` | Delete template |
| POST | `/api/v1/templates/{id}/render` | Render template preview |
| POST | `/api/v1/templates/{id}/test` | Send test email |

### Suppression Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/suppressions` | List suppressions |
| POST | `/api/v1/suppressions` | Add suppression |
| DELETE | `/api/v1/suppressions/{email}` | Remove suppression |
| POST | `/api/v1/suppressions/import` | Bulk import |

### Webhook Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/webhooks/delivery` | Delivery status (bounce, complaint, delivery) |
| POST | `/api/v1/webhooks/engagement` | Open/click tracking |
| POST | `/api/v1/webhooks/suppression` | Suppression events |

### Analytics Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/analytics/summary` | Delivery summary |
| GET | `/api/v1/analytics/deliverability` | Deliverability metrics |
| GET | `/api/v1/analytics/engagement` | Open/click metrics |
| GET | `/api/v1/analytics/providers` | Provider comparison |

## Testing

```bash
# Unit tests
make test-unit

# Integration tests
make test-integration

# Contract tests (Pact)
make test-contract

# Deliverability tests
make test-deliverability

# Load tests (k6)
make test-load

# All tests
make test-all
```

## Documentation

- **API**: OpenAPI 3.0 specs in `docs/api/`
- **Architecture**: ADRs in `docs/architecture/`
- **Operations**: Runbooks in `docs/runbooks/`
- **Developer Guide**: `docs/developer-guide.md`
- **Deliverability Guide**: `docs/deliverability-guide.md`
- **Compliance Guide**: `docs/compliance-guide.md`

Generate docs:
```bash
make docs
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE).

## Support

See [SUPPORT.md](SUPPORT.md) for support options.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.