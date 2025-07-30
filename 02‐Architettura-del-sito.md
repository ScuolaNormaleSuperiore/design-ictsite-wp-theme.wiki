# Architettura del sito

Questa sezione descrive la struttura tecnica e funzionale del sito ICT basato su WordPress, fornendo una panoramica degli elementi principali che lo compongono. Conoscere l’architettura del sito aiuta a comprendere come navigarlo, modificarlo e mantenerlo correttamente.

---

## Tema

Il sito utilizza un tema personalizzato basato sul modello di sito federato della Scuola Normale [Codice sorgente](https://github.com/ScuolaNormaleSuperiore/design-laboratori-wordpress-theme):

### Installazione del tema

#### Da file `.zip` (es. tema personalizzato)

1. Scarica il file `.zip` del tema dal repository (tasto code → download zip) 
2. Vai sulla dashboard di wordpress in  **Aspetto → Temi → Aggiungi nuovo → Carica tema**
3. Seleziona il file `.zip` dal tuo computer
4. Clicca su **Installa ora**, quindi **Attiva**

---

## Plugin principali installati

Il sito utilizza i seguenti plugin fondamentali (l’elenco è indicativo):

| Plugin | Funzione |
|--------|----------|
| **Advanced Custom Fields (ACF)** | Campi personalizzati per contenuti avanzati |
| **ACF OpenStreetMap Field** | Versione configurabile di OpenStreetMat per ACF |
| **Polylang** | Gestione del multilingua |

---

## Gerarchia delle pagine e struttura dei menu

Il sito è strutturato in sezioni principali (macroaree) organizzate secondo una gerarchia coerente. Esempio tipico:

indicare la struttura


I menu sono configurabili da **Aspetto → Menu** nel backend WordPress.

---

## Tipi di contenuto personalizzati (CPT)

Oltre a **pagine** e **articoli**, il sito può includere **Custom Post Types** per esigenze specifiche, ad esempio:

- `faq` → per domande frequenti
- `servizi` → schede servizio ICT
- `moduli` → documenti scaricabili

Questi CPT sono visibili nel menu di sinistra del pannello di amministrazione e possono avere template personalizzati associati.

---

## Template e componenti riutilizzabili

Il tema child include:

- **Template di pagina personalizzati** (es. "Pagina Servizio", "Pagina Contatto")
- **Block pattern o blocchi riutilizzabili** in Gutenberg, se previsti
- **Shortcode** per richiamare contenuti dinamici (es. lista news, moduli)

> La documentazione sui template è disponibile nella sezione "[Esempi e template](./Template)".

---

## Dipendenze e ambienti

- Il sito è ospitato su: `[hosting o server interno]`
- Versione di WordPress consigliata: `>= 6.x`
- Versione PHP consigliata: `>= 8.1`
- Database: MySQL o MariaDB

Eventuali ambienti di staging o test devono replicare fedelmente la configurazione del sito di produzione.

---

## Note finali

Eventuali personalizzazioni significative del sito (integrazione con altri sistemi, API, hook WordPress) sono documentate nella sezione [Personalizzazioni e sviluppo](./Sviluppo).

Per richieste o segnalazioni relative all’architettura tecnica del sito, contattare il referente tecnico ICT.
