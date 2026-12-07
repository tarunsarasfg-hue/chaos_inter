# CodeNexus — Architecture Plan

## Status
This is the planned architecture for CodeNexus. It is not a statement that every component has been implemented.

## Logical components
- **Web client:** React application for candidates, recruiters, and administrators.
- **API service:** Django application exposing authenticated REST endpoints.
- **Relational data:** PostgreSQL for accounts, problems, assessments, submissions, and interview records.
- **Async and realtime services:** Redis-backed task processing and WebSocket delivery, enabled only after the corresponding services are implemented and configured.
- **Code execution:** A dedicated, isolated runner. Never execute candidate code directly inside the web application container or on the host.
- **Edge service:** Nginx or an ingress controller to route web, API, and WebSocket traffic.

## Request path
1. A user signs in through the web client.
2. The client sends authenticated requests to the API.
3. The API validates role permissions and stores application data in PostgreSQL.
4. A code submission is placed into a controlled execution workflow.
5. The isolated runner evaluates the submission and returns results.
6. The API publishes results to the client through polling or WebSockets, depending on the enabled implementation.

## Deployment view
Docker images are intended for the frontend and backend. Kubernetes/Helm are intended to manage application deployment. Prometheus and Grafana are intended for metrics collection and visualization.

## Non-functional requirements
- Secrets must be injected at runtime, not committed.
- User code execution must be isolated with resource and time limits.
- Health and readiness checks must be implemented before enabling automated rollouts.
- Database migrations must be backward-compatible with the deployment strategy.
- Monitoring and alert rules must be validated against real application metrics.
