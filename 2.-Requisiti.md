# 2. Requisiti del Progetto

Questa sezione descrive le funzionalità principali e le caratteristiche tecniche del progetto basato su Spring Boot, con frontend in Vue.js, database PostgreSQL (o CockroachDB), e integrazione con un bot Telegram per l’invio di notifiche.

## **2.1 Funzionalità principali**

- Il sistema permette agli utenti autenticati tramite Google (OAuth2) di accedere a una lista di attività (to-do).
- Gli utenti possono vedere tutte le attività, sia quelle ancora aperte che quelle già chiuse.
- Quando un’attività viene chiusa, il sistema invia automaticamente una notifica tramite un bot Telegram dedicato a tutti gli utenti iscritti a quell’attività.
- Un utente con permessi amministrativi (ad esempio, l’email `tommasostefani3@gmail.com`) può chiudere qualsiasi attività presente nel sistema.
- Ogni volta che un’attività viene chiusa, viene registrato chi ha effettuato l’azione, così da poter verificare in futuro chi ha concluso cosa.

## **2.2 Caratteristiche tecniche**

- Il backend è sviluppato in Spring Boot, con un’architettura pensata per essere chiara e manutenibile.
- Il frontend è realizzato in Vue.js e comunica con il backend attraverso un’interfaccia API.
- Il database utilizzato è PostgreSQL o, in alternativa, CockroachDB.
- L’autenticazione avviene tramite OAuth2 con Google.
- Il sistema utilizza Kafka per gestire gli eventi e garantire l’invio delle notifiche in modo reattivo e asincrono.

## **2.3 Possibili sviluppi futuri**

- Il sistema è progettato in modo da poter essere scalato in futuro se necessario, nel caso cresca il numero di utenti o attività.
- È possibile estendere la logica di notifica ad altri canali, oltre al bot Telegram, se mai dovesse servire.

## **2.4 Vincoli e integrazioni**

- È richiesto un account Google per potersi autenticare nel sistema.
- Il bot Telegram deve essere correttamente configurato con il token e l’URL per ricevere i webhook.
- Kafka deve essere attivo per gestire l’invio delle notifiche alla chiusura delle attività.

## **2.5 Assunzioni**

- Si presume che inizialmente il numero di utenti e di to-do sarà contenuto.
- Si assume che i servizi esterni come Google OAuth e Telegram rimarranno disponibili e funzionanti nel tempo.

