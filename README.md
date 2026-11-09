# ft_transcendence - Full-Stack Real-Time Multiplayer Pong Platform

ft_transcendence is the final capstone project of the 42 Barcelona curriculum. Developed collaboratively by adrmarqu, fcatala-, luicasad, and maria-nm, it reimagines the iconic 1972 Atari arcade game Pong as a modern, reactive full-stack web application. The platform provides real-time local and remote multiplayer gameplay, an intelligent AI opponent, a comprehensive tournament system, secure two-factor authentication (TOTP), OAuth 2.0 integration (42 School and Google), live direct messaging, friends management, persistent player statistics, and an observability stack powered by Prometheus and Grafana.

# Prerequisites

To build and run ft_transcendence, ensure you have installed:

- Docker Engine (version 24.0.0 or higher)
- Docker Compose (v2 integrated)
- GNU Make
- A modern web browser with WebSockets support (Chrome, Firefox, Safari, Edge)

# Configuration

1. Clone the repository:
```bash
git clone https://github.com/adrmarqu/ft_transcendence.git
cd ft_transcendence
```

2. Environment secrets configuration:
On first run, the Makefile will prompt for required production secrets and populate the root .env file:
- POSTGRES_PASSWORD: Password for the PostgreSQL database instance
- GRAFANA_USER: Administrator username for Grafana monitoring dashboards
- GRAFANA_PASSWORD: Administrator password for Grafana
- OAUTH_GOOGLE_CLIENT_ID: Client ID for Google OAuth authentication
- OAUTH_GOOGLE_CLIENT_SECRET: Client Secret for Google OAuth
- OAUTH_42_CLIENT_ID: 42 School intranet application UID
- OAUTH_42_CLIENT_SECRET: 42 School intranet application Secret
- GITHUB_TOKEN: GitHub access token for repository tracking

You can also create or edit .env directly before launching:
```bash
cp .env.example .env
```

# Execution

### Start the Platform

Compile, assemble secrets, and launch all microservices in detached mode:
```bash
make
```

### Accessing Endpoints

Once all containers are healthy, access the platform through these URLs:
- Main Web Application: https://localhost
- Grafana Metrics Dashboard: http://localhost:8443/grafana
- Adminer Database Manager: http://localhost:8443/adminer

Note: Because the HTTPS reverse proxy uses a local self-signed TLS certificate, accept the browser security prompt on your initial visit.

### Stop the Platform

Stop all containers while preserving database volume data:
```bash
make down
```

# Project Structure

```
ft_transcendence/
├── Makefile                 # Docker compose lifecycle automation
├── clean_env.sh             # Script to reset environment variables
├── entrega.sh               # Evaluation verification script
├── test_listeners.sh        # WebSocket listener test runner
├── docs/                    # Architectural documents and design schemas
├── tests/                   # Automated unit and integration tests
└── srcs/
    ├── requirements/
    │   ├── nginx/           # Reverse proxy with TLS 1.3 encryption
    │   ├── frontend/        # React single page application with SCSS styling
    │   ├── backend/         # NestJS modular API server and WebSockets gateway
    │   ├── auth/            # 2FA TOTP authentication microservice
    │   ├── postgres/        # PostgreSQL relational database
    │   ├── adminer/         # Lightweight database management UI
    │   ├── prometheus/      # Metrics collection and scraping service
    │   └── grafana/         # Real-time metrics visualization dashboards
```

# Commands and Makefile Targets

- make or make all: Verifies secrets, builds container images, and starts all services
- make up: Starts existing containers without rebuilding
- make down: Stops running containers gracefully
- make logs: Streams live logs from all microservices simultaneously
- make clean: Removes temporary files and build artifacts
- make fclean: Stops containers, removes networks, and deletes Docker persistent volumes
- make re: Completely resets the stack (make fclean followed by make all)

# Platform Features

- Real-Time Gameplay: Play Pong locally with two players on one keyboard, challenge an AI opponent, or play remotely over low-latency WebSockets.
- Matchmaking and Tournaments: Create custom brackets and compete in elimination tournament tournaments with live score updates.
- Robust Authentication: Standard credential login, OAuth 2.0 (Google and 42 Intra), and optional Two-Factor Authentication (TOTP via Google Authenticator).
- Social and Chat: Live direct messaging, chat channels, block list, and real-time online/playing friend status indicators.
- Metrics and Observability: Prometheus metrics exporter integrated with preconfigured Grafana performance dashboards.
- Multi-Language Support: Full internationalization across English, Spanish, French, and Catalan.

# Team Information (42 Barcelona)

- luicasad (Luis): Project Manager, Developer (Database architecture, Drizzle ORM, TOTP microservice, Grafana, Adminer, documentation)
- fcatala- (Xavi): Product Owner, Developer (Authentication system, OAuth 42 and Google, user profiles, avatar pipeline)
- maria-nm (Natalia): Product Owner, Developer (WebSocket gateways, real-time chat, remote Pong synchronization, Prometheus monitoring, friend system)
- adrmarqu (Adrià): Developer (Local Pong engine, AI bot logic, complete CSS visual styling, responsiveness, and UI components)

# Author Details

Author: Adrià Márquez Nebot
Github: https://github.com/adrmarqu
LinkedIn: https://www.linkedin.com/in/adria-marquez
Portfolio: https://adrmarqu.github.io
