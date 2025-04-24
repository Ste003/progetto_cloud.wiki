# **To-Do List - Solution Design**

## **Introduzione e contesto business**

### **1.1 Obiettivi del progetto**

L'obiettivo principale del progetto è sviluppare un'applicazione **To-Do List** distribuita in cloud. Questa applicazione permette agli utenti di creare, modificare e monitorare attività, con funzionalità avanzate di notifiche e gestione utenti. Le richieste chiave del progetto includono:

- **RC1**: Sviluppare un'architettura distribuita in cloud.  
- **RC2**: Garantire che ogni utente possa creare e modificare solo le proprie attività, mantenendo un livello di sicurezza e autenticazione.  
- **RC3**: Implementare un sistema di notifiche in tempo reale per le attività chiuse tramite **Kafka** e bot Telegram/Discord/servizio email.

---

### **1.2 Contesto business**

L'applicazione **To-Do List** opera nel contesto della gestione personale e collaborativa delle attività quotidiane, offrendo strumenti semplici ma efficaci per gli utenti.  

#### **1.3 Ruoli e funzionalità principali**

1.3.1. **Utenti generici**:  
   - Creazione di nuove attività personali.  
   - Modifica e chiusura delle proprie attività.  
   - Possibilità di sottoscriversi alle attività create da altri utenti.  
   - Ricezione di notifiche quando un'attività seguita viene chiusa.  

1.3.2. **Amministratori di sistema**:  
   - Gestione degli utenti e delle attività.  
   - Monitoraggio delle performance del sistema e gestione delle notifiche.  

---

#### **1.4 Componenti e interazioni**

L'architettura del sistema si basa su diversi componenti chiave:

1.4.1. **Frontend (Vue.js)**:  
   - Interfaccia utente semplice e intuitiva per la gestione delle attività.  
   - Comunicazione con il backend tramite REST API.  

1.4.2. **Backend (Node.js)**:  
   - Gestione della logica di business per utenti e attività.  
   - Comunicazione con il database PostgreSQL per la persistenza dei dati.  
   - Pubblicazione di eventi Kafka quando un'attività viene chiusa.  

1.4.3. **Database (PostgreSQL)**:  
   - Archiviazione sicura e scalabile delle attività e degli utenti.  
   - Gestione dei permessi utente tramite ruoli e autenticazione.  

1.4.4. **Event Bus (Kafka)**:  
   - Pubblicazione degli eventi in tempo reale relativi alla chiusura delle attività.  
   - Interfaccia come bot Telegram o servizi di notifica email. 

## **1.5 Architettura del Sistema**

![image](https://github.com/user-attachments/assets/0df61c5f-b068-4ca9-bfd9-dae05be4aeb5)
