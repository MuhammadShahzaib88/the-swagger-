# The Swagger – Project Management Platform

A full-stack project management platform built for design & construction teams. Manage projects, track budgets, assign tasks, and collaborate across roles — all in one place.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![NestJS](https://img.shields.io/badge/NestJS-11-red?logo=nestjs)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-blue?logo=postgresql)
![TailwindCSS](https://img.shields.io/badge/Tailwind-v4-38bdf8?logo=tailwindcss)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, Tailwind CSS v4, Radix UI |
| Backend | NestJS 11, Passport.js, JWT (HTTP-only cookies) |
| Database | PostgreSQL + Prisma ORM |
| Monorepo | pnpm workspaces + Nx |
| Linting | Biome |

---

## Project Structure

```
the-swagger/
├── apps/
│   ├── api/          # NestJS backend (port 4200)
│   └── web/          # Next.js frontend (port 4000)
├── packages/
│   └── shared/       # Shared types & constants
├── pnpm-workspace.yaml
└── package.json
```

---

## Prerequisites

- Node.js >= 18
- pnpm >= 9 (`npm install -g pnpm`)
- PostgreSQL running locally

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/the-swagger.git
cd the-swagger
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Set up environment variables

**API** — create `apps/api/.env`:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/the_swagger_dev?schema=public"
JWT_SECRET="your-super-secret-jwt-key-change-in-production"
JWT_EXPIRES_IN="7d"
PORT=4200
NODE_ENV=development
COOKIE_SECRET="your-cookie-secret-change-in-production"
CORS_ORIGIN=http://localhost:4000
```

> No `.env` is needed for the web app in local development.

### 4. Set up the database

```bash
# Run migrations
cd apps/api
npx prisma migrate dev

# Seed test data
cd ../..
pnpm db:seed
```

### 5. Start the development servers

```bash
pnpm dev
```

This starts both the API (port 4200) and the web app (port 4000) concurrently.

Open [http://localhost:4000](http://localhost:4000) in your browser.

---

## Test Accounts

All test accounts use the password: **`Password123!`**

```
─────────────────────────────────────────────
Test Credentials (all passwords: Password123!)
─────────────────────────────────────────────
admin@devopsmolvi.com       → ADMIN
manager@devopsmolvi.com     → DESIGN_MANAGER
client@devopsmolvi.com      → CLIENT
contractor@devopsmolvi.com  → CONTRACTOR
viewer@devopsmolvi.com      → VIEWER
─────────────────────────────────────────────
```

---

## Available Scripts

Run these from the project root:

| Command | Description |
|---|---|
| `pnpm dev` | Start both API and web in dev mode |
| `pnpm build` | Build both apps for production |
| `pnpm db:seed` | Seed the database with test data |
| `pnpm lint` | Lint with Biome |
| `pnpm format` | Format with Biome |
| `pnpm check:fix` | Lint + format fix |

---

## API

- Base URL: `http://localhost:4200/api/v1`
- Swagger Docs: [http://localhost:4200/api/docs](http://localhost:4200/api/docs)
- Auth: HTTP-only cookie (`access_token`) set on login

### Key Endpoints

| Method | Route | Description |
|---|---|---|
| POST | `/api/v1/auth/login` | Login |
| POST | `/api/v1/auth/logout` | Logout |
| GET | `/api/v1/auth/me` | Current user |
| GET | `/api/v1/projects` | List projects |
| POST | `/api/v1/projects` | Create project |
| GET | `/api/v1/projects/:id` | Get project |
| GET | `/api/v1/projects/:id/tasks` | List tasks |
| GET | `/api/v1/users` | List users |

---

## Deployment (Ubuntu/EC2)

### Nginx config

```nginx
server {
    listen 80;
    server_name your-server-ip-or-domain;

    location /api/ {
        proxy_pass http://localhost:4200/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location / {
        proxy_pass http://localhost:4000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Running with PM2

```bash
npm install -g pm2

# Build the web app first
cd apps/web && pnpm build && cd ../..

# Start both processes
pm2 start "pnpm run start -- -p 4000" --name web --cwd apps/web
pm2 start "pnpm run start:prod" --name api --cwd apps/api

pm2 save
pm2 startup
```

### Production environment variables

Update `apps/api/.env` for production:

```env
NODE_ENV=production
CORS_ORIGIN=http://your-server-ip
```

> Once you add HTTPS/SSL, update the cookie options in `apps/api/src/auth/auth.service.ts` to re-enable `secure: true` and `sameSite: 'strict'`.

---

## Containerization (Docker)

### Prerequisites

- Docker installed
- Create the shared network (one-time setup):

```bash
docker network create the-swagger-net
```

### Build Images

```bash
# Database
docker build -f Dockerfile.db -t swagger-db:latest .

# API
docker build -f Dockerfile.api -t swagger-api:latest .

# Web
docker build -f Dockerfile.web -t swagger-web:latest .
```

### Run Containers

Run in this order — DB must be up before the API starts.

```bash
# 1. Database
docker run -d \
  --name the-swagger-db \
  --network the-swagger-net \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  swagger-db:latest

# 2. API (migrations + seed run automatically on startup)
docker run -d \
  --name the-swagger-api \
  --network the-swagger-net \
  -p 4200:4200 \
  -e DATABASE_URL="postgresql://postgres:postgres@the-swagger-db:5432/the_swagger_dev?schema=public" \
  -e JWT_SECRET="your-super-secret-jwt-key-change-in-production" \
  -e JWT_EXPIRES_IN="7d" \
  -e PORT=4200 \
  -e NODE_ENV=production \
  -e COOKIE_SECRET="your-cookie-secret-change-in-production" \
  -e CORS_ORIGIN="http://localhost:4000" \
  swagger-api:latest

# 3. Web
docker run -d \
  --name swagger-web \
  --network the-swagger-net \
  -p 4000:4000 \
  -e API_BASE_URL=http://the-swagger-api:4200 \
  swagger-web:latest
```

### Test Accounts

See the [Test Accounts](#test-accounts) section above. The API container automatically runs migrations and seeds the database on first startup.

### Ports

| Service | Port |
|---|---|
| Web | 4000 |
| API | 4200 |
| PostgreSQL | 5432 |

---

## Deployment (AWS ECS + Fargate)

This project is fully deployable to AWS ECS using Fargate. The API and Web run as separate ECS services behind a single Application Load Balancer. The database runs on Amazon RDS (PostgreSQL).

### Architecture

```
Internet
    │
    ▼
Application Load Balancer (swagger-lb)
    │
    ├── /api/*  ──▶  ECS Service: the-swagger-api  (port 4200)
    │                      │
    │                      ▼
    │               Amazon RDS (PostgreSQL)
    │
    └── /*      ──▶  ECS Service: the-swagger-web  (port 4000)
```

### Prerequisites

- AWS CLI configured
- Docker installed
- An ECS cluster named `the-swagger-cluster`
- An Application Load Balancer with two target groups:
  - `swagger-tg` → API (port 4200), path `/api/*`
  - `swagger-web-tg` → Web (port 4000), default rule
- Amazon RDS PostgreSQL instance
- Two ECR repositories: `the-swagger-api` and `the-swagger-web`

### IAM Roles Required

Two IAM roles are needed with the `ecs-tasks.amazonaws.com` trust relationship:

**ecsTaskExecutionRole** — attach these managed policies:
- `AmazonECSTaskExecutionRolePolicy`
- `SecretsManagerReadWrite`

**ecsTaskRole** — attach these managed policies:
- `SecretsManagerReadWrite`

### Secrets Manager

Store the following secrets in AWS Secrets Manager:

```bash
aws secretsmanager create-secret \
  --name "the-swagger/database-url" \
  --secret-string "postgresql://postgres:PASSWORD@YOUR_RDS_ENDPOINT:5432/the_swagger_dev?schema=public"

aws secretsmanager create-secret \
  --name "the-swagger/jwt-secret" \
  --secret-string "your-jwt-secret"

aws secretsmanager create-secret \
  --name "the-swagger/cookie-secret" \
  --secret-string "your-cookie-secret"

aws secretsmanager create-secret \
  --name "the-swagger/cors-origin" \
  --secret-string "http://your-alb-dns"
```

### Task Definitions

Task definition templates are in the `ecs/` directory:

- `ecs/task-definition-api.json` — API task definition
- `ecs/task-definition-web.json` — Web task definition

Replace the following placeholders before registering:

| Placeholder | Description |
|---|---|
| `YOUR_ACCOUNT_ID` | Your AWS account ID |
| `YOUR_REGION` | Your AWS region (e.g. `ap-south-1`) |
| `YOUR_ALB_DNS` | Your ALB DNS name |
| `XXXXXX` | Secret ARN suffix from Secrets Manager |

Register them via the ECS Console (Task Definitions → Create new task definition with JSON) or CLI:

```bash
aws ecs register-task-definition \
  --cli-input-json file://ecs/task-definition-api.json \
  --region YOUR_REGION

aws ecs register-task-definition \
  --cli-input-json file://ecs/task-definition-web.json \
  --region YOUR_REGION
```

### CloudWatch Log Groups

Create log groups before running the services:

```bash
aws logs create-log-group --log-group-name /ecs/the-swagger-api --region YOUR_REGION
aws logs create-log-group --log-group-name /ecs/the-swagger-web --region YOUR_REGION
```

### ECS Services

Create services via ECS Console → your cluster → Services → Create:

| Setting | API Service | Web Service |
|---|---|---|
| Launch type | Fargate | Fargate |
| Task definition | `the-swagger-api` | `the-swagger-web` |
| Service name | `the-swagger-api-service` | `the-swagger-web-service` |
| Desired tasks | 1 | 1 |
| Load balancer | `swagger-lb` | `swagger-lb` |
| Target group | `swagger-tg` | `swagger-web-tg` |

> The API container automatically runs Prisma migrations and seeds the database on every startup.

### CI/CD with GitHub Actions

Two workflows handle automated deployments:

| Workflow | File | Trigger |
|---|---|---|
| Deploy API | `.github/workflows/deploy-api.yml` | Push to `main` touching `apps/api/**` |
| Deploy Web | `.github/workflows/deploy-web.yml` | Push to `main` touching `apps/web/**` |

Add these secrets to your GitHub repository under Settings → Secrets → Actions:

| Secret | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | IAM user secret key |

The IAM user behind these keys needs the following permissions:
- `ecr:*` (push images)
- `ecs:DescribeTaskDefinition`
- `ecs:RegisterTaskDefinition`
- `ecs:UpdateService`
- `ecs:DescribeServices`
- `iam:PassRole`

---

## Features

- JWT authentication via HTTP-only cookies
- Role-based access (Admin, Design Manager, Client, Contractor, Viewer)
- Project management with status tracking and budget monitoring
- Task management per project with comments
- Team/user management
- Swagger API documentation
- Monorepo with shared types between frontend and backend

---

The app as in the final live version :)

<img width="1521" height="836" alt="image" src="https://github.com/user-attachments/assets/051c2b8c-968b-47c5-abe5-50b3bbfdee0c" />

<img width="1274" height="845" alt="image" src="https://github.com/user-attachments/assets/f9b2f24d-6e2f-46b7-a684-62e658fe9600" />

<img width="1860" height="736" alt="image" src="https://github.com/user-attachments/assets/d8f63d34-faaf-4386-b0a7-6f41a112cd51" />

<img width="1883" height="807" alt="image" src="https://github.com/user-attachments/assets/5d11c722-79e4-453b-92ba-a0100377f72e" />



shahzaib deploy


# The Swagger – AWS ECS Deployment

Design & construction project management app (NestJS API + Next.js web + PostgreSQL), deployed on **AWS ECS Fargate** behind an **Application Load Balancer**.

## Live URLs

| What | URL |
|---|---|
| Web app | http://swagger-alb-807947001.ap-southeast-2.elb.amazonaws.com |
| API docs (Swagger) | http://swagger-alb-807947001.ap-southeast-2.elb.amazonaws.com/api/docs |
| API health check | http://swagger-alb-807947001.ap-southeast-2.elb.amazonaws.com/api/v1/health |

Test accounts (seed data, for demo only): `admin@devopsmolvi.com`, `manager@devopsmolvi.com`, `client@devopsmolvi.com`, `contractor@devopsmolvi.com`.

## Architecture

```mermaid
flowchart LR
    U[User / Browser] --> ALB[Application Load Balancer<br/>swagger-alb :80]
    ALB -- "/api/*" --> API[ECS Service<br/>the-swagger-api-service<br/>port 4200]
    ALB -- "everything else" --> WEB[ECS Service<br/>the-swagger-web-service<br/>port 4000]
    API --> RDS[(RDS PostgreSQL<br/>the-swagger-db)]
    SM[AWS Secrets Manager] -. injects secrets .-> API
    GH[GitHub Actions] -- build and push --> ECR[Amazon ECR]
    ECR -- image --> API
    ECR -- image --> WEB
```

- **ELB** has two target groups: `swagger-web-tg` (4000, frontend) and `swagger-api-tg` (4200, backend). A listener rule sends `/api/*` to the API; all other paths go to the web app.
- **ECS** runs two Fargate services (each with its own task definition).
- **RDS** is private (not publicly accessible). Only the ECS security group can reach port 5432.
- **Secrets Manager** stores database URL, JWT secret, cookie secret and CORS origin. They are injected into the API container at start.

## AWS resources (region `ap-southeast-2`)

| Resource | Name |
|---|---|
| ECR repositories | `the-swagger-api`, `the-swagger-web` |
| RDS PostgreSQL 17 | `the-swagger-db` (db `the_swagger_dev`, `db.t4g.micro`) |
| Secrets Manager | `the-swagger/pg-database-url`, `the-swagger/jwt-secret`, `the-swagger/cookie-secret`, `the-swagger/cors-origin` |
| Security groups | `swagger-alb-sg`, `swagger-ecs-sg`, `swagger-rds-sg` |
| Load balancer | `swagger-alb` (HTTP :80) |
| Target groups | `swagger-api-tg` (:4200, health `/api/v1/health`), `swagger-web-tg` (:4000, health `/`, success codes `200-399`) |
| ECS cluster | `the-swagger-cluster` |
| ECS services | `the-swagger-api-service`, `the-swagger-web-service` |
| Task definitions | `the-swagger-api`, `the-swagger-web` (`task-definition-*.json`) |
| IAM | `ecsTaskExecutionRole` (secrets, logs, ECR), `github-deploy` user for CI |

Security group rules:

- `swagger-alb-sg`: inbound 80 from anywhere.
- `swagger-ecs-sg`: inbound 4000 and 4200 from `swagger-alb-sg`.
- `swagger-rds-sg`: inbound 5432 from `swagger-ecs-sg`.

## CI/CD

Two GitHub Actions workflows run on every push to `main`:

- `.github/workflows/deploy-api.yml` – builds the API image, pushes it to ECR, registers the task definition and updates `the-swagger-api-service`.
- `.github/workflows/deploy-web.yml` – same for the web app and `the-swagger-web-service`.

Required GitHub secrets (Settings → Secrets and variables → Actions):

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

The names must match exactly. Never commit keys to the repo.

## Changes made in the code

- Added `GET /api/v1/health` (`apps/api/src/health.controller.ts`) for ALB and ECS health checks.
- Aligned region and account in the workflows and both task definitions.
- Task definitions use Secrets Manager (`secrets`) instead of plain environment values for sensitive data.

## Problems faced and fixes

| Problem | Cause | Fix |
|---|---|---|
| Workflow failed: "Credentials could not be loaded" | GitHub secrets were named `ACCESSKEY` / `SECRETACCESSKEY` | Renamed to `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` |
| API task stopped: AccessDenied on `GetSecretValue` | `ecsTaskExecutionRole` had no Secrets Manager permission | Added inline policy for `the-swagger/*` secrets |
| Web task stopped: AccessDenied on `logs:CreateLogGroup` | Role could not create the log group | Created `/ecs/the-swagger-web` log group manually and added logs permission |
| Web showed `503` and target group had 0 targets | Web service was not attached to the load balancer | Recreated `the-swagger-web-service` with `swagger-alb` and `swagger-web-tg` |
| Web target unhealthy: health check returned `307` | Next.js `/` redirects to `/login` | Set target group success codes to `200-399` |

## Redeploy

```bash
git add .
git commit -m "your change"
git push origin main
```

GitHub Actions builds the images and rolls out new ECS tasks automatically. Check progress in the repo's **Actions** tab and in ECS → `the-swagger-cluster` → Services.

## Cost and cleanup

ALB, Fargate tasks and RDS are billed while running. To stop charges after a demo:

1. Set **Desired tasks = 0** on both ECS services.
2. Delete `swagger-alb`.
3. Stop or delete `the-swagger-db`.

## Next steps

- Custom domain and HTTPS (ACM certificate, HTTPS listener on 443).
- CloudWatch alarms and dashboards.
- Service auto scaling.
- Infrastructure as code (Terraform).
- Change seed passwords before any real use.





Short workflow

AWS (region ap-southeast-2)

ECR: the-swagger-api, the-swagger-web
RDS PostgreSQL 17 (the-swagger-db, db the_swagger_dev, public access No)
Security groups: swagger-alb-sg (80), swagger-ecs-sg (4000, 4200 from alb-sg), swagger-rds-sg (5432 from ecs-sg)
ecsTaskExecutionRole mein Secrets Manager aur Logs ki permission pehle hi lagayein
Log groups: /ecs/the-swagger-api, /ecs/the-swagger-web
Secrets: the-swagger/pg-database-url, jwt-secret, cookie-secret, cors-origin
Target groups: swagger-api-tg (4200, /api/v1/health), swagger-web-tg (4000, /, success codes 200-399)
ALB swagger-alb: default swagger-web-tg, rule /api/* to swagger-api-tg
ECS cluster the-swagger-cluster
Dono task definitions register karein
Dono services banayein, banate waqt ALB aur target group zaroor jodein

GitHub
12. IAM user github-deploy aur access key
13. Secrets: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY (naam bilkul yehi)
14. git push origin main, phir Actions mein dono workflows hare hone dein

Test
15. http://ALB-DNS par login, /api/docs, /api/v1/health

Agar kahin atak jao to bhejein: step number, ECS service ke Events ki upar ki 3 lines, aur target group ka status.
