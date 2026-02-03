# 🗺️ Roadmap Tecnica — wp-mutualcredit

Questa roadmap descrive l’evoluzione tecnica del plugin **wp-mutualcredit**, dal porting fedele del modulo Drupal *mutual_credit* fino alle estensioni avanzate come federazione e routing del credito (Ripple-like).

---

## 1. Fase 1 — Porting Drupal (Mutual Credit Puro)

### 1.1 Struttura del Plugin
- Creazione struttura base del plugin WordPress
- Autoloader PSR-4
- Namespace `MutualCredit\*`
- Cartelle principali:
  - `/core`
  - `/ui`
  - `/integrations`
  - `/tests`
  - `/docs`

### 1.2 Database
- Tabelle:
  - `wp_mc_accounts`
  - `wp_mc_transactions`
  - `wp_mc_transaction_meta` (opzionale)
- Script di installazione e migrazione schema

### 1.3 Classi Core
- `MC_Account`
- `MC_Transaction`
- `MC_Ledger`
- `MC_Validator`
- `MC_Install`
- `MC_REST`

### 1.4 Funzionalità
- Creazione automatica account utente
- Trasferimenti a somma zero
- Validazione limiti
- Ledger auditabile
- REST API:
  - `GET /mc/v1/accounts/{id}`
  - `GET /mc/v1/accounts/{id}/transactions`
  - `POST /mc/v1/transaction`

### 1.5 UI Base
- Shortcode:
  - `[mc_balance]`
  - `[mc_transactions]`
  - `[mc_transfer_form]`
- Blocchi Gutenberg equivalenti
- Admin page:
  - elenco account
  - elenco transazioni
  - impostazioni limiti globali

---

## 2. Fase 2 — Integrazioni Opzionali

> Le integrazioni non introducono dipendenze obbligatorie.  
> Ogni modulo si attiva solo se il plugin esterno è presente.

### 2.1 BuddyPress / BuddyBoss
- Tab unica **Wallet**
- Sotto-sezioni:
  - Panoramica
  - Transazioni
  - Invia Crediti
  - (Opzionale) Wallet multipli
- Notifiche alla ricezione di crediti
- Supporto wallet di gruppo

### 2.2 WooCommerce
- Gateway “Mutual Credit”
- Pagamenti in crediti
- Pagamenti misti (fiat + crediti)
- Regole per percentuali massime in crediti
- Accredito automatico post-ordine

### 2.3 Multisite
- Ledger unico per tutta la rete
- Account globali
- Impostazioni centralizzate
- Base per federazione futura

---

## 3. Fase 3 — Estensioni Avanzate

### 3.1 Federazione di Circuiti
- Tabelle per nodi territoriali
- Limiti inter-nodo
- Clearing multilaterale periodico
- API per sincronizzazione ledger
- Dashboard federazione

### 3.2 Matching Commerciale (stile Sardex/WIR)
- Catalogo prodotti/servizi
- Motore di ricerca interno
- Dashboard domanda/offerta
- Ruolo “broker” opzionale

---

## 4. Fase 4 — Routing del Credito (Ripple-like)

### 4.1 Trust Lines
- Tabella `wp_mc_trust_lines`
- Limiti di fiducia tra utenti o nodi
- UI per gestione fiducia

### 4.2 Algoritmo di Routing
- Ricerca percorsi multi-hop
- Validazione capacità residua
- Ledger distribuito
- Transazioni multi-hop atomiche

### 4.3 UI Avanzata
- Visualizzazione rete di fiducia
- Percorsi suggeriti
- Analisi flussi

---

## 5. Documentazione

### Documenti previsti in `/docs/`
- `ARCHITECTURE.md`
- `ROADMAP.md`
- `DATABASE_SCHEMA.md`
- `API_REFERENCE.md`
- `INTEGRATIONS.md`
- `CONTRIBUTING.md`
- `SECURITY.md`

---

## 6. Principi di Progettazione

- Mutual credit puro come fondamento
- Modularità: tutto ciò che non è mutual credit → add-on
- Nessuna dipendenza obbligatoria
- Ledger auditabile
- Scalabilità federata
- Compatibilità multisite
- UI accessibile e block-native
- API-first
