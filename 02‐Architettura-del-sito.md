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

Il sito è strutturato in sezioni principali (macroaree) organizzate secondo una gerarchia coerente. 

I menu sono configurabili da **Aspetto → Menu** nel backend WordPress.

---

## Tipi di contenuto personalizzati (CPT)

Oltre a **pagine** e **articoli**, il sito include **Custom Post Types** per la gestione dei contenuti specifici dei servizi IT:

| Tipo | Descrizione |
|--------|----------|
| **Gruppi di servizi** | Raccoglitore di elementi di tipo servizio (es. Account e autenticazione) |
| **Servizi** | La scheda del singolo servizio (es. Account istituzionale) |
| **Uffici** | La scheda descrittiva della singola struttura (correlata con persone e progetti) |
| **Persone** | La scheda persona |
| **Progetti** | La scheda dei progetti (correlata con uffici) |
| **Eventi** | La scheda eventi |
| **Notizie** | La scheda notizie |
| **Luoghi** | La scheda descrittiva dei luoghi |
| **Allegati** | gestione dei documenti (allegati o link) scaricabili per manualistica o documentazione |
| **Banner** | banner per la promozione di eventi/attività in home page |
| **Sponsor** | Link e logo di sponsor o istituzioni da visualizzare in home page |
| **Faq** | per la gestione delle domande frequenti |

Questi CPT sono visibili nel menu di sinistra del pannello di amministrazione e possono avere template personalizzati associati.

Alle pagine standard è stata aggiunta la possibilità di creare una relazione con altri oggetti (visualizzati dopo il contenuto come schede)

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
