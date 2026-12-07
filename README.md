# CodeNexus

> A coding interview workspace designed to help candidates practise technical problem-solving and help interviewers run structured coding assessments.

CodeNexus is an independent project being developed by **tarunsarasfg-hue**. This repository is the home for its application code, DevOps automation, deployment manifests, and operational documentation.

## Project status

This repository is currently at its foundation/setup stage. Capabilities should be marked complete only after they are implemented and tested in this repository.

## Planned capabilities

- Candidate, recruiter, and administrator experiences
- Coding problem catalogue and assessment workflows
- Browser-based code editor and submission experience
- Backend APIs, authentication, and role-aware access
- Database-backed application data
- Containerized frontend and backend
- Continuous integration with automated validation
- Jenkins-based delivery pipeline
- Kubernetes deployment configuration
- Prometheus and Grafana observability

## Proposed technology direction

| Area | Technology |
|---|---|
| Frontend | React and Vite |
| Backend | Python and Django |
| API | Django REST Framework |
| Database | PostgreSQL |
| Cache / queue | Redis (where enabled and configured) |
| Containers | Docker |
| CI/CD | Jenkins and GitHub Actions |
| Orchestration | Kubernetes and Helm |
| Monitoring | Prometheus and Grafana |

The table describes the intended direction, not proof that every component is currently wired together or production-ready.

## Repository layout

```text
CodeNexus/
├── frontend/          # Web client
├── backend/           # API and application services
├── .github/workflows/ # GitHub Actions automation
├── jenkins/           # Jenkins support files
├── deploy/             # Kubernetes, Helm and observability assets
├── infra/              # Infrastructure as code
├── ops/                # Operational procedures
├── scripts/            # Developer and maintenance scripts
└── docs/               # Architecture, setup and runbooks
```

Directories will be populated as the corresponding features are implemented.

## Local development

Setup instructions will be added after the CodeNexus backend and frontend configurations have been validated. Do not copy secrets into the repository.

## Security

- Keep `.env`, `.env.local`, private keys, credentials, and tokens out of Git.
- Use local example files such as `.env.example` with placeholder values only.
- Store CI/CD credentials in GitHub Actions secrets or Jenkins credentials.
- Run user-submitted code only in a dedicated, isolated execution environment. Do not execute untrusted submissions directly on the application host.

## Development workflow

1. Create a feature branch.
2. Make a focused change.
3. Run the relevant frontend/backend checks.
4. Open a pull request with a clear description and test evidence.
5. Merge only after review and successful required checks.

## Roadmap

- [ ] Establish independently maintained frontend and backend application code
- [ ] Rebrand application UI and metadata as CodeNexus
- [ ] Add repeatable local development instructions
- [ ] Add and validate Docker build workflows
- [ ] Configure CI checks and branch protection
- [ ] Configure Jenkins pipeline and webhook
- [ ] Validate Kubernetes manifests and Helm chart
- [ ] Configure Prometheus metrics and Grafana dashboards
- [ ] Publish architecture, operations, and security documentation

## License and third-party notices

A license for this repository will be added after the project’s code provenance and third-party dependency notices have been reviewed. Until then, do not assume the source is licensed for unrestricted redistribution.
