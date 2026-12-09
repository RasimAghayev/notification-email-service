## Description

Brief description of changes and motivation.

Fixes #(issue number)

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update
- [ ] Refactoring
- [ ] Performance improvement
- [ ] Security enhancement
- [ ] Test coverage improvement
- [ ] Dependency update
- [ ] New stack addition
- [ ] New provider
- [ ] Template improvement

## Affected Stack(s)

- [ ] Core template
- [ ] Go (Chi)
- [ ] Java (Spring Boot 3)
- [ ] Python (FastAPI)
- [ ] Node.js (Fastify)
- [ ] Rust (Axum)
- [ ] Kubernetes/Helm
- [ ] Docker
- [ ] CI/CD
- [ ] Documentation

## Affected Provider(s)

- [ ] SendGrid
- [ ] Mailgun
- [ ] Postmark
- [ ] Amazon SES
- [ ] SparkPost
- [ ] Mailjet
- [ ] Brevo
- [ ] SMTP
- [ ] Multiple/All

## Security Impact Assessment

- [ ] No security impact
- [ ] Improves security posture
- [ ] Changes email sending logic
- [ ] Changes tracking logic
- [ ] Changes suppression handling
- [ ] Changes authentication/authorization
- [ ] Changes rate limiting
- [ ] Changes PII handling

If any security impact boxes checked, **security review is required**.

## Testing

- [ ] Template validation passes (`make template-validate`)
- [ ] Generated project builds (`make template-test-build`)
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Security tests added/updated
- [ ] Manual testing performed

### Test Results

```bash
make test-all
```

## Checklist

### Code Quality
- [ ] Code follows project style guidelines
- [ ] No new linter warnings
- [ ] No commented-out code

### Security
- [ ] No secrets in template
- [ ] Secure defaults provided
- [ ] Rate limiting maintained
- [ ] PII protection (email hashing)
- [ ] TLS for provider communications

### Documentation
- [ ] Root README updated (if needed)
- [ ] Stack README updated (if needed)
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Configuration changes documented

### Template Quality
- [ ] All placeholder variables documented
- [ ] Secure defaults provided
- [ ] `.env.example` files updated
- [ ] Cross-stack consistency maintained

## Additional Notes

Any additional information, concerns, or context for reviewers.

---

### For Reviewers

- [ ] Template validation passes
- [ ] Generated project test build passes
- [ ] Security review completed (if required)
- [ ] All CI checks pass
- [ ] Documentation accurate