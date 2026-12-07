# Jenkins

This directory will hold Jenkins setup notes, shared pipeline helpers, and CI/CD operating procedures.

The root Jenkinsfile will be the pipeline entry point once implemented. Configure GitHub webhooks and Jenkins credentials in the Jenkins/GitHub interfaces; never store credentials in source files.

Recommended stages: checkout, preflight, backend checks, frontend checks, image build, image scan, image publish, staging deployment, smoke test, and approval-gated production deployment.
