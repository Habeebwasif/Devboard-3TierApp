## DevBoard: 3-Tier App with a DevSecOps Pipeline

DevBoard is a task board application with a React (Vite) frontend, a Go backend and a PostgreSQL database, containerised with Docker. I started from an existing project and templates, then configured and debugged the CI/CD pipeline.

## Architecture

### Application (runtime)

```mermaid
flowchart LR
    U[Browser] -->|localhost:8080| F
    subgraph D[Docker Compose]
        F[Frontend<br/>React + Vite :4173] -->|/api| B[Backend<br/>Go]
        B --> P[(PostgreSQL :5432)]
        P --- V[(pgdata volume)]
    end
```

### CI/CD pipeline

```mermaid
flowchart TD
    Dev[Developer] -->|push or merge to main| GH[GitHub Actions]

    subgraph CI[CI: GitHub-hosted runners]
        Q[Code quality]
        T[Tests]
        S[Secret scan]
        DS[Dependency scan]
        DC[Hadolint + Trivy]
        SQ[SonarQube Cloud]
    end

    GH --> Q & T & S & DS & DC & SQ
    Q & T & S & DS & DC & SQ --> PUSH[Build and push images]
    PUSH --> HUB[(Docker Hub)]
    PUSH --> DEP

    subgraph CD[CD: self-hosted runner on my laptop]
        DEP[Deploy with Docker Compose] --> ZAP[OWASP ZAP scan]
    end

    HUB -->|pull images| DEP
```

### Pipeline stages

Runs on every push to `main` using GitHub Actions.

| Stage | What it does |
|---|---|
| Code quality and tests | Checks the code and runs tests |
| Secret scanning | Gitleaks looks for leaked credentials |
| Dependency scanning | Finds vulnerable packages |
| Docker checks | Hadolint lints Dockerfiles, Trivy scans for vulnerabilities |
| SonarQube Cloud | Static code analysis |
| Docker push | Publishes images to Docker Hub |
| Deploy | Runs Docker Compose on a self-hosted runner |
| DAST | OWASP ZAP baseline scan of the running app |

### Run locally

Requires Git and Docker Desktop.

```bash
git clone https://github.com/Habeebwasif/Devboard-3TierApp.git
cd Devboard-3TierApp
cp .env.example .env
docker compose up --build -d
```

Open http://localhost:8080. To stop it, run `docker compose down`.

### Problems I solved

- **Empty secrets:** secret names did not match the names used in the workflows.
- **Vulnerable dependencies:** reduced npm audit findings from 15 to 0, resolving a Vite plugin conflict.
- **Port conflicts:** other local containers were using ports 8080 and 8081.
- **Wrong images:** the deployment was pulling another account's images.
- **DAST failure:** moved the scan to the self-hosted runner so it could reach the app.