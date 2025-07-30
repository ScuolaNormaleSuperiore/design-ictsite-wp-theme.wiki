# Gestione dei tipi di contenuto personalizzati 

Questa sezione descrive le operazioni necessarie per creare, modificare e organizzare i tipi di contenuti personalizzati sviluppati per il tema del sito ICT


## 4.1 Gruppi di servizi

I **gruppi di servizi** rappresentano i contenitori tematici degli contenuti di tipo **servizi** (es. “Applicativi e piattaforme”, “Accesso alla rete”).

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **Gruppi servizi → Aggiungi un oggetto**.
3. Inserire:
   - **Titolo del gruppo**
   - **Contenuto** (editor a blocchi Gutenberg)
4. Impostare la **descrizione breve** (shor description).
5. Impostare l'icona del gruppo (copiando il codice dell'icona desiderata dal repository [Icone Bootstrap](https://icons.getbootstrap.com), es. _bi-alarm_ per l'icona Alarm)
6. impostare la priorità (ordine dei gruppi nelle pagine elenco)
7. impostare la visibilità in home page (flag Show link in Home page)
8. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.2 Servizi

I **servizi** descrivono il singolo servizio informatico fornito dalla Scuola (es. “U-web le mie missioni”, “VPN”).

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **Servizi → Aggiungi un oggetto**.
3. Inserire:
   - **Titolo del servizio**
   - **Contenuto** (editor a blocchi Gutenberg)
4. Impostare la **descrizione breve** (short description visualizzata nelle pagine elenco).
5. impostare la priorità (ordine dei gruppi nelle pagine elenco)
6. impostare la relazione con il cluster di servizi (cluster)
7. impostare la relazione con l'ufficio di competenza (office)
8. impostare il titolo per l'how-to (se compilato genera una sottovoce della voce di menù 'Come fare per' con label corrispondente al testo inserito e link al servizio)
9. impostare la url di accesso del servizio/piattaforma (service link)
10. descrivere le funzionalità (features)
11. descrivere i requisiti (requirements, esempio 
12. descrivere le attività di avvio (get started, esempio iscriversi al servizio)
13. descrivere i costi (rates)
14. impostare la relazione con altri servizi (esempio uno strumento di firma in relazione con un altro)
15. impostare la relazione con documenti (tipicamente documentazione di supporto)
16. impostare la relazione con categorie di personale (servizio disponibile per docenti, studenti)
17. impostare la visibilità in home page (flag Show link in Home page)
18. impostare la visibilità nel carousel in home (se attivo)
19. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.3 Uffici

Rappresenta l'articolazione degli **uffici** del servizio ICT.

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **Gruppi servizi → Aggiungi un oggetto**.
3. Inserire:
   - **Titolo del gruppo**
   - **Contenuto** (editor a blocchi Gutenberg)
4. Impostare il **nome da visualizzare** (short name).
5. Impostare l'email del servizio
6. Impostare il numero di telefono del servizio
7. Impostare la relazione con i luoghi (esempio Palazzo della Carovana)
8. Impostare la relazione con le persone (members)
9. impostare la visibilità in home page (flag Show link in Home page)
10. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.4 Persone

Il contenuto di tipo **persona** consente di gestire la scheda personale dei componenti del gruppo ICT. L'elenco è visualizzato nella pagina **chi siamo** del servizio ICT dalla quale è possibile accedere ad una scheda di dettaglio (se impostata lo specifico campo).

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **Persone → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Nome e cognome**
   - **Contenuto** (una breve bio)
4. Impostare il **nome da visualizzare** (Name)
5. Impostare il **cognome da visualizzare** (surname)
6. Impostare il **titolo** (honorific, stringa).
7. Impostare l'email della persona
8. Impostare il numero di telefono della persona
7. Impostare il sito web della persona (website)
8. Caricare un eventuale allegato (es. cv)
9. Selezionare il tipo di visibilità della scheda e quindi cosa succede quando si clicca sul nome di una persona specifica nella pagina chi siamo (campo detail link -> detail page: viene visualizzata la scheda; attachment: viene visualizzato l'allegato; website: si va alla url specificata; no link: il nome non è cliccabile)
10. Selezionare la categoria di appartenenza
11. Selezione il ruolo di appartenenza (Ruolo di persona) 
12. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.5 Faq

Il contenuto di tipo **FAQ** consente di gestire una knowledge base contente un set di domande e risposte organizzate per argomenti. In fase di creazione della FAQ è possibile impostare una relazione con oggetti di tipo **Servizio** in modo da visualizzare la specifica domanda nella pagina del servizio.

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **FAQ → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Titolo** (la domanda)
   - **Contenuto** (la risposta)
4. Impostare la relazione con uno o più servizi (service)
5. Selezionare l'argomento
6. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.6 Allegati

Il contenuto di tipo **ALLEGATI** consente di gestire la documentazione da pubblicare sul sito ICT. E' possibile creare un oggetto di tipo allegato caricando un documento o inserendo un link a materiale disponibile online. La documentazione sarà poi disponibile nella sezione **documentazione** delle pagine dei singoli servizi (nei quali è impostata la relazione con allegati) e in una pagina riepilogativa che contiene tutta la documentazione.  

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **ALLEGATI → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Titolo** (il nome che poi viene visualizzato nelle pagine del servizio)
   - **Contenuto** (testo descrittivo del documento visualizzato nella pagina generale dei documenti)
4. Modalità di accesso all'allegato
   - **link** inserire la url della documentazione online
   - **allegato** effettuare l'upload della documentazione
6. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.7 Persone

Il content type **Persone** rappresenta le schede individuali del personale dei servizi IT. Ogni scheda può includere informazioni come nome, ruolo, struttura di afferenza, contatti, biografia e collegamenti a progetti o incarichi. Le schede possono essere collegate a Uffici e Progetti per facilitare la navigazione e l’organizzazione dei contenuti.
 
**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **PERSONE → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Titolo** (il nome che poi viene visualizzato nella scheda persona)
   - **Contenuto** (la biografia breve)
4. Nella sezione person fields 
   - **Name** (nome)
   - **Surname** (cognome)
   - **Honorific** (il titolo)
   - **Email** (indirizzo email)
   - **Telephone** (numero di telefono)
   - **Website** (url di un sito web)
   - **Attachment** (caricamento di un allegato, es. per CV)
5. Seleziona la **modalità di accesso alla pagina persona** (detail link)
   - **Detail page** cliccando sul nome della persona si accede alla scheda di dettaglio locale al sito
   - **Attachment** cliccando sul nome della persona si scarica il file allegato
   - **Website** cliccando sul nome della persona si accede alla url caricata in website
   - **Nolink** il link sulla scheda persona è disattivato
6. Selezionare nella colonna di destra il **Ruolo persona** 
7. Cliccare su **Pubblica** o **Aggiorna**.

> Per modificare o aggiungere un ruolo persona Navigare in **PERSONE → Ruolo di persona**.
---

## 4.8 Progetti

Il content type **Progetti** consente di descrivere e documentare le attività progettuali in cui i servizi ICT sono coinvolti, sia a livello interno che in collaborazione con enti esterni. Ogni progetto può includere informazioni quali titolo, descrizione, struttura responsabile, partecipanti e obiettivi.

Le schede progetto sono collegate ad altri contenuti come **Uffici** e **Persone**, permettendo di tracciare relazioni organizzative e responsabilità. Questo facilita la consultazione e la valorizzazione delle iniziative in corso o concluse.

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **PROGETTI → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Titolo** (il nome che poi viene visualizzato nelle pagine dei progetti)
   - **Contenuto** (testo descrittivo del progetto visualizzato nella scheda progetti)
4. Nella sezione project fields
   - **Short description** l'abstract visualizzato nella scheda progetto in home o nell'elenco progetti
   - **Priority** consente di impostare un ordine di visualizzazione
   - **Start date** data di inizio del progetto
   - **End date date** data di fine del progetto
   - **archived** flag che consente di archiviare il progetto (non più visibile in home e negli elenchi)
   - **Video** url per creare un box video con gestione coookie da visualizzare nella pagina di dettaglio del progetto
   - **Show in carousel** attiva la visualizzazione nel carousel in home page (se attivo)
   - **Show in carousel** attiva la visualizzazione nel carousel in home page (se attivo)
   - **Show in home** attiva la visualizzazione nelle sezioni specifiche in home page
   - **Related items** imposta la relazione con oggetti di tipo pagine, articoli, eventi
   - **Related office** imposta la relazione con oggetti di tipo ufficio
   - **Participants** imposta la relazione con oggetti di tipo persona
5. Impostare immagine in evidenza nella barra di sinistra di wordpress
6. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.9 Eventi

Il content type **Eventi** è utilizzato per pubblicare e promuovere appuntamenti, incontri, seminari, conferenze o attività di interesse per la comunità accademica e il pubblico esterno.

Gli eventi possono essere **filtrati per categoria** e visualizzati in forma **cronologica o evidenziata** nella home page o in sezioni tematiche. È inoltre possibile collegare un evento ad altri contenuti come **Progetti**, **Uffici** o **Persone**.

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **EVENTI → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Titolo** il nome che poi viene visualizzato nelle pagine degli eventi
   - **Contenuto** testo descrittivo del progetto visualizzato nella scheda evento
4. Nella sezione *event fields*
   - **Short description** l'abstract visualizzato nella card evento in home o in elenco
   - **Start date** data di inizio dell'evento
   - **End date date** data di fine dell'evento
   - **Start hour** ora di inizio dell'evento
   - **End our** ora di fine dell'evento
   - **email** mail di contatto
   - **telephone** telefono di contatto
   - **location** consente di indicare la posizione selezionandola o cercandola su una mappa OpenStreetMAp, la mappa sarà visualizzata nella scheda evento
   - **website** url di un sito di riferimento per l'evento
   - **attachment** eventuale allegato (es. locandina) per l'evento
   - **detail link** modalità di gestione del link sulla scheda evento
     - **Attachment** cliccando sull'evento si scarica il file allegato
     - **Website** cliccando sull'evento si accede alla url caricata in website
     - **Nolink** il link sull'evento è disattivato
   - **Video** url per creare un box video con gestione coookie da visualizzare nella pagina di dettaglio del progetto
   - **Show in carousel** attiva la visualizzazione nel carousel in home page (se attivo)
   - **Show in home** attiva la visualizzazione nelle sezioni specifiche in home page
   - **Related items** imposta la relazione con oggetti di tipo pagine, articoli, eventi
   - **Related office** imposta la relazione con oggetti di tipo ufficio
5. Impostare immagine in evidenza nella barra di sinistra di wordpress
6. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.10 Notizie

Il content type **Notizie** è utilizzato per pubblicare aggiornamenti, comunicazioni e informazioni di interesse relative alle attività dell’Ateneo o del settore ICT.

Le notizie possono essere **classificate per categoria** (es. avvisi, aggiornamenti tecnici, novità di servizio) e visualizzate:
- In ordine cronologico
- In homepage (per quelle evidenziate)
- In archivi tematici o per mese 

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **NEWS → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Titolo** il nome che poi viene visualizzato nelle pagine delle news
   - **Contenuto** testo descrittivo del progetto visualizzato nella scheda news
4. Nella sezione *news fields*
   - **Short description** l'abstract visualizzato nella card news in home o in elenco
   - **website** url di un sito di riferimento per la news
   - **attachment** eventuale allegato (es. locandina) per la news
   - **detail link** modalità di gestione del link sulla scheda news
     - **Attachment** cliccando sulla news si scarica il file allegato
     - **Website** cliccando sulla news si accede alla url caricata in website
     - **Nolink** il link sulla news è disattivato
   - **Video** url per creare un box video con gestione coookie da visualizzare nella pagina di dettaglio del progetto
   - **Show in carousel** attiva la visualizzazione nel carousel in home page (se attivo)
   - **Show in home** attiva la visualizzazione nelle sezioni specifiche in home page
   - **Related items** imposta la relazione con oggetti di tipo pagine, articoli, eventi
   - **Related office** imposta la relazione con oggetti di tipo ufficio
5. Impostare immagine in evidenza nella barra di wordpress
6. Selezionare la categoria di appartenenza nella barra di wordpress
7. Cliccare su **Pubblica** o **Aggiorna**.

---

## 4.11 Banner

Il content type **Banner** viene utilizzato per la pubblicazione di elementi grafici promozionali nella homepage, con lo scopo di evidenziare eventi, iniziative, scadenze o comunicazioni rilevanti.

I banner possono essere gestiti in rotazione (carousel) o in posizione fissa, a seconda del tema grafico e delle impostazioni configurate. Possono essere attivati e disattivati manualmente o tramite programmazione temporale.

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **BANNER → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Titolo** (il titolo visualizzato nel banner)
   - **Contenuto** (testo descrittivo visibile nel banner)
4. Nella sezione *banner fields*
   - **Section** il nome della sezione
   - **Prioriyy** gestisce la priorità in caso di più banner
   - **button label** label visualizzata sul bottone (se vuoto il bottone scompare)
   - **button link** url della destinazione del click sul bottone
   - **new window** imposta la visualizzazione su una nuova finestra
5. imposta immagine in evidenza (sfondo del blocco banner)
6. Cliccare su **Pubblica** o **Aggiorna**.

> 📌 I banner hanno una funzione di **comunicazione visiva immediata** e vanno utilizzati con moderazione per evitare sovraccarichi informativi.

---

## 4.12 Sponsor

Il content type **Sponsor** è utilizzato per gestire e visualizzare i loghi e i link relativi a enti finanziatori, partner istituzionali o aziende che supportano attività, eventi o progetti dell’Ateneo.

**Creazione/modifica**
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **ALLEGATI → Aggiungi un oggetto**.
3. Inserire nell'editor a blocchi Gutenberg:
   - **Titolo** (il nome che poi viene visualizzato nelle pagine del servizio)
   - **Contenuto** (testo descrittivo del documento visualizzato nella pagina generale dei documenti)
4. Nella sezione *sponsor fields*
   - **Priority** gestisce la priorità 
   - **external link** url della destinazione del click sul bottone (se vuoto il link è disattivato)
5. carica il logo impostando l'immagine in evidenza 
6. Cliccare su **Pubblica** o **Aggiorna**.

Gli sponsor vengono mostrati in una sezione dedicata della **home page** del sito.

>  Il content type può essere utilizzato anche per visualizzare **patrocini istituzionali** o collaborazioni strategiche.

> Si consiglia di utilizzare immagini logo con proporzioni simili (stessa altezza in particolare) per migliorare l'effetto 