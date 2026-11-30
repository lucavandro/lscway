# Specifiche Tecniche del Progetto: WAY Cortese (LSC WAY)

> **Documento ad uso esclusivo di sviluppatori e agenti AI.**  
> Questo file descrive l'architettura, il dominio, la struttura del codice, le convenzioni e i requisiti di sistema dell'applicazione **WAY Cortese**.

---

## 1. Panoramica del Progetto

- **Nome dell'applicazione:** WAY Cortese (`lscway`)
- **Organizzazione:** Liceo Scientifico Statale "Nino Cortese" (Maddaloni, CE - Italia)
- **Scopo:** Progressive Web App (PWA) ad alte prestazioni, mobile-first e offline-ready per la consultazione dell'orario scolastico (classi, docenti, aule), gestione e notifica delle ore di sostituzione dei docenti, consultazione delle credenziali hotspot LIM e bacheca canali social scolastici.
- **Utenti di riferimento:**
  - **Studenti e Famiglie:** consultazione orario classe, aula e docenti, visualizzazione giornaliera e settimanale, canali social, QR code per condivisione.
  - **Docenti:** consultazione orario personale, gestione e notifica in tempo reale delle ore di sostituzione assegnate, credenziali hotspot LIM delle aule.
  - **Personale ATA e Collaboratori scolastici:** consultazione ubicazione classi e aule.
- **URL di produzione:** `https://www.liceoscientificocortese.edu.it/app/way/tmp/`
- **Ambiente di hosting:** Apache Web Server con supporto `.htaccess`, SPA statica servita sotto un path nidificato (`/app/way/tmp`).

---

## 2. Stack Tecnologico

| Componente | Tecnologia | Versione / Note |
|---|---|---|
| **Framework Frontend** | Svelte / SvelteKit | `svelte` 4.2.7, `@sveltejs/kit` 2.0.0 |
| **Adapter SvelteKit** | `@sveltejs/adapter-static` | 3.0.9 (configurato come SPA pura: `ssr: false`, `prerender: false`, fallback `index.html`) |
| **Bundler & Dev Server** | Vite | 5.0.3, porta locale `1987`, binding `--host` |
| **UI Framework & Stili** | Pure CSS Design System | `app.css` (custom dark/light tokens, `:where()` reset, font scaler, view transitions) |
| **State Management** | Svelte Stores (Writable / Readable) | Store reattivi con sincronizzazione `localStorage` |
| **PWA & Offline** | Workbox CDN 5.1.2 + Custom Service Worker | Manifest V3, strategie `CacheFirst` per bundle immutabili, `StaleWhileRevalidate` per asset statici e shell SPA |
| **Autenticazione** | Google Identity Services (GIS) | OAuth 2.0 client-side JWT decode ristretto al dominio `@lscortese.com` |
| **Notifiche** | Web Notifications API + Web Push API (VAPID) + Service Worker | Notifiche push in background per sostituzioni docenti (OrarioLSC API v1) |

---

## 3. Architettura dell'Applicazione

### 3.1. Single Page Application (SPA) Pura
L'applicazione viene compilata come una SPA statica (senza SSR a runtime Node.js):
- `src/routes/+layout.js` dichiara:
  ```javascript
  export const prerender = false;
  export const ssr = false;
  ```
- `svelte.config.js` configura l'adapter:
  ```javascript
  adapter: adapter({
      pages: 'build',
      assets: 'build',
      fallback: 'index.html',
      precompress: false,
      strict: true
  }),
  paths: {
      base: '/app/way/tmp'
  }
  ```
- **Invariante per Agenti AI:** qualsiasi route interna, link, o fetch ad asset interni **deve** utilizzare o tenere conto del prefisso `base` importato da `$app/paths` (es. `<a href="{base}/docente">`). Per i link e i redirect alla home page usare sempre `${base}/` con slash finale (e mai `base || "/"` senza slash finale), così da evitare redirect `301` di Apache verso `http://` dietro reverse proxy. In `static/.htaccess`, `DirectorySlash Off` è combinato con `RewriteOptions AllowNoSlash` e con una regola di riscrittura esplicita che reindirizza `/app/way/tmp` alla versione con slash finale forzando il protocollo `https://`, eliminando sia il rischio di `403 Forbidden` (da `mod_autoindex`) sia il declassamento a `http://` da parte di `mod_dir`. Inoltre, `Header edit Location "^http://" "https://"` funge da ulteriore barriera di sicurezza.

### 3.2. Caching, Indicizzazione O(1) e Avvio Istantaneo (Stale-While-Revalidate)
1. **Preload anticipato in `app.html`:** prima ancora che il bundle JS di Svelte si carichi, un piccolo script inline in `app.html` avvia la fetch dei dati orario salvando la Promise in `window.__lscwayInitialDataPromise`.
2. **Memoria locale (`localStorage`) e Indicizzazione `O(1)`:** i dati dell'orario vengono salvati sotto la chiave `lscway_orario_cache_v1` in modo asincrono con `requestIdleCallback` e arricchiti in memoria con una proprietà non-enumerabile `_index` (`byClass`, `byTeacher`, `byAula`) per lookup istantanei $O(1)$ al cambio selezione.
3. **Ripristino immediato e Revalidation intelligente:** all'apertura dell'app, se i dati sono in cache vengono immediatamente mostrati; la revalidation in background aggiorna lo store `timetableData` e `localStorage` **solo se il payload ricevuto differisce effettivamente da quello in cache**, evitando re-render ridondanti.
4. **Migrazione Chunk Immutabili e Filtro Risorse nel Service Worker:** ad ogni cambio di `CACHE_VERSION`, l'evento `activate` di `static/service-worker.js` migra nella nuova cache i file `/_app/immutable/` già presenti nella cache precedente prima di rimuoverla, azzerando il riscaricamento dei bundle invariati. La strategia `StaleWhileRevalidate` intercetta esclusivamente asset statici con estensione nota dello stesso dominio (`STATIC_ASSET_REGEX`) ignorando route SPA e risposte redirezionate, con guardia `Cache.prototype.put` contro interruzioni di rete.

### 3.3. Tema Dinamico e Accessibilità
- **Modalità Dark / Light:** implementata in `src/lib/theme.js` tramite attributo `data-theme` su `<html>` e proprietà CSS `color-scheme`. Supporta rilevamento delle preferenze di sistema (`prefers-color-scheme`) e memorizzazione in `localStorage`.
- **Scalatore Dimensioni Testo Tabelle (`tableFontScale`):** permette di scalare dinamicamente le tabelle orario da `0.7x` a `1.4x` (default `1.0x`) con step di `0.1`, pilotando la variabile CSS `--table-font-scale`.
- **View Transitions API:** transizioni di pagina fluide native supportate tramite hook `onNavigate` in `+layout.svelte`.

---

## 4. Struttura del Repository

```
lscway/
├── .env.development            # Configurazione variabili per sviluppo locale
├── .env.example                # Modello di variabili d'ambiente
├── .env.local                  # Override variabili d'ambiente locali
├── .env.production             # Configurazione variabili per build di produzione
├── package.json                # Dipendenze e script npm
├── svelte.config.js            # Configurazione SvelteKit (base path, adapter-static)
├── vite.config.js              # Configurazione Vite (server port 1987)
├── SPECS.md                    # Specifiche tecniche per agenti AI (questo file)
├── README.md                   # Breve introduzione per sviluppatori umani
│
├── static/                     # Risorse statiche servite direttamente
│   ├── .htaccess               # Direttive Apache per routing SPA, trailing slash sicuro e cache control
│   ├── htaccess                # Mirror sincronizzato di .htaccess per ambienti di deploy alternativi
│   ├── app.css                 # Design System, reset moderno, variabili CSS e stili globali
│   ├── favicon.png             # Favicon applicazione
│   ├── icon-192.png            # Icona PWA 192x192
│   ├── icon-512.png            # Icona PWA 512x512
│   ├── logo-blue.webp          # Logo ufficiale WAY Cortese
│   ├── manifest.json           # Manifest PWA (display standalone, shortcuts, screenshots)
│   ├── qr.webp                 # Immagine QR code per condivisione (WebP)
│   ├── service-worker.js       # Service worker PWA (Workbox, caching e background check)
│   └── eastereggs/             # Immagini di stato ed Easter Eggs
│       ├── 500.webp            # Panda di errore 500
│       ├── saturday.webp       # Illustrazione sabato
│       ├── sunday.webp         # Illustrazione domenica
│       └── xmas1/2/3.webp      # Illustrazioni periodo natalizio
│
└── src/
    ├── app.html                # Template HTML base, early preload script, splash screen
    ├── error.html              # Fallback statico per errori fatali
    ├── hooks.js                # SvelteKit client hooks e log suppressor
    │
    ├── icons/                  # Componenti Svelte icone SVG scalabili
    │   ├── BellIcon.svelte / BellOffIcon.svelte
    │   ├── BookingIcon.svelte
    │   ├── CalendarEditIcon.svelte # Icona orologio per Orario Interno (Material Symbols schedule)
    │   ├── HomeIcon.svelte
    │   ├── LinkIcon.svelte         # Icona catena diagonale per Link Rapidi (Material Symbols link 45°)
    │   ├── LoginIcon.svelte / LogoutIcon.svelte
    │   ├── MoonIcon.svelte / SunIcon.svelte
    │   ├── ReloadIcon.svelte
    │   ├── ShareIcon.svelte
    │   ├── SocialIcon.svelte
    │   ├── SwapIcon.svelte
    │   └── WifiIcon.svelte
    │
    ├── lib/                    # Librerie e moduli logici condivisi
    │   ├── data.js             # Fetch orario, cache localStorage, JWT Google auth
    │   ├── dateutils.js        # Ore lezioni, calcolo ora corrente, giorni, store orologio
    │   ├── hotspot.js          # Tabella statica SSID / password hotspot LIM per aula
    │   ├── internalTimetable.js # Client API orario interno, sessione e sottomaterie
    │   ├── notifications.js    # Richiesta permessi, trigger notifiche, sync con SW
    │   ├── quotes.js           # Collezione citazioni/aforismi scolastici e selettore random
    │   ├── stores.js           # Svelte stores globali reattivi
    │   ├── theme.js            # Gestore tema chiaro/scuro e preferenze utente
    │   ├── utils.js            # Preferenze utente (localStorage), validazione email, ordinamento
    │   ├── version.js          # Costante versione SemVer unificata dell'app (APP_VERSION)
    │   └── images/icons/       # Vettori SVG locali (es. offline-icon-dark/light)
    │
    └── routes/                 # Pagine e componenti visuali dell'app
        ├── +layout.js          # Disabilita SSR, abilita caricamento dati iniziale
        ├── +layout.svelte      # Layout radice: Header, Footer, Menu drawer, Splash
        ├── +page.svelte        # Vista principale: Orario per CLASSE
        ├── +error.svelte       # Pagina errore generica (404 o fallback 500)
        ├── Error500.svelte     # Componente errore 500 con easter egg Panda offline e citazione
        ├── EasterEggQuote.svelte # Box citazione/aforisma o curiosità casuale sotto gli easter egg
        ├── Header.svelte       # Header superiore: hamburger, brand, orologio, install PWA
        ├── HeaderMenuPanel.svelte # Drawer laterale con swipe-to-close, impostazioni, font scale
        ├── Footer.svelte       # Piè di pagina con collegamenti e crediti
        ├── Tabs.svelte         # Barra di navigazione a pillole (Classe / Docente / Aula / Sostituzioni)
        ├── ItemSelect.svelte   # Selettore ricercabile responsivo con gestione tastiera mobile
        ├── PWAButton.svelte    # Pulsante installazione PWA (evento beforeinstallprompt)
        ├── TimeTable.svelte    # Tabella giornaliera (orario odierno)
        ├── TimeTableRow.svelte # Singola riga orario con evidenziazione "Ora attuale" e pillole
        ├── FullTimeTable.svelte       # Matrice orario settimanale (LUN - VEN)
        ├── FullTimeTableRow.svelte   # Riga della matrice orario settimanale
        ├── FullTimeTableSwitch.svelte # Toggle switch Giornaliero / Settimanale
        │
        ├── aula/               # Pagina consultazione orario per AULA
        │   └── +page.svelte
        ├── docente/            # Pagina consultazione orario per DOCENTE
        │   └── +page.svelte
        ├── orario-interno/     # Pagina consultazione e MODIFICA SOTTOMATERIE ORARIO INTERNO (docenti abilitati)
        │   └── +page.svelte
        ├── sostituzioni/       # Pagina bacheca ore di SOSTITUZIONE (riservata docenti)
        │   └── +page.svelte
        ├── hotspot/            # Pagina ricerca password hotspot Wi-Fi LIM per aula
        │   └── +page.svelte
        ├── prenotazioni/       # Pagina moduli di prenotazione (Sportello Psicologico e Portatili docenti)
        │   └── +page.svelte
        ├── link/               # Pagina link rapidi e risorse esterne dell'istituto
        │   └── +page.svelte
        ├── qr/                 # Pagina codice QR e condivisione applicazione
        │   └── +page.svelte
        ├── social/             # Pagina collegamenti ai canali social ufficiali
        │   └── +page.svelte
        ├── signin/             # Pagina autenticazione Google per docenti
        │   └── +page.svelte
        ├── offline/            # Pagina di fallback per mancanza di connessione
        │   └── +page.svelte
        └── 500/                # Route dedicata per test o visualizzazione errore server
            └── +page.svelte
```

---

## 5. Modello Dati e Integrazioni API

### 5.1. API Orario Principale
- **Endpoint:** `GET https://www.liceoscientificocortese.edu.it/app/orario/api/v1/public/orario` (configurabile tramite `VITE_API_URL`)
- **Risposta JSON v1 attesa:**
  ```json
  {
    "data": "2026-10-15",
    "giorno": 4,
    "timetable": {
      "id": "tt_efdd39a4529440acfea67b3ea2f788aa",
      "nome": "Orario Definitivo",
      "dataInizioValidita": "2026-09-15",
      "dataFineValidita": "2027-06-10",
      "dataPubblicazione": "2026-09-14"
    },
    "dadaAreas": [
      { "id": "dada_stem_in_action", "nome": "STEM IN ACTION", "colore": "#0284C7" }
    ],
    "rooms": [
      {
        "id": "A101",
        "codice": "A101",
        "nome": "A101",
        "sede": "Sede Centrale",
        "piano": 1,
        "capienza": 21,
        "colore": "#0284C7",
        "dadaAreaId": "dada_stem_in_action"
      }
    ],
    "teachers": [
      {
        "id": "ADINOLFIA",
        "nome": "ANTONIO",
        "cognome": "ADINOLFI",
        "shortName": "ADINOLFI A.",
        "teacherFullName": "ANTONIO ADINOLFI",
        "email": "antonioadinolfi@lscortese.com"
      }
    ],
    "classes": [
      { "id": "1A", "nome": "1A", "anno": 1, "sezione": "A", "indirizzoId": null }
    ],
    "subjects": [
      { "id": "SCIENZE", "codice": "SCIE", "nome": "SCIENZE", "shortName": null, "colore": "#DCE775" },
      { "id": "MAT_FIS", "codice": "MAT_", "nome": "MAT_FIS", "shortName": "MATFIS", "colore": "#FF6F61" }
    ],
    "lessons": [
      {
        "id": "les_...",
        "timetableId": "tt_...",
        "giorno": 1,
        "timeSlotId": "slot_1_1",
        "classId": "3F",
        "subjectId": "SCIENZE",
        "teacherId": "ADINOLFIB",
        "roomId": "B202",
        "isSostegno": false,
        "isPotenziamento": false,
        "isRicevimento": false,
        "isSubstitution": false
      }
    ]
  }
  ```

#### Regole di Normalizzazione (`src/lib/data.js` -> `normalizeTimetableData`):
1. **Supporto duale v1 / v0 (Retrocompatibilità):** il parser supporta sia il payload relazionale completo v1 (`lessons`, `teachers`, `classes`, `rooms`, `subjects`) sia il payload legacy v0 (`classi`, `docenti`, `aule`, `data`).
2. **Mappatura v1 verso formato interno:**
   - `giorno` (1..5) convertito nei giorni testuali `["LUN", "MAR", "MER", "GIO", "VEN"]`.
   - `timeSlotId` (`slot_{giorno}_{oraIndex}`) mappato nelle 8 fasce orarie standard da `08:00` a `14:25`.
   - `docente`: `${cognome} ${nome}` e `docente_abbr`: `shortName` privo di punto finale.
   - `aula`: nome/codice stanza (`roomId`).
   - `materia`: prioritariamente determinata da `subsubjectId` se valorizzato (`subsubjectId !== null`), altrimenti da `displaySubjectId` (o `subjectId` come fallback); risolta prioritariamente tramite `shortName`, in alternativa `codice` o `nome` della materia.
3. **Filtro classi:** le classi contenenti caratteri speciali come `.` o `*` vengono ripulite o escluse.
4. **Sostegno / Inclusione:** le materie `INC` o `MADISO` vengono poste in coda tramite la funzione di comparazione `inclusioneInFondo` (`src/lib/utils.js`).
5. **Potenziamento & Ricevimento:**
   - **Priorità Ricevimento su Potenziamento:** nell'API v1 OrarioLSC, le ore di ricevimento sono contrassegnate contemporaneamente con `isRicevimento: true` e `isPotenziamento: true` (oltre a `subjectId: 'sub_ricevimento'`). Il parser assegna priorità alla verifica di ricevimento per evitare che vengano erroneamente catalogate e mostrate come potenziamento (`POT`).
   - Materie `sub_ricevimento`, `RIC` o flag `isRicevimento: true` -> materia standardizzata in `RIC`, aula vuota, classe vuota.
   - Materie `sub_potenziamento`, `POT` o flag `isPotenziamento: true` -> materia standardizzata in `POT`, aula vuota, classe vuota.
6. **Sostituzioni e Supplenze:**
   - I campi `isSubstitution`, `tipologia` (`sostituto` o `sorveglianza`) e `originalTeacherId` dell'API v1 vengono normalizzati e propagati ad ogni record di lezione.
   - Viene risolto il nome del docente sostituito (`docenteOriginale` e `docenteOriginaleAbbr`) mappando `originalTeacherId` nell'anagrafica docenti.
   - **Indicizzazione duale O(1):** `buildTimetableIndexes` associa la lezione sia al docente supplente (`byTeacher[row.docente]`) sia al docente titolare assente (`byTeacher[row.docenteOriginale]`), permettendo a entrambi di consultare l'orario correttamente aggiornato.
   - **Visualizzazione UI:**
     - *Solo nella vista giornaliera:* le sostituzioni vengono mostrate unicamente nella vista giornaliera (`TimeTableRow.svelte`). Nella vista settimanale (`FullTimeTableRow.svelte`) non vengono mostrate le sostituzioni per preservare la leggibilità dell'orario settimanale base.
     - *Risoluzione a singola voce e sovrascrittura POT:* nella vista giornaliera, se nell'ora è presente una supplenza, la voce di supplenza prevale sull'ora di potenziamento (POT) o sulla lezione originaria del supplente, eliminando duplicazioni, trattini vuoti e divisori orari (`.entry-divider`).
     - *Colonna Materia nella pagina docente:* il campo materia mostra l'etichetta `"Sostituzione"` (o `"Sorveglianza"`) con badge ambrato (`.is-substitution`) e, direttamente sotto di essa, il nome del docente sostituito (`sost. Prof. ...`). La colonna Classe mostra unicamente il chip della classe.
     - *Pulizia badge:* il tag ridondante `"SUPPLENZA"` è rimosso da tutte le viste; nella vista classe il docente mostra il supplente con icona di scambio `SwapIcon` e indicazione del titolare.

### 5.2. Autenticazione e Sessione Condivisa con OrarioLSC (`src/lib/auth.js`)
L'applicazione condivide la medesima origine (protocollo, dominio e porta) con l'applicativo principale OrarioLSC e ne integra l'autenticazione tramite cookie di sessione HttpOnly (`orariolsc_session`).
- **Invarianti di Sicurezza e Sessione:**
  - Base API: `/app/orario/api/v1`.
  - La sessione è gestita interamente lato server tramite cookie HttpOnly inviato in automatico dal browser (`credentials: 'same-origin'`).
  - È tassativamente vietato leggere il cookie, salvarlo in `localStorage` o passare parametri identificativi (email o teacherId) nel corpo o nella query delle richieste autenticate.
- **1. Verifica dello stato di sessione all'avvio (`checkSession`):**
  - All'avvio dell'applicazione (in `+layout.svelte` e in `signin/+page.svelte`), viene invocato `GET /app/orario/api/v1/auth/session` con `credentials: 'same-origin'` e `cache: 'no-store'`.
  - **HTTP 200:** utente autenticato. Il JSON restituisce `{ user: { displayName, email, role, ... } }`. Aggiorna gli store reattivi `currentUser`, `userEmail` e `authStatus = 'authenticated'`. Se la sessione è già attiva, non viene ripresentato il login Google.
  - **HTTP 401:** utente non autenticato. L'interfaccia imposta `authStatus = 'unauthenticated'`, ripulisce i dati personali e presenta il pulsante "Accedi con Google".
  - **HTTP 403:** account non autorizzato (`authStatus = 'forbidden'`, messaggio d'errore dedicato).
  - **Errori di rete o HTTP 5xx:** l'applicazione imposta `authStatus = 'error'` mostrando un messaggio di errore temporaneo, **senza interpretare l'anomalia come un logout**.
- **2. Login con Google (`loginWithGoogle`):**
  - Utilizza Google Identity Services (GIS) configurato con il Client ID condiviso.
  - Al termine dell'autenticazione Google, invia l'ID token (`credential`) al backend:
    ```javascript
    POST /app/orario/api/v1/auth/google
    body: JSON.stringify({ credential })
    ```
  - Non vengono mai inviati access token al posto dell'ID token e la credenziale Google non viene mantenuta dopo lo scambio.
  - **HTTP 200:** il backend imposta il cookie di sessione e restituisce `{ user: ... }`. Aggiorna la UI con nome visualizzato ed email.
  - **HTTP 401 / 403:** segnala credenziale Google non valida o account non autorizzato.
- **3. Utilizzo della Sessione e Gestione 401 (`handleAuth401`):**
  - Tutte le richieste successive (`/me/substitutions`, `/me/notifications`, `/me/internal-timetable`) utilizzano sempre `credentials: 'same-origin'`.
  - Se un qualsiasi endpoint autenticato restituisce `HTTP 401`, l'applicazione invoca `handleAuth401()`, elimina immediatamente dalla memoria locale tutti i dati personali e riporta l'interfaccia allo stato non autenticato ("Accedi con Google").
- **4. Logout (`logout`):**
  - Richiesta: `DELETE /app/orario/api/v1/auth/session` con `credentials: 'same-origin'`.
  - **HTTP 204:** conferma di avvenuta revoca della sessione e cancellazione del cookie.
  - A seguito del successo: rimozione di profilo e dati personali dalla memoria (`currentUser`, `userEmail`, `canEditInternalTimetable`), stop del polling notifiche, ripristino di "Accedi con Google" e invocazione di `google.accounts.id.disableAutoSelect()` per evitare auto-login immediati.
  - Se la richiesta di logout fallisce (errore rete o HTTP 5xx): il logout **NON** viene considerato riuscito; l'errore viene mostrato nel drawer e l'utente può riprovare.

### 5.3. API Sostituzioni Personali Docenti (`src/lib/personalSubstitutions.js`)
L'interfaccia personale del docente consente la consultazione esclusiva delle proprie sostituzioni pubblicate, il monitoraggio delle notifiche senza presa visione e la registrazione esplicita della presa visione.
- **Autenticazione e Isolamento:**
  - Base path: `/app/orario/api/v1` (Same-Domain con credenziali `same-origin` o `include`).
  - Identificazione automatica del docente tramite cookie di sessione HTTP (`orariolsc_session`, acquisito tramite `/auth/google` o sessione Google). Nessun parametro email o ID docente passato in query o body.
- **Endpoint API v1:**
  - `GET /app/orario/api/v1/me/substitutions`: restituisce `{ teacherName, teacherEmail, substitutions: [...] }` con l'elenco esclusivo delle sostituzioni pubblicate assegnate al docente autenticato. Ogni sostituzione include: `id`, `data`, `giorno`, `ora`, `timeSlotId`, `tipologia`, `classe` (`{ id, nome }`), `materia` (`{ id, nome, abbreviazione }`), `aula` (`{ id, nome }`), `docenteAssente` (`{ id, nome, shortName }`), `docenteSostituto`, `noteDocenti`, `noteStudenti`, `stato`, `pubblicataIl` e `presaVisione` (`{ stato, data }`).
  - `GET /app/orario/api/v1/me/notifications`: restituisce `{ items: [...], unreadCount }` con tutte le sostituzioni personali pubblicate (anche già lette) e `unreadCount` indicante il numero di elementi privi di presa visione (`presaVisione.data === null`).
  - `POST /app/orario/api/v1/me/substitutions/{id}/acknowledgment`: invia payload JSON vuoto `{}` e riceve `{ acknowledged: true }`. Operazione idempotente che registra o preserva timestamp e metadati di conferma presa visione senza alterare conferme pregresse.
- **Gestione Errori:**
  - `401`: sessione scaduta o assente (invito al re-login).
  - `403`: nessun docente attivo univocamente associato all'email di sessione.
  - `404`: sostituzione inesistente, di altro docente o non più pubblicata.
  - `422`: payload non valido (corpo non vuoto).
- **Ciclo di Vita, Polling e Presa Visione UI:**
  - Polling a 60 secondi con guardia di concorrenza per evitare richieste sovrapposte.
  - Interruzione automatica del polling e pulizia immediata dei dati e degli store reattivi al logout o allo smontaggio dei componenti.
  - Nessuna registrazione automatica all'apertura della pagina: richiesta azione esplicita con pulsante "Conferma presa visione".
  - Protezione anti-doppio invio con disabilitazione contestuale e stato "Registrazione in corso...".
  - Badge accessibile con contatore notifiche non lette visibile nella pagina delle sostituzioni, sulla tab di navigazione `Tabs.svelte` e nel drawer `HeaderMenuPanel.svelte`.
  - **Struttura della Pagina in Due Sezioni:**
    - L'interfaccia organizza le sostituzioni personali in 2 sezioni visive distinte:
      1. **Da confermare (`pendingSubstitutions`):** elenca le ore assegnate in attesa di presa visione, ciascuna con l'azione esplicita "Conferma presa visione".
      2. **Confermate (`confirmedSubstitutions`):** elenca le ore già visionate, con badge "Confermata", stato "Presa visione registrata" e timestamp di registrazione.
    - Se una delle due sezioni è vuota, presenta un messaggio dedicato (es. "Nessuna sostituzione da confermare"). Se non vi è alcuna sostituzione in assoluto, mostra lo stato vuoto globale.
  - **Dettagli Card e Posizione della Classe:** la classe è posizionata all'interno della sezione centrale dei dettagli (`.sub-details`) insieme a Materia, Aula, Docente sostituito, Tipologia e Note, mentre l'intestazione della card evidenzia orario (`slot-hour`), badge data e badge di stato.
  - **Ordinamento Cronologico Decrescente (dalla più recente alla più vecchia):**
    Tutte le sostituzioni personali pubblicate (sia nella sezione *Da confermare* sia nella sezione *Confermate*, oltre che negli store di polling e nei payload restituiti da `fetchPersonalSubstitutions`) vengono presentate in ordine cronologico decrescente dalla più recente alla più vecchia. L'algoritmo di ordinamento confronta in via primaria la data dell'evento (`data`), in via secondaria l'orario o la fascia oraria del giorno (`ora` / `timeSlotId`), e in caso di parità la data di pubblicazione (`pubblicataIl`) e l'identificativo (`id`).
  - **Dismissione Completa Legacy API:** rimossa qualsiasi invocazione e polling verso la vecchia API `docenti_sostituzioni_api.php`. Le notifiche desktop e la sincronizzazione di background del Service Worker operano esclusivamente tramite la nuova API `/app/orario/api/v1/me/notifications` con cookie di sessione.

### 5.4. Notifiche Web Push VAPID Docenti (`src/lib/pushNotifications.js` & `static/service-worker.js`)
L'applicazione integra le notifiche Web Push standard basate su chiavi VAPID fornite dal backend OrarioLSC, permettendo la consegna immediata degli avvisi di sostituzione anche quando l'applicazione o il browser sono completamente chiusi o in background.
- **Contratto API OrarioLSC (Base: `/app/orario/api/v1`, Same-Origin con cookie `orariolsc_session`):**
  1. `GET /app/orario/api/v1/me/push-config`: restituisce `{ configured: boolean, publicKey: string, subscribed?: boolean }`. Fornisce la chiave VAPID pubblica del server per la sottoscrizione.
  2. `POST /app/orario/api/v1/me/push-subscription`: registra la sottoscrizione del dispositivo inviando il payload di `PushSubscription.toJSON()` (`{ endpoint, expirationTime, keys: { p256dh, auth } }`). Il backend associa la sottoscrizione al docente autenticato tramite la sessione HTTP e l'email; nessun parametro identità viene inviato nel corpo o nella query.
  3. `DELETE /app/orario/api/v1/me/push-subscription`: rimuove la sottoscrizione del dispositivo inviando `{ endpoint: string }`.
  4. `GET /app/orario/api/v1/me/push-substitutions`: restituisce l'elenco aggiornato delle sostituzioni pubblicate del docente autenticato.
- **Ciclo di Attivazione, Disattivazione e Tolleranza ai Guasti:**
  - *Attivazione esplicita:* `Notification.requestPermission()` viene invocata esclusivamente a fronte di un'interazione utente diretta (click su "Attiva notifiche su questo dispositivo").
  - *Conversione Chiave VAPID:* la chiave pubblica Base64URL ricevuta da `/me/push-config` viene convertita in `Uint8Array` (`urlBase64ToUint8Array`) per `pushManager.subscribe({ userVisibleOnly: true, applicationServerKey })`.
  - *Rilevamento e Migrazione Chiave:* se nel browser esiste già una sottoscrizione con chiave VAPID non corrispondente, essa viene revocata (`unsubscribe()`) e ricreata con la nuova chiave.
  - *Registrazione Atomica con Rollback:* se la registrazione sul server (`POST /me/push-subscription`) fallisce, l'app annulla solo la sottoscrizione creata dal tentativo corrente e conserva quelle preesistenti, evitando di presentare falsamente il servizio come attivo.
  - *Disattivazione Ordinata:* invia prima la cancellazione al backend (`DELETE /me/push-subscription`) e poi esegue `unsubscribe()` sul browser, gestendo con tolleranza il caso in cui la sottoscrizione locale sia già decaduta. La conferma richiede il completamento dei due passaggi. In caso di errore indica il passaggio incompleto e permette di riprovare anche dopo la riapertura.
  - *Dispositivi Multipli e Logout:* ogni dispositivo mantiene un proprio endpoint univoco; al logout o alla scadenza sessione (`401`), lo stato locale viene azzerato tramite `handleLogoutPushCleanup()`.
- **Integrazione Service Worker (`static/service-worker.js`):**
  - *Evento `push`:* decodifica il payload JSON `{ title, body, tag }` o applica fallback generici sicuri ("OrarioLSC · Sostituzioni"). Mostra la notifica visibile di sistema (`self.registration.showNotification`) senza esporre dati personali indebiti sulla lockscreen e senza salvare risposte API autenticate in cache.
  - *Evento `notificationclick`:* chiude la notifica, porta in primo piano una finestra già aperta della PWA o ne apre una nuova navigando rigorosamente verso la destinazione controllata interna `/sostituzioni`. Non apre mai URL esterni o arbitrari provenienti dal payload push.
  - *Nessuna Presa Visione Automatica:* la ricezione o il click della notifica non registra la presa visione; la conferma rimane un'azione esplicita del docente.
- **Interfaccia Utente (`PushNotificationsSection.svelte` in `/sostituzioni`):**
  - Integrata come collapsible all'interno della card superiore `teacher-header-card` ("Sostituzioni Personali"), normalmente chiusa per ottimizzare lo spazio verticale su mobile e mantenere le sostituzioni "above the fold".
  - **Barra riassuntiva sempre visibile:** presenta l'icona campana, il titolo "Notifiche Web Push", tre indicatori cromatici semantici per ciascuno dei 3 requisiti (Browser supportato, Permesso concesso, Dispositivo con endpoint locale già registrato, chiave VAPID corrente e sottoscrizione confermata per la sessione) e un badge con il conteggio sintetico (`3/3 Attive`, `X/3 Incompleto` o `X/3 Bloccato`), oltre alla freccia chevron espandibile.
  - **Pannello dettagliato espandibile:** al click/tap, mostra lo stato analitico dei 3 requisiti in tessere distinte, distingue esplicitamente il permesso accordato dal dispositivo non registrato, include i pulsanti di attivazione/disattivazione e sincronizzazione con feedback visivo e banner di stato, e le istruzioni dettagliate per iPhone/iPad (iOS/iPadOS 16.4+).
  - Preserva la destinazione di ritorno dopo il login: i link di accesso verso `/signin` includono `?redirect={encodeURIComponent(destination)}`, consentendo all'utente che clicca una notifica da sloggato di effettuare il login e tornare istantaneamente alle proprie sostituzioni.

### 5.5. Hotspot LIM Aule (`src/lib/hotspot.js`)
- Mappa statica `chiave_aula: password`.
- Gestisce aule singole (es. `"A101": "89287577"`) e aule con più punti d'accesso (es. `"B105_1"`, `"B105_2"`, `"B105_3"`).
- Include l'hotspot generale docenti: `"NINOCORTESE": "N1n0$d0cent1"`.

### 5.6. API Orario Interno e Sottomaterie (`src/lib/internalTimetable.js`)
L'orario interno permette ai docenti abilitati di specificare per ciascuna ora di lezione la specifica **sottomateria** svolta (`subsubjectId`), lasciando invariata la disciplina principale dell'orario d'istituto (`subjectId`).
- **Condivisione Sessione e Cookie:**
  - Prefisso API: `/app/orario/api/v1` (Same-Domain con credenziali `same-origin` o `include`).
  - Cookie HTTP: `orariolsc_session` (SameSite=Lax, Path=/).
  - Inizializzazione sessione Google: `POST /app/orario/api/v1/auth/google` con `{ credential: "<GOOGLE_ID_TOKEN>" }`.
  - Verifica sessione: `GET /app/orario/api/v1/auth/session` (restituisce 401 se assente o scaduta).
- **Lettura Orario Interno Docente:**
  - `GET /app/orario/api/v1/me/internal-timetable`: restituisce le lezioni personali della versione pubblicata (`lessons`), l'elenco materie con `admitsSubsubjects` e `subsubjectIds` (`subjects`), le classi (`classes`) e le fasce orarie (`timeSlots`).
- **Assegnazione o Rimozione Sottomateria:**
  - `PUT /app/orario/api/v1/me/internal-timetable/{lessonId}` con body:
    ```json
    { "subsubjectId": "FIS", "revision": 3 }
    ```
    *(Per rimuovere la sottomateria e ripristinare la materia principale, inviare `"subsubjectId": null`).*
  - Risposta `200 OK`: `{ item: { id, revision, subsubjectId } }`.
- **Concorrenza Ottimistica (HTTP 409):**
  - Se la `revision` locale è disallineata rispetto al server, risponde con `409 Conflict` e payload contenente `current: { id, revision, subsubjectId }`. Il client sincronizza automaticamente la lezione locale aggiornando la revisione senza perdita di coerenza.
- **Visualizzazione nelle Tabelle Orario Giornaliero e Settimanale (`TimeTableRow.svelte` e `FullTimeTableRow.svelte`):**
  - Per ciascuna ora di lezione, se il campo `subsubjectId` è valorizzato (diverso da `null`), le tabelle orario giornaliero e settimanale mostrano la sottomateria al posto di `displaySubjectId` (o `subjectId`).
  - Se `subsubjectId` è `null`, viene mantenuto `displaySubjectId` (o `subjectId` come fallback naturale).

---

## 6. Svelte Stores e Gestione dello Stato Globale

Gli store globali sono definiti in `src/lib/stores.js`, `src/lib/dateutils.js` e `src/lib/theme.js`:

| Store | Tipo | Persistenza | Descrizione |
|---|---|---|---|
| `timetableData` | `writable(null)` | Cache memory + `localStorage` | Dati completi dell'orario scolastico normalizzato |
| `currentUser` | `writable(object\|null)` | In-memory (da `/auth/session`) | Profilo utente autenticato (`displayName`, `email`, `role`) |
| `authStatus` | `writable('loading'\|'authenticated'\|'unauthenticated'\|'forbidden'\|'error')` | In-memory | Stato di autenticazione sessione backend |
| `authError` | `writable(string\|null)` | In-memory | Eventuale messaggio d'errore di autenticazione o autorizzazione |
| `userEmail` | `writable(string\|null)` | `localStorage('userEmail')` | Email Google dell'utente loggato (`@lscortese.com`) |
| `isTeacher` | `writable(boolean)` | Derivato da `userEmail` | `true` se il prefisso dell'email non contiene `.` (es. `cognome@...`), `false` se studente (`nome.cognome@...`) |
| `isLoading` | `writable(boolean)` | In-memory | Mostra lo splash screen o spinner di ricaricamento |
| `isMenuOpen` | `writable(boolean)` | In-memory | Controlla l'apertura del drawer laterale (`HeaderMenuPanel.svelte`) |
| `notificationsEnabled`| `writable(boolean)` | `localStorage('notifications_enabled')` | Preferenza utente per le notifiche push |
| `notificationPermission` | `writable(boolean)` | In-memory (allineato con browser) | Stato permessi notifiche browser (`granted`) |
| `tableFontScale` | `writable(number)` | `localStorage('table_font_scale')` | Fattore di scala font tabelle (0.7 - 1.4). Aggiorna `--table-font-scale` nel DOM |
| `clockStore` | `readable(object)` | In-memory (timer ogni 15s) | Fornisce `{ day, hourNum, schoolHour, isChristmas }` |
| `theme` | `writable('light'\|'dark')` | DOM `data-theme` | Tema effettivo visualizzato |
| `themePreference` | `writable('system'\|'light'\|'dark')`| `localStorage('theme')` | Preferenza tema scelta dall'utente |
| `canEditInternalTimetable` | `writable(boolean)` | `localStorage('lscway_can_edit_internal_timetable')` | Abilitazione visualizzazione e accesso a Orario Interno (docenti con materie che ammettono sottomaterie) |

---

## 7. Logica di Business e Dominio Scolastico

### 7.1. Scansione Oraria delle Lezioni
Definita in `src/lib/dateutils.js`:
- **Giorni di lezione:** `["LUN", "MAR", "MER", "GIO", "VEN"]`
- **Fasce orarie di inizio (8 ore totali):**
  1. `08:00` (1ª ora)
  2. `08:55` (2ª ora)
  3. `09:50` (3ª ora)
  4. `10:45` (4ª ora)
  5. `11:40` (5ª ora)
  6. `12:35` (6ª ora)
  7. `13:30` (7ª ora)
  8. `14:25` (8ª ora / uscita)
- **Calcolo ora corrente (`getHourNum()`):** calcola i minuti trascorsi dalla mezzanotte e determina l'indice dell'ora attuale (1-based: `1..8`). Se fuori fascia oraria o nel weekend, restituisce `0` ("Fuori orario").

### 7.2. Condizioni Speciali ed Easter Eggs
- **Sabato e Domenica:** le tabelle orario giornaliere mostrano illustrazioni a tema weekend (`saturday.webp`, `sunday.webp`).
- **Periodo Natalizio (`isChristmasPeriod()`):** dal 23 Dicembre al 6 Gennaio vengono visualizzate animazioni natalizie (`xmas1.webp`, `xmas2.webp`, `xmas3.webp`).
- **Errore 500 / Crash Rete (`Error500.svelte`):** include una speciale illustrazione del panda (`500.webp`) precaricata con bassa priorità e recuperata anche direttamente da Cache Storage in modalità offline.
- **Citazioni, Aforismi e Curiosità Casuali (`EasterEggQuote.svelte` & `src/lib/quotes.js`):** tutte le viste con easter egg (Sabato, Domenica, periodo natalizio in `TimeTable.svelte` e pagina errore `Error500.svelte`) sono accompagnate in basso da una citazione, aforisma (con qualifica/mestiere dell'autore) o curiosità (con titolo `"Lo sapevi?"`) scelta casualmente dalla collezione predefinita (`quotes`), curata per il contesto scolastico liceale con fonti occidentali, orientali e arabo-islamiche (`Sapere e Cultura`, `Riposo e Tempo Libero`, `Nino Cortese`, `Storia di Maddaloni`, `Storia della Scienza`, `Storia dell'Informatica`, `Storia della Matematica`). In calce al riquadro sono presenti tre pulsanti sempre distinti: un primo pulsante fisso che estrae un'altra voce della stessa categoria di quella mostrata e altri due pulsanti che propongono due categorie alternative scelte casualmente (`getRandomOtherCategories()`).

### 7.3. Riconoscimento Ruolo Utente
Il liceo adotta la convenzione di Google Workspace:
- Studenti: `nome.cognome@lscortese.com` (contiene il punto nel nome utente).
- Docenti: `cognome@lscortese.com` oppure identificativo senza punto.
- Lo store `isTeacher` calcola automaticamente:
  ```javascript
  const username = value ? value.split('@')[0] : null;
  isTeacher.set(username && !username.includes('.'));
  ```

---

## 8. Specifiche dei Componenti Chiave

### 8.1. `ItemSelect.svelte`
- Selettore con autocompletamento e ricerca elastica per Classi, Docenti e Aule.
- Nella vista Docente, il selettore mostra `teachers[].teacherFullName` quando disponibile e usa il valore esistente come etichetta di ripiego. La ricerca accetta sia il nome visualizzato sia il valore della selezione, che resta la chiave usata per orario, preferenze e link.
- **Supporto Mobile Avanzato:**
  - Quando lo schermo è < 640px, il menu si apre come un foglio a tutto schermo o anchored sheet.
  - Si collega alla `window.visualViewport` per ricalcolare l'altezza disponibile e posizionarsi sopra la tastiera virtuale degli smartphone, garantendo che tutti i risultati siano visibili e scrollabili.
  - Touch targets ampi (almeno 48px) per le opzioni.

### 8.2. `TimeTable.svelte` e `TimeTableRow.svelte`
- Renderizza la vista giornaliera per la classe, docente o aula selezionata.
- Evidenzia automaticamente la riga corrispondente all'ora di lezione corrente con il badge "Ora".
- Gestisce righe speciali: se un docente ha contemporaneamente più voci contrassegnate come Ricevimento o Potenziamento, la cella viene estesa (`colspan`) con etichette chiare.
- Link cliccabili tra entità: cliccando sull'aula si naviga su `/aula?q=...`; cliccando sul docente si naviga su `/docente?q=...`.

### 8.3. `FullTimeTable.svelte` e `FullTimeTableRow.svelte`
- Tabella a matrice settimanale completa (colonna ore fissa a sinistra, 5 colonne per i giorni LUN-VEN) con `table-layout: auto` così che le colonne si allarghino automaticamente in base al contenuto.
- Il nome del docente (`.teacher-label`) viene mostrato sempre per esteso su una singola riga senza troncamento con puntini (`text-overflow: ellipsis`), anche su viewport mobile.
- Header giorno corrente evidenziato con un indicatore ("today dot").
- Supporta scorrimento orizzontale fluido con ombreggiatura di scorrimento sui dispositivi mobili.

### 8.4. `HeaderMenuPanel.svelte` e Pagine `/prenotazioni` e `/link`
- Pannello di navigazione laterale drawer con supporto per swipe touch per la chiusura.
- Include controlli per:
  - **Navigazione:** accesso a tutte le sezioni interne: Home, Hotspot LIM (solo docenti), Sostituzioni (solo docenti), Link Rapidi `/link` (solo docenti), Login Docenti (se non autenticato come docente), Prenotazioni `/prenotazioni`, Canali Social `/social`, Condividi App `/qr`.
  - **Azioni:**
    - Toggle Notifiche.
    - Toggle Tema chiaro / scuro.
    - Regolatore dimensione caratteri tabella (con pulsanti `-` / `+`, slider e tasto reset).
    - Pulsante "Aggiorna dati" (`reload()` che pulisce Cache Storage, Service Worker e ricarica i dati freschi).
    - Accesso / Logout utente.
  - **Footer del Drawer (`.drawer-footer`):** visualizza il nome dell'istituto, l'anno scolastico (`A.S. 2026/27`) e in piccolo la versione SemVer corrente dell'applicazione (`v{APP_VERSION}`, importata da `src/lib/version.js`).
- **Pagina `/prenotazioni` (`src/routes/prenotazioni/+page.svelte`):** bacheca a card (sullo stile di `social/+page.svelte`, con pulsanti *Apri*, *Condividi* e *Copia link*) contenente:
  - *Sportello Psicologico* (`https://forms.gle/UPLBbEKaK56fpDaL6`): accessibile a tutti gli utenti (studenti, famiglie e docenti).
  - *Portatili in comodato d'uso* (`https://forms.gle/NzWrea6g8ZDpwCQ8A`): card visibile esclusivamente ai docenti autenticati (`$isTeacher === true`).
- **Pagina `/link` (`src/routes/link/+page.svelte`):** bacheca a card per le risorse esterne **riservata ai docenti autenticati** (`$isTeacher === true`, reindirizza alla home se non autenticato come docente; con apertura `target="_blank"`, *Condividi* e *Copia link*):
  - *Indirizzi gruppi mail scolastici* (`https://docs.google.com/spreadsheets/d/1CHoQed5cFo5ryTkfugP5-4K2jlOuV_RiNbSYj_wD6G4/edit?usp=sharing`)
  - *Moduli Web 2.0* (`https://forms.gle/UPLBbEKaK56fpDaL6`)
  - *ELS Cortese* (`https://www.liceoscientificocortese.edu.it/els/`)
  - *Invio Articoli e Locandine* (`https://www.liceoscientificocortese.edu.it/app/locandine/`): portale dove i docenti possono inviare articoli da pubblicare su sito e social della scuola e creare locandine.

### 8.5. Orario Interno e Modale Sottomaterie (`src/routes/orario-interno/+page.svelte`)
- **Regole di Visibilità e Accesso:**
  - Riservata esclusivamente ai docenti autenticati (`$isTeacher && $userEmail`) che possiedono almeno una materia con sottomaterie ammesse (`hasAdmitsSubsubjects(subjects) === true`).
  - La voce nel drawer appare dinamicamente se e solo se tali requisiti sono soddisfatti (pilotata dallo store `canEditInternalTimetable`).
  - Se un utente non loggato accede all'URL, visualizza una card di blocco con pulsante per il login Google.
  - Se la sessione di dominio (`orariolsc_session`) è scaduta (`401 Unauthorized`), mostra un banner esplicativo con link rapido per riconnettersi con Google.
- **Visualizzazione Orario Settimanale:**
  - Matrice completa Lunedì - Venerdì (8 ore) con layout compatto, colonna ore fissa, responsive e conforme a `--table-font-scale`.
  - Gli slot delle lezioni che ammettono sottomaterie sono evidenziati con bordo e badge interattivo `.editable-card` con indicatore di modifica.
  - Se la sottomateria è valorizzata, viene visualizzato il nome della sottomateria (in verde smeraldo) e tra parentesi la materia genitore; se non impostata, viene mostrata la materia principale con badge `"Non impostata"`.
- **Modale Accessibile di Assegnazione:**
  - Dialog modale con focus trap, tasto `Escape`, touch targets ≥ 48px e blocco scroll del body.
  - Elenco opzioni a schede radio:
    - *Materia principale:* reimposta `"subsubjectId": null` lasciando la disciplina aggregata dell'orario d'istituto.
    - *Sottomaterie:* per ciascuna sottomateria ammessa (`subsubjectIds`), permette la selezione specifica.
  - **Gestione Conflitti e Feedback:**
    - Feedback visivo con spinner durante il salvataggio per evitare doppi click.
    - Gestione automatica del codice `409 Conflict`: riallinea lo slot locale e la `revision` con i dati correnti del server, avvisando l'utente.
    - Notifica toast nativa di avvenuto salvataggio al completamento.

---

## 9. Linee Guida per Agenti AI e Regole di Modifica del Codice

Qualsiasi agente AI che opera su questa codebase **DEVE** rispettare rigorosamente le seguenti direttive:

1. **Rispettare il Base Path:**
   - Il progetto è configurato con `paths.base = '/app/way/tmp'`.
   - **MAI** inserire percorsi assoluti hardcoded come `/docente` o `/logo-blue.webp`.
   - Usare sempre `${base}/percorso` per i link interni e gli asset, oppure importare percorsi relativi corretti.

2. **Nessun Server-Side Rendering (SSR):**
   - L'applicazione viene generata come build statica client-only.
   - Non introdurre codice Node.js (come `fs`, `path`, server hooks con database) dentro `src/routes/` o `src/lib/`.
   - L'accesso a `window`, `document`, o `localStorage` deve essere sempre protetto da controlli `if (typeof window !== 'undefined')` o collocato all'interno di `onMount()`.

3. **Integrità del Service Worker, Caching e Versionamento SemVer Unificato:**
   - L'applicazione adotta un sistema di **Semantic Versioning (`MAJOR.MINOR.PATCH`)** unificato e gestito autonomamente dagli agenti AI secondo le regole di [`AGENTS.md`](file:///c:/Users/Luca/git/lscway/AGENTS.md) (`feat:` $\rightarrow$ `MINOR`, `fix:`/`perf:`/`refactor:` $\rightarrow$ `PATCH`).
   - La versione deve rimanere sempre identica e sincronizzata tra `package.json` (`"version": "X.Y.Z"`), `src/lib/version.js` (`APP_VERSION = 'X.Y.Z'`), `src/app.html` (`var APP_VERSION = 'X.Y.Z'`) e `static/service-worker.js` (`const CACHE_VERSION = "vX.Y.Z"`).
   - Non bloccare o rompere le strategie Workbox `CacheFirst` per i bundle immutabili (`/_app/immutable/`) e `StaleWhileRevalidate` per gli asset.

4. **Prestazioni e Bundle Size:**
   - Mantenere le dipendenze leggere. Il progetto non fa uso di framework CSS pesanti o librerie JS ridondanti.
   - Tutte le immagini devono preferire formati moderni come `.webp` o SVG vettoriali.
   - Il menu laterale `HeaderMenuPanel.svelte` è caricato in lazy loading per non impattare sul First Contentful Paint (FCP).

5. **Accessibilità e Responsive Design:**
   - Conservare gli attributi `aria-label`, `aria-selected`, `aria-expanded` e i ruoli semantici (`role="tablist"`, `role="tab"`).
   - Verificare sempre che il viewport mobile mantenga una leggibilità impeccabile sia a tema chiaro che scuro.
   - Preservare il supporto alla variabile CSS `--table-font-scale`.

6. **Preservare la Documentazione Esistente:**
   - Non eliminare commenti esistenti esplicativi a meno che non siano obsoleti a seguito di un refactoring richiesto.

---

## 10. Comandi Utili per lo Sviluppo

```bash
# Avviare il server di sviluppo locale (porta 1987 con host di rete esposto)
npm run dev

# Eseguire la build statica di produzione (output in build/)
npm run build

# Visualizzare in anteprima la build statica
npm run preview

# Esecuzione rapida unit test con Vitest
npm test
npm run test:unit

# Esecuzione unit test in modalità interattiva / watch
npm run test:unit:watch

# Esecuzione test End-to-End completi con Playwright
npm run test:e2e

# Esecuzione congiunta di tutta la suite (Unit + E2E)
npm run test:all
```

---

## 11. Suite di Test e Verifica di Qualità (Unit & E2E)

L'integrità del software e l'assenza di regressioni sono garantite da una doppia suite di test automatizzati:

### 11.1. Unit & Integration Testing (Vitest)
- **Configurazione:** `vitest.config.js` con ambiente `jsdom` e mock virtuali dei moduli runtime di SvelteKit (`$app/paths`, `$app/stores`, `$app/navigation`, `$app/environment` situati in `tests/mocks/app/`).
- **File di test (`tests/unit/`):**
  - `dateutils.test.js`: fasce orarie lezioni (8 ore), calcolo indice ora corrente, rilevamento giorni della settimana e periodo natalizio, store orologio.
  - `stores.test.js`: discriminazione docenti/studenti (`isTeacher`), persistenza email, clamping del fattore di scala font tabelle (`TABLE_FONT_SCALE_MIN/MAX`), stati menu e loading.
  - `data.test.js`: normalizzazione orario (pulizia caratteri `.` e `*`, normalizzazione materie speciali `POT`/`RIC`), decodifica Google JWT OAuth 2.0 e vincolo dominio scolastico `@lscortese.com`.
  - `utils.test.js`: persistenza preferenze in `localStorage` (docente, classe, aula), validatore booleano email scolastica, data odierna YYYY-MM-DD, ordinamento materie sostegno/inclusione in fondo.
  - `hotspot.test.js`: consistenza database credenziali Wi-Fi LIM per tutte le aule dei tre plessi A, B e C e hotspot docenti.
  - `notifications.test.js`: permessi Web Notifications, notifiche per sostituzioni del giorno con deduplicazione, messaggistica con il Service Worker.
  - `personalSubstitutions.test.js`: client API sostituzioni personali, ordinamento cronologico decrescente (più recente $\rightarrow$ più vecchia), gestione store e presa visione.
  - `quotes.test.js`: validazione integrità collezione citazioni scolastiche, estrazione casuale e prevenzione ripetizioni consecutive.
  - `theme.test.js`: transizione temi light/dark e persistenza DOM/`localStorage`.
  - `version.test.js`: validazione formato SemVer (`MAJOR.MINOR.PATCH`) e sincronizzazione unificata tra `src/lib/version.js`, `package.json`, `src/app.html` e `static/service-worker.js`.
  - `htaccess.test.js`: verifica direttive `.htaccess` (trailing slash sicuro, `DirectorySlash Off`, `RewriteOptions AllowNoSlash`, override HTTPS `Location` e fallback SPA `index.html`).

### 11.2. End-to-End Testing (Playwright)
- **Configurazione:** `playwright.config.js` con avvio automatico del web server di preview (`npm run preview -- --port 4173`), browser Chromium headless, risoluzione del base path `/app/way/tmp`.
- **Intercettazione e Mocking API (`tests/e2e/fixtures/helpers.js`):** le chiamate API remote verso `liceoscientificocortese.edu.it` vengono intercettate via RegExp e servite con dati deterministici (`mockData.js`), evitando dipendenze da reti esterne o downtime dei server della scuola.
- **Scenari E2E coperti (`tests/e2e/`):**
  - `home-timetable.spec.js`: caricamento home, brand, tab navigation, selettore classe con ricerca, tabella giornaliera, toggle e matrice orario settimanale completo.
  - `navigation-tabs.spec.js`: transizione fluida tra schede Classe, Docente e Aula con aggiornamento reattivo dei dati.
  - `header-menu.spec.js`: apertura/chiusura drawer menu, visibilità versione SemVer nel footer del drawer, cambio tema chiaro/scuro in tempo reale, variazione dimensione font tabella con controlli dedicati, visibilità sezioni *Prenotazioni* (Sportello Psicologico per tutti, Portatili riservato docenti) e *Link Rapidi*.
  - `hotspot.spec.js`: consultazione password Wi-Fi LIM aula e verifica operazione di copia.
  - `qr-social.spec.js`: rendering codice QR con link di condivisione e bacheca canali social ufficiali (Facebook, Instagram, TikTok, YouTube).
  - `sostituzioni.spec.js`: controllo accessi (avviso per utenti non autenticati) e visualizzazione schede sostituzione con badge orario e classe per docenti loggati.
  - `error-pages.spec.js`: fallback per modalità offline (`/offline`) e pagina errore 500 (`/500`) con illustrazione del panda.

### 11.3. Regola Operativa di Auto-Risoluzione dei Fallimenti
In ottemperanza ad `AGENTS.md`, qualsiasi agente AI o harness che rileva un fallimento nei test deve:
1. Arrestare qualsiasi operazione di commit o push.
2. Analizzare i log di errore (stack trace, assertion diff, contesti Playwright).
3. Diagnosticare la causa radice ed applicare autonomamente la correzione al codice o ai test.
4. Rieseguire i test fino ad ottenere il 100% di esito positivo (`exit code 0`).

