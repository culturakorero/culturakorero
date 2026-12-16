# CulturaKōrero – Development & Release Lifecycle

## 1. Purpose

This document establishes the development stages, release criteria, versioning conventions and Git branching practices used throughout CulturaKōrero.

The objective is to maintain a consistent, secure and measurable development process from initial MVP development through to production launch and ongoing maintenance.

## 2. Git Branching Strategy

CulturaKōrero will adopt a simplified GitHub Flow workflow.

### Permanent branch
- `main` – Protected primary branch containing reviewed, tested and releasable code.

### Supporting branches
- `feature/` – New functionality.
- `fix/` – Bug fixes.
- `security/` – Security improvements and vulnerability remediation.
- `docs/` – Documentation changes.
- `test/` – Testing infrastructure and test coverage.
- `refactor/` – Code restructuring.
- `release/` – Temporary release stabilisation branches when required.

All changes must be committed to a supporting branch and reviewed before merging into `main`.

A permanent `develop` branch is not required initially.

## 3. Development Lifecycle

### Stage 1 – MVP
**Objective:** Establish the minimum viable product and validate the platform's core functionality.

Entry criteria:
- Project architecture established.
- Initial development environment configured.
- Core database and backend foundations implemented.

Exit criteria:
- Core platform functionality operational.
- Primary user workflows functional.
- Authentication and authorisation implemented.
- Initial automated tests passing.
- No known critical security vulnerabilities.
- Core documentation established.

### Stage 2 – Pre-alpha
**Objective:** Expand core functionality and establish a cohesive internal application.

Exit criteria:
- Primary platform modules integrated.
- Database relationships and migrations established.
- Initial privacy controls implemented.
- Security controls reviewed.
- Integration testing operational.
- Internal documentation sufficiently complete.

### Stage 3 – Alpha
**Objective:** Validate functionality, architecture and usability through controlled testing.

Exit criteria:
- Core functionality feature-complete for the intended alpha scope.
- Authentication and access controls tested.
- Security and privacy testing conducted.
- Major defects resolved.
- Backup and recovery procedures tested.
- Internal testing completed.

### Stage 4 – Beta
**Objective:** Prepare the platform for wider controlled user participation.

Exit criteria:
- Release candidate functionality complete.
- Performance and reliability tested.
- Security assessment completed.
- Privacy and data-handling practices reviewed.
- Monitoring and audit logging operational.
- User feedback and issue-reporting processes established.
- Deployment and rollback procedures tested.

### Stage 5 – Production Launch
**Objective:** Deliver a stable, secure and maintainable public platform.

Exit criteria:
- Formal release approval.
- No unresolved critical or high-risk security vulnerabilities.
- Production infrastructure configured.
- Database backup and recovery verified.
- Privacy documentation and applicable legal requirements reviewed.
- Monitoring, logging and incident response established.
- Deployment and rollback procedures verified.
- User support and maintenance processes established.

### Stage 6 – Post-launch
**Objective:** Maintain platform reliability, security and continued development.

Ongoing responsibilities:
- Security patching and dependency updates.
- Vulnerability monitoring.
- Performance optimisation.
- Feature development.
- Incident management.
- Backup verification.
- Regular privacy and security reviews.

## 4. Versioning Strategy

CulturaKōrero will follow Semantic Versioning.

Format: `MAJOR.MINOR.PATCH`

- MAJOR: Incompatible changes.
- MINOR: Backwards-compatible functionality.
- PATCH: Backwards-compatible fixes.

Before the first stable release, versions will remain in the `0.x.x` range.

Prerelease identifiers may include:
- `-alpha`
- `-beta`
- `-rc`

Example progression:

- `0.1.0` – Initial MVP baseline.
- `0.5.0` – Pre-alpha milestone.
- `0.8.0-alpha.1` – Initial alpha release.
- `0.9.0-beta.1` – Initial beta release.
- `1.0.0` – First stable production release.

Version tags will identify significant milestones and releases.

## 5. Release Management

Releases will be managed through GitHub.

Each release should include:
- Version number.
- Release notes.
- Summary of changes.
- Known issues.
- Testing status.
- Security considerations.
- Deployment instructions where applicable.

Temporary release branches may be introduced when stabilisation needs to occur independently of ongoing development.

## 6. Deployment Environments

CulturaKōrero will progressively establish three environments:

**Development**
- Active development and experimentation.
- Non-production data.
- Development-specific credentials and configuration.

**Staging**
- Production-like testing environment.
- Release candidate validation.
- Integration and deployment testing.

**Production**
- Public-facing application.
- Restricted administrative access.
- Production credentials and infrastructure.
- Operational monitoring and security controls.

Environment separation must be enforced through configuration and access controls.

## 7. Security and Quality Gates

Security is a foundational requirement throughout every development stage.

The following principles apply:

- Never commit credentials, secrets or private keys.
- Enforce least-privilege access.
- Validate and sanitise untrusted input.
- Maintain appropriate authentication and authorisation controls.
- Use automated testing and dependency scanning.
- Maintain auditable change history.
- Investigate security vulnerabilities before release.
- Do not promote releases with unresolved critical security issues.

Security requirements must evolve alongside the platform rather than being deferred until production launch.

## 8. Governance

Development stages represent measurable project maturity, not simply elapsed development time.

Progression between stages requires evidence that the relevant exit criteria have been met.

Exceptions must be documented, justified and approved before release.

This document will be reviewed as the project architecture, development team and operational requirements evolve.

---

**Document status:** Proposed engineering standard  
**Project:** CulturaKōrero  
**Version:** 1.0