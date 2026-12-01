# Simple Banking Application

Questo repository contiene la configurazione containerizzata, l'integrazione per l'autenticazione e la pipeline CI/CD del progetto **SomeBankingApp** (frontend Angular, backend FastAPI e identity provider Keycloak).

## Architettura e Porte

| Servizio | Container / Immagine | Porta | Descrizione |
| :--- | :--- | :--- | :--- |
| **Frontend** | `banking-fe:1.0` | `http://localhost:4200` | Interfaccia web Angular (`SomeBankingFrontend`) |
| **Backend** | `banking-be:1.0` | `http://localhost:8000` | API REST FastAPI (`0.0.0.0:8000`), documentazione Swagger su `/docs` |
| **Keycloak** | `quay.io/keycloak/keycloak:26.3.5` | `http://localhost:8080` | Identity & Access Management (realm `banking`) |
| **Jenkins** | `jenkins-lts` (`jenkins-pronto`) | `http://localhost:4000` | Server CI/CD (opzionale, container separato) |

## Struttura del Repository

- `docker-compose.yaml` — Orchestra i servizi `frontend`, `backend` e `keycloak`.
- `backend/Dockerfile` — Clona il backend dal branch `develop` e avvia Uvicorn in ascolto su `0.0.0.0:8000`.
- `frontend/Dockerfile` — Compila l'applicazione Angular dal branch `develop` e la serve tramite Nginx.
- `keycloak/banking-realm.json` — Configurazione preimpostata del realm Keycloak (`banking`), dei client (`banking-frontend`, `banking-api`) e dei redirect URI (`http://localhost:4200/*`).
- `jenkins/` — Jenkinsfile e definizioni della pipeline CI/CD.

## Requisiti

- **Docker Desktop** (con Docker Compose v2)
- **Git**

## Configurazione e Avvio con Docker Compose

### 1. Configura le variabili d'ambiente

Crea un file `.env` nella cartella principale del progetto (escluso da Git tramite `.gitignore`) con le credenziali dell'amministratore di Keycloak:

```env
KEYCLOAK_ADMIN_USER=admin
KEYCLOAK_ADMIN_PASSWORD=admin