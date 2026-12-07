# CodeNexus — DevOps Delivery Plan

## Target lifecycle
1. **Source control:** feature branches, pull requests, reviewed commits.
2. **Continuous integration:** dependency installation, formatting/linting, unit tests, frontend production build, and security checks.
3. **Containerization:** build separately versioned frontend and backend images, tagged with the commit SHA.
4. **Artifact storage:** publish images to a configured registry only after CI succeeds.
5. **Deployment:** deploy to a staging Kubernetes namespace using Helm; promote to production after verification.
6. **Observability:** expose health/metrics endpoints and use Prometheus/Grafana dashboards.
7. **Operations:** retain deployment logs, rollback instructions, backup procedures, and incident runbooks.

## Jenkins pipeline stages
The future Jenkinsfile should implement checkout, preflight, backend validation, frontend validation, image build, image scan, registry publish, staging deployment, smoke tests, and optional production promotion.

Credentials belong in Jenkins Credentials. Do not hardcode registry credentials, kubeconfigs, cloud keys, webhook URLs, or application secrets in pipeline files.

## GitHub Actions
The repository workflow currently checks repository hygiene. Backend/frontend jobs activate only when the corresponding project manifests are present. Extend those jobs when the implementation is added.

## Deployment safety
- Pin action and base-image versions where practical.
- Use immutable image tags (commit SHA) for releases.
- Require successful checks before merging.
- Use readiness probes and rolling updates.
- Keep production deployment manual or approval-gated.
- Never put plaintext secrets in Kubernetes manifests or Helm values.
