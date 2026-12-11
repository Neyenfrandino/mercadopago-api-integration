# Mercado Pago API Integration

Historical backend integration project (2024) by Neyen Frandino, presented as a source-code portfolio.

## Project overview

The project explores payment integration for a web application through a REST API, using the Mercado Pago SDK to create payment preferences and HTTP requests to retrieve payment status.

## Technologies

- Python and FastAPI
- Mercado Pago SDK and HTTPX
- Pydantic and environment-based configuration

## Repository structure

- `app/routers/mercado_pago.py` — API routes and SDK configuration.
- `app/repository/mercado_pago_repo.py` — payment preference and status integration.
- `app/schema.py` — request schemas and example data.
- `main.py` — API application and local CORS configuration.
- `.env.example` — configuration template without an access token.

## Portfolio status

This is a historical code sample, not an operational payment service. The original Git history is not included. The sample uses local addresses and example data; the provider API address is retained to illustrate the integration. No real payments, production deployment, or live credentials are required for reviewing this repository.

Functional tests, dependency vulnerability audits, and authorization hardening have not been completed. Do not deploy or connect the sample to a real payment account. If experimenting locally, use only sandbox credentials and fictitious data.

## Author

Neyen Frandino — software development, API integrations and business process systems.

## Historical dependency security notice

The dependency list is historical and unpinned. No resolved dependency environment or complete vulnerability audit has been established. This repository is intended for source-code review only; do not install, run or deploy it as-is. Any future operational use requires a separate dependency resolution, security review and functional validation.
