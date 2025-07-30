# Architettura del sito

Questa sezione descrive la struttura tecnica e funzionale del sito ICT basato su WordPress, fornendo una panoramica degli elementi principali che lo compongono. Conoscere l’architettura del sito aiuta a comprendere come navigarlo, modificarlo e mantenerlo correttamente.

---

## Tema

Il sito utilizza un tema personalizzato basato sul modello di sito federato della Scuola Normale [(vai alla pagina del progetto)](https://github.com/ScuolaNormaleSuperiore/design-laboratori-wordpress-theme):

### Installazione del tema

#### Da file `.zip` (es. tema personalizzato)

1. Scarica il file `.zip` del tema dal [repository](https://github.com/ScuolaNormaleSuperiore/design-ictsite-wp-theme) (tasto code → download zip) 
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

| **Tipo di contenuto** | **Descrizione** |
|------------------------|------------------|
| **Gruppi di servizi**  | Contenitore di più servizi appartenenti a una stessa area tematica (es. *Account e autenticazione*). |
| **Servizi**            | Scheda descrittiva del singolo servizio (es. *Account istituzionale*), con contenuti e collegamenti utili. |
| **Uffici**             | Scheda della struttura organizzativa, correlata con persone e progetti. |
| **Persone**            | Scheda individuale associata a ruoli, strutture, progetti. |
| **Progetti**           | Scheda dei progetti attivi o conclusi, collegati agli uffici. |
| **Eventi**             | Scheda evento, con data, luogo e descrizione. |
| **Notizie**            | Scheda per la pubblicazione di aggiornamenti e comunicazioni. |
| **Luoghi**             | Scheda descrittiva di ambienti fisici (aule, laboratori, sedi, ecc.). |
| **Allegati**           | Gestione di documenti o link scaricabili (manuali, moduli, documentazione). |
| **Banner**             | Immagini promozionali per eventi o attività in evidenza nella home page. |
| **Sponsor**            | Logo e link a sponsor o enti partner da mostrare nella home page. |
| **FAQ**                | Gestione delle domande frequenti organizzate per categoria. |


Questi CPT sono visibili nel menu di sinistra del pannello di amministrazione e possono avere template personalizzati associati.

Alle pagine standard è stata aggiunta la possibilità di creare una relazione con altri oggetti (visualizzati dopo il contenuto come schede)

---

## Dipendenze e ambienti

- Il sito è ospitato su: `[hosting o server interno]`
- Versione di WordPress consigliata: `>= 6.x`
- Versione PHP consigliata: `>= 8.1`
- Database: MySQL o MariaDB

Eventuali ambienti di staging o test devono replicare fedelmente la configurazione del sito di produzione.

---

##  Integrazioni

Il sito è predisposto per l’integrazione con alcuni strumenti esterni, utili per la gestione della comunicazione e il monitoraggio del traffico web.

### ✉️ Integrazione con Brevo (Mailing list)

È possibile collegare il sito alla piattaforma **Brevo** (ex Sendinblue) per:
- Gestire l’iscrizione a newsletter direttamente dal sito
- Collegare moduli di contatto a liste specifiche
- Automatizzare flussi di email a partire da eventi sul sito

L'integrazione può essere configurata tramite API key e modulo dedicato.

###  Integrazione con Web Analytics Italia (WAI)

Il sito supporta l’uso di **Web Analytics Italia**, la piattaforma pubblica nazionale per il monitoraggio del traffico dei siti web della Pubblica Amministrazione.

L’integrazione consente:
- Raccolta anonimizzata dei dati di navigazione
- Conformità con le linee guida AGID
- Tracciamento accessi, pagine più visitate, origini del traffico

Il codice di tracciamento può essere inserito tramite l’area **Opzioni avanzate** nella configurazione del sito.

---


## Note finali

Eventuali personalizzazioni significative del sito (integrazione con altri sistemi, API, hook WordPress) sono documentate nella sezione [Personalizzazioni e sviluppo](./Sviluppo).

Per richieste o segnalazioni relative all’architettura tecnica del sito, contattare il referente tecnico ICT.
