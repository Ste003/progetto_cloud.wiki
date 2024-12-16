# **To-Do List - Solution Design**

## **1. Introduzione e contesto business**

### **1.1 Obiettivi del progetto**

L'obiettivo principale del progetto è sviluppare un'applicazione **To-Do List** scalabile e distribuita in cloud. Questa applicazione permette agli utenti di creare, modificare e monitorare attività, con funzionalità avanzate di notifiche e gestione utenti. Le richieste chiave del progetto includono:

- **RC1**: Sviluppare un'architettura distribuita in cloud.  
- **RC2**: Garantire che ogni utente possa creare e modificare solo le proprie attività, mantenendo un livello di sicurezza e autenticazione.  
- **RC3**: Implementare un sistema di notifiche in tempo reale per le attività chiuse tramite **Kafka** e bot Telegram/Discord/servizio email.

---

### **1.2 Contesto business**

L'applicazione **To-Do List** opera nel contesto della gestione personale e collaborativa delle attività quotidiane, offrendo strumenti semplici ma efficaci per gli utenti.  

#### **Ruoli e funzionalità principali**

1. **Utenti generici**:  
   - Creazione di nuove attività personali.  
   - Modifica e chiusura delle proprie attività.  
   - Possibilità di sottoscriversi alle attività create da altri utenti.  
   - Ricezione di notifiche quando un'attività seguita viene chiusa.  

2. **Amministratori di sistema**:  
   - Gestione degli utenti e delle attività.  
   - Monitoraggio delle performance del sistema e gestione delle notifiche.  

---

#### **Componenti e interazioni**

L'architettura del sistema si basa su diversi componenti chiave:

1. **Frontend (Vue.js)**:  
   - Interfaccia utente semplice e intuitiva per la gestione delle attività.  
   - Comunicazione con il backend tramite REST API.  

2. **Backend (Node.js)**:  
   - Gestione della logica di business per utenti e attività.  
   - Comunicazione con il database PostgreSQL per la persistenza dei dati.  
   - Pubblicazione di eventi Kafka quando un'attività viene chiusa.  

3. **Database (PostgreSQL)**:  
   - Archiviazione sicura e scalabile delle attività e degli utenti.  
   - Gestione dei permessi utente tramite ruoli e autenticazione.  

4. **Event Bus (Kafka)**:  
   - Pubblicazione degli eventi in tempo reale relativi alla chiusura delle attività.  
   - Interfaccia come bot Telegram o servizi di notifica email. 

---

### **1.3 Integrazioni esterne**

- **Identity Provider o autenticazione locale**:  
   Autenticazione degli utenti tramite credenziali salvate nel database PostgreSQL o integrando un provider esterno.  

- **Kafka**:  
   Gestione degli eventi per l'invio delle notifiche in tempo reale.  

- **Telegram API**:  
   Integrazione con un bot per l'invio delle notifiche direttamente agli utenti su Telegram.  

- **SMTP Service**:  
   Servizio per l'invio delle notifiche via email.  

---

## **1.4 Architettura del Sistema**

![image](https://github.com/user-attachments/assets/552c7601-e605-4192-a9f2-2290819e72e3)

