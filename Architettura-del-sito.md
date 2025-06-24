# ⚙️ Architettura del sito

Questa sezione descrive la struttura tecnica e funzionale del sito ICT basato su WordPress, fornendo una panoramica degli elementi principali che lo compongono. Conoscere l’architettura del sito aiuta a comprendere come navigarlo, modificarlo e mantenerlo correttamente.

---

## 🔧 Tema e child theme

Il sito utilizza un tema personalizzato basato su:

- **Tema genitore**: `[nome-tema-base]` (es. Astra, GeneratePress, Kadence, ecc.)
- **Tema child**: `ict-child` (o nome equivalente), contenente personalizzazioni specifiche.

Le personalizzazioni CSS, JS e PHP sono tutte contenute nel tema child per garantire la compatibilità con gli aggiornamenti del tema principale.

> 🔒 **Nota:** Le modifiche ai file del tema child devono essere effettuate solo da personale tecnico autorizzato e versionate tramite Git.

---

## 🧩 Plugin principali installati

Il sito utilizza i seguenti plugin fondamentali (l’elenco è indicativo):

| Plugin | Funzione |
|--------|----------|
| **Advanced Custom Fields (ACF)** | Campi personalizzati per contenuti avanzati |
| **Yoast SEO** | Ottimizzazione per i motori di ricerca |
| **WPForms / Contact Form 7** | Gestione moduli di contatto |
| **Enable Media Replace** | Sostituzione file media esistenti |
| **User Role Editor** | Personalizzazione ruoli utente |
| **WP Super Cache / LiteSpeed Cache** | Ottimizzazione prestazioni |
| **Redirection** | Gestione redirect URL |
| **Limit Login Attempts Reloaded** | Sicurezza accessi |

> 🔎 Altri plugin possono essere installati per funzionalità specifiche, ad esempio mappa interattiva, gestione eventi, cookie banner, ecc.

---

## 🗂️ Gerarchia delle pagine e struttura dei menu

Il sito è strutturato in sezioni principali (macroaree) organizzate secondo una gerarchia coerente. Esempio tipico:

Home
├── Chi siamo
│ ├── Organizzazione
│ └── Contatti
├── Servizi
│ ├── Postazioni e uffici
│ ├── Rete e connettività
│ └── Software e licenze
├── Supporto
│ ├── FAQ
│ └── Richieste di assistenza
└── News e aggiornamenti


I menu sono configurabili da **Aspetto → Menu** nel backend WordPress.

---

## 📦 Tipi di contenuto personalizzati (CPT)

Oltre a **pagine** e **articoli**, il sito può includere **Custom Post Types** per esigenze specifiche, ad esempio:

- `faq` → per domande frequenti
- `servizi` → schede servizio ICT
- `moduli` → documenti scaricabili

Questi CPT sono visibili nel menu di sinistra del pannello di amministrazione e possono avere template personalizzati associati.

---

## 🔄 Template e componenti riutilizzabili

Il tema child include:

- **Template di pagina personalizzati** (es. "Pagina Servizio", "Pagina Contatto")
- **Block pattern o blocchi riutilizzabili** in Gutenberg, se previsti
- **Shortcode** per richiamare contenuti dinamici (es. lista news, moduli)

> 🧩 La documentazione sui template è disponibile nella sezione "[Esempi e template](./Template)".

---

## 🔁 Dipendenze e ambienti

- Il sito è ospitato su: `[hosting o server interno]`
- Versione di WordPress consigliata: `>= 6.x`
- Versione PHP consigliata: `>= 8.1`
- Database: MySQL o MariaDB

Eventuali ambienti di staging o test devono replicare fedelmente la configurazione del sito di produzione.

---

## 📄 Note finali

Eventuali personalizzazioni significative del sito (integrazione con altri sistemi, API, hook WordPress) sono documentate nella sezione [Personalizzazioni e sviluppo](./Sviluppo).

Per richieste o segnalazioni relative all’architettura tecnica del sito, contattare il referente tecnico ICT.
