# Infrastructure

Infrastructure-as-code belongs here.

Before adding cloud resources:
- define the target provider and environment,
- separate reusable modules from environment configuration,
- keep state remote and encrypted,
- exclude state files and secret variable files from Git,
- use least-privilege IAM/service identities,
- provide a destroy/cleanup plan for non-production environments.

No live infrastructure is provisioned by this scaffold.
