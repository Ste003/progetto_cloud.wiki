# **To-Do List - Solution Design**

## **1. Introduzione e contesto business**

### **1.1 Obiettivi del progetto**

L'obiettivo principale del progetto è sviluppare un'applicazione **To-Do List** scalabile e distribuita in cloud. Questa applicazione permette agli utenti di creare, modificare e monitorare attività, con funzionalità avanzate di notifiche e gestione utenti. Le richieste chiave del progetto includono:

- **RC1**: Sviluppare un'architettura distribuita basata su microservizi e container, pronta per l'implementazione in cloud.  
- **RC2**: Garantire che ogni utente possa creare e modificare solo le proprie attività, mantenendo un alto livello di sicurezza e autenticazione.  
- **RC3**: Implementare un sistema di notifiche in tempo reale per le attività chiuse tramite **Kafka** e bot Telegram/servizio email.  
- **RC4**: Garantire che l'applicazione sia scalabile in base al carico, supportando una crescita del numero di utenti e attività.  

---

### **1.2 Contesto business**

L'applicazione **To-Do List** opera nel contesto della gestione personale e collaborativa delle attività quotidiane, offrendo strumenti semplici ma efficaci per gli utenti.  

#### **Ruoli e funzionalità principali**

1. **Utenti generici**:  
   - Creazione di nuove attività personali.  
   - Modifica e chiusura delle proprie attività.  
   - Possibilità di "mettersi in ascolto" sulle attività create da altri utenti.  
   - Ricezione di notifiche quando un'attività seguita viene chiusa.  

2. **Amministratori del sistema**:  
   - Gestione degli utenti.  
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
   - Interfaccia per consumatori esterni come bot Telegram o servizi di notifica email.  

5. **Bot Telegram (Python)**:  
   - Consumo degli eventi Kafka per inviare notifiche agli utenti su Telegram.  

6. **Servizio Email (SMTP)**:  
   - Invio di notifiche via email come alternativa ai bot Telegram.  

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

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

' Definizione dei colori
!define Container_Color #add8e6
!define External_System_Color #d3d3d3
!define Topic_Color #ffcc00

' Sistema principale
System_Boundary(system, "To-Do List") {
    
    Container(frontend, "Frontend", "Vue", "Interfaccia utente per creare e gestire attività")
    Container(backend, "Backend", "Node",  "Gestisce la logica di business, autenticazione di diversi tipi di utenti e eventi Kafka (in springboot)")
    Container(database, "Database", "PostgreSQL", "Memorizza utenti, attività e stati delle attività")
    Container(kafka_event_bus, "Kafka Event Bus", "Gestisce eventi di attività chiuse e notifca con almeno uno dei 3 metodi specificati")

    ' Servizi di notifica (almeno uno)
    Container_Ext(email_notifier, "Email Notifier", "SMTP Service", "Invia notifiche via email")
    Container_Ext(discord_bot, "Discord Bot", "Discord API", "Invia notifiche su Discord")
    Container_Ext(telegram_bot, "Telegram Bot", "Telegram API", "Invia notifiche su Telegram")
}

' Attori
Person(user, "User", "Interagisce con il sistema per creare, visualizzare e gestire le proprie attività")
Person(admin, "Admin", "Gestisce e monitora il sistema")

' Relazioni tra gli attori e i contenitori
Rel(user, frontend, "Utilizza")
Rel(admin, frontend, "Monitora")

' Relazioni tra i componenti
Rel(frontend, backend, "Richieste API")
Rel(backend, database, "CRUD Attività/Utenti")
Rel(backend, kafka_event_bus, "Eventi Attività Chiuse")

' Relazioni con almeno uno dei servizi di notifica
Rel(kafka_event_bus, email_notifier, "Notifiche Email")
Rel(kafka_event_bus, discord_bot, "Notifiche Discord")
Rel(kafka_event_bus, telegram_bot, "Notifiche Telegram")

@enduml
