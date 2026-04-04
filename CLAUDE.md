# bookstack-api
**Type:** Internal (Infrastructure) | **Status:** Active

## About
BookStack — ALAI knowledge wiki. Laravel PHP app deployed at https://docs.basicconsulting.no (Azure VM). Local dev via Docker.

## Key Paths
- **Root:** ~/projects/bookstack-api/
- docker-compose.yml — local dev setup
- resources/ — views, themes
- docs/ — BookStack documentation

## Tech Stack
- Laravel (PHP) + BookStack
- Docker Compose (dev)
- Production: Azure VM (https://docs.basicconsulting.no)

## Rules
1. Production is on Azure VM — local is DEV ONLY
2. NEVER commit secrets or API keys
3. Theme changes go in resources/

---
> Boundaries: NEVER write outside ~/projects/bookstack-api/. Global rules: ~/system/rules/
