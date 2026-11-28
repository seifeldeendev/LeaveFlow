# Floci (local AWS) for LeaveFlow

Start it from this folder with `docker compose up -d`. Floci listens on http://localhost:4566 and keeps its data in `./data` (persistent storage).
The dashboard is at http://localhost:4500. Then deploy the services in the order given in the report's appendix
(Cognito, approval-service, balance-service, leave-request-service). No secret is stored here.
