# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial template structure with multi-stack email support
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)
- Generic CI workflow with validation
- Comprehensive README with email feature overview

### Security
- Added SECURITY.md with vulnerability reporting process

## [1.0.0] - 2024-01-15

### Added
- Go email template (SendGrid, Mailgun, Postmark, SES, SMTP)
- Java email template (Spring Boot 3, JavaMail, SendGrid, Mailgun)
- Python email template (FastAPI, aiosmtplib, sendgrid, mailgun)
- Node.js email template (Fastify, nodemailer, @sendgrid/mail)
- Rust email template (Axum, lettre, sendgrid) - Beta
- Kubernetes manifests with Kustomize overlays
- Helm charts for all stacks
- Docker multi-stage builds
- GitHub Actions CI/CD pipelines with security scanning
- Dependabot configuration for all stacks
- OpenTelemetry instrumentation
- Prometheus metrics and Grafana dashboards
- OpenAPI 3.0 specifications
- Architecture Decision Records (ADRs)
- Operational runbooks
- Developer guide
- Deliverability guide (SPF, DKIM, DMARC, warm-up, reputation)
- Compliance guide (CAN-SPAM, GDPR, CASL, PECR)
- Dev container configurations
- Makefile with cross-stack commands
- Template validation and testing
- Multi-provider support with failover
- Template engine (Handlebars, Jinja2, Thymeleaf, Tera)
- Personalization and dynamic content
- Batch sending with rate limiting
- Scheduling and delayed delivery
- Open/click tracking (pixel, link wrapping)
- Bounce/complaint handling (webhooks)
- Suppression list management
- Unsubscribe handling (one-click, list-unsubscribe)
- Dedicated IP warm-up
- SPF/DKIM/DMARC/BIMI configuration
- CAN-SPAM/GDPR/CASL/PECR compliance

### Security
- Non-root containers, read-only root filesystem, dropped capabilities
- Security scanning in CI
- SBOM generation
- OPA policy examples
- Secret detection
- PII protection (email hashing)
- API key encryption at rest

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes