# Prerequisites

1. Have [Docker Engine](https://docs.docker.com/engine/install/) installed and running.

# Build and Run

1. Clone the project locally.
2. Copy `.env.example` into `.env`, and change environment variables accordingly.
3. `docker-compose up --build`.
4. Run the `migration-helper.sh` if it's your first time running the project. (Database migrations)