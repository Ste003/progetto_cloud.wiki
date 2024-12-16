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

//www.plantuml.com/plantuml/dpng/VLNRRYCt37ttLt3TXpf04Y-mHL7qQND9YqMJm4tYlXgqH3j4DD90qhZT5FsN_aj_hAGiUtmnDZ4ykl1SH97ZpobZp5tZ1X_O6zTPWjUSs_JpU1pnpyibvzTktYMA9lXCFb-Qq8nRXrun5obRn_FnpGyN4rsQFjoF6qoPeYpDRWI1x2bUjie_-1vkQS6Utpbu0aiC9hWGUV31wZh15Y1GsO3lqDgVwCVj_jrVmkpHpPw_YaQpYRAVz7yRzH9QDfkznSAOZnzL-vaLWz16EIUtw6XGQQv3vot6hwDKvkSmV0aNjm7k1J4yWxy787_wrHiSBM99XvNWN-fmAEC_EjB75rc82pI64RfCCeEM8fX860a8bfGoomXpvXNd__uTdXtmpz6yhUclPLJP7uDLUXZ-glXa21o22qis29P1hacmAPq35b5Phgbc-Qme9eRChKvW7G04j2g3tt3nXZ1Y3qaJj9o7aC-EN5dCECT4ukMs3jNN9AIyZFJy-xtE7gW9aT_ViOgSzyS4WfHHv2mvzwtZlwcTMV4sasC9wzhWdQx0TPT4gCz2FOFb7INpobtINFkGUM4GJF20hY4VeFEXbDydQ2W7WQMM32_OO6QnKhn8mL1SyNkXBHoQvL7FS61v9iKveWRPpTRH5CNYdIx0OrrGqyyFBvCrjQcbicBS2BmIwApG34y9M4ucH3kRXwnti9x1TSZ3dUdLvCifvjH1ZJX9dSdHCc9JkL_gj99lvzzWtuG8_J_QSLSvQtTFAARWHrqg6PdAOziYk2ptfrV33bBjqBvLpYKTgKCdrRJVE8wWZQ6Dl5z4LGfjmruqhlIvNodG1CzY2tS41IXkdyYLTc78ihjq35Zy2uPX_VBZSXu9h8VPUGbCCwjBuTBzwc0tuA7gdX9J_gODNgkum7jS_nvuaZGpYM6zWIgptTrfp9kdwIrSRP8odfOUF8m_xg_IMTm3uQOqq87TKrsKZlkaY1rf77N7uxPwxch5dyJj5tqFwglv9EoWe7lSJfqEFfEt-kFqFm00
