# 3. Deployment

Il progetto sfrutta un’architettura ibrida per conciliare i requisiti di Kafka, SSL tramite Cloudflare Tunnel e bot Telegram, mantenendo in cloud PostgreSQL e il frontend in container serverless.

---

## **3.1 Componenti principali**

| Componente               | Dove gira                               | Provider / Tecnologia               |
|--------------------------|------------------------------------------|-------------------------------------|
| **Database**             | Servizio gestito                         | pgEdge (PostgreSQL cloud)           |
| **Backend (Spring Boot)**| VM dedicata                              | VM su Scaleway (Docker Compose)     |
| **Kafka + Zookeeper**    | Stessa VM                                | Docker Compose su VM                |
| **SSL & Tunnel**         | Stessa VM                                | Cloudflare Tunnel (cloudflared)     |
| **Telegram Bot**         | Stessa VM (Docker)                       | Webhook via Tunnel                  |
| **Frontend (Vue.js)**    | Container Serverless                     | Scaleway Functions                  |
| **Autenticazione OAuth2**| Google Identity Platform                 | Google OAuth2                       |

---

### 1. Database (pgEdge)

- **Tipo**: PostgreSQL managed  
- **Configurazione**: URL JDBC fornito dal servizio pgEdge (sslmode=require)

---

### 2. Backend & Event Bus

- **VM su Scaleway** con Docker Compose:
  - **Spring Boot API**  
  - **Kafka Broker**  
  - **Zookeeper**  
  - **Telegram Bot**  
- **SSL / Tunnel**:  
  - `cloudflared` instaura un tunnel HTTPS sicuro su un dominio Cloudflare, instradando il traffico verso il container backend

---

### 3. Frontend (Vue.js)

- **Deploy**: Scaleway Functions (container)  
- **Accesso**: URL del container su Scaleway  

---

### 4. Autenticazione OAuth2

- **Provider**: Google  
- **Flow**:
  1. Login iniziale su `/oauth2/authorization/google`  
  2. Callback su `/login/oauth2/code/google` gestita da Spring Security  
  3. Creazione/aggiornamento sessione utente nel database

---

## **3.2 Tabella degli endpoint**

| Servizio                | Descrizione URL / Indirizzo                   |
|-------------------------|-----------------------------------------------|
| **PostgreSQL (pgEdge)** | JDBC URL fornito da pgEdge                    |
| **Backend API**         | Tunnel HTTPS Cloudflare → VM Scaleway         |
| **Kafka Broker**        | `localhost:9092` (interno VM)                 |
| **Zookeeper**           | `localhost:2181` (interno VM)                 |
| **Telegram Webhook**    | Endpoint webhook esposto via Tunnel           |
| **Frontend**            | URL del container su Scaleway Functions       |
| **OAuth2 Callback**     | `/login/oauth2/code/google` su backend via Tunnel |

> **Nota:**  
> - Il backend resta su **VM** per gestire Kafka, cloudflared tunnel e bot Telegram.  
> - Il frontend è serverless su **Scaleway Functions** per massima scalabilità.  
> - Il database in cloud su **pgEdge** garantisce alta disponibilità e replica.  
