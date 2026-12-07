# Backend

Planned service: Django API for CodeNexus.

This directory is a scaffold. Add the independently maintained Django project here when backend implementation begins.

Expected components:
- Django settings with environment-based configuration
- REST API and role-based authorization
- PostgreSQL models and migrations
- Health/readiness endpoint
- Tests and dependency lock/constraints

Do not commit .env files, database dumps, private keys, or production secrets.

Before integrating code execution, use a dedicated sandbox/runner with CPU, memory, time, filesystem, and network restrictions.
