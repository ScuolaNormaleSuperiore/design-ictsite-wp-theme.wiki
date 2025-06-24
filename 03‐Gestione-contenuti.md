# Gestione dei contenuti 

Questa sezione descrive le operazioni necessarie per creare, modificare e organizzare i contenuti del sito WordPress, inclusi pagine, articoli, media, menu e componenti dinamici. La corretta gestione dei contenuti garantisce chiarezza, coerenza e aggiornamento costante delle informazioni pubblicate.

---
## 3.1 Accesso e login al sito

Per accedere all’area di amministrazione del sito WordPress, è necessario effettuare il **login con le proprie credenziali**.

###  Procedura di accesso

1.  Apri il browser e vai all’indirizzo: https://[tuo-dominio]/wp-admin

2. Inserisci:
   - **Nome utente o indirizzo email**
   - **Password**
3. Clicca su **Accedi**.

### Recupero password

Se hai dimenticato la password:
1. Clicca su **“Hai perso la password?”** nella schermata di login.
2. Inserisci il tuo indirizzo email.
3. Riceverai un’email con un link per impostare una nuova password.

>  Se non ricevi l’email, controlla nella cartella spam oppure contatta il referente tecnico ICT.

>  Gli account vengono creati dagli amministratori del sito. I ruoli possono essere modificati in base alle necessità operative.

---

## 3.2 Pagine

Le **pagine** rappresentano i contenuti istituzionali e statici del sito (es. “Chi siamo”, “Servizi ICT”).

### Creazione/modifica
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **Pagine → Aggiungi nuova**.
3. Inserire:
   - **Titolo della pagina**
   - **Contenuto** (editor a blocchi Gutenberg)
4. Impostare eventuali **attributi di pagina** (gerarchia, template).
5. Cliccare su **Pubblica** o **Aggiorna**.

> 💡 *Usa titoli coerenti, paragrafi brevi e sottotitoli chiari (H2, H3) per facilitare la lettura.*

---

## 3.2  Articoli

Gli **articoli** sono usati per le notizie, aggiornamenti e comunicazioni periodiche.

### Categorie e tag
- Le **categorie** organizzano gli articoli per temi principali.
- I **tag** permettono di associare parole chiave trasversali.

### Creazione
1. Vai in **Articoli → Aggiungi nuovo**.
2. Inserisci titolo e testo dell’articolo.
3. Assegna una o più **categorie**.
4. Aggiungi **immagine in evidenza** se previsto dal tema.
5. Pubblica.

---

## 3.3  Media

La libreria media raccoglie immagini, PDF e altri file caricati.

### Aggiunta file
- Accedi a **Media → Aggiungi nuovo** oppure usa il pulsante “Aggiungi media” direttamente nell’editor.
- Trascina i file o selezionali dal dispositivo.
- Inserisci **testo alternativo** descrittivo per ogni immagine (per l’accessibilità).

> 📁 I file caricati sono disponibili globalmente per tutto il sito.

---

## 3.4  Menu di navigazione

I menu gestiscono la navigazione principale del sito (es. intestazione, footer).

### Modifica menu
1. Vai in **Aspetto → Menu**.
2. Seleziona il menu da modificare (es. "Menu principale").
3. Aggiungi pagine, link personalizzati o categorie.
4. Ordina gli elementi tramite drag & drop.
5. Salva le modifiche.

>  Il menu principale dovrebbe riflettere la gerarchia logica dei contenuti.

---

## 3.5  Widget e aree dinamiche

I **widget** sono componenti riutilizzabili visibili in aree predefinite (es. barra laterale, footer).

### Aggiunta/modifica
1. Vai in **Aspetto → Widget** o **Aspetto → Personalizza** (dipende dal tema).
2. Trascina i widget nelle aree disponibili.
3. Personalizza titolo, contenuto e opzioni.
4. Salva.

> I widget più comuni includono: ricerca, ultime notizie, link utili, contatti.

---

## 3.6 Blocco riutilizzabile e shortcode

- **Blocchi riutilizzabili**: salvano sezioni frequenti per usarle in più pagine (es. banner, avvisi).
- **Shortcode**: frammenti di codice testuale che generano contenuti dinamici.

---
# Gestione dei tipi di contenuto personalizzati 

## 3.7 Gruppi di servizi

I **gruppi di servizi** rappresentano i contenitori tematici degli contenuti di tipo **servizi** (es. “Applicativi e piattaforme”, “Accesso alla rete”).

### Creazione/modifica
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

## 3.8 Servizi

I **servizi** descrivono il singolo servizio informatico fornito dalla Scuola (es. “U-web le mie missioni”, “VPN”).

### Creazione/modifica
1. Accedere al backend WordPress (`/wp-admin`).
2. Navigare in **Servizi → Aggiungi un oggetto**.
3. Inserire:
   - **Titolo del servizio**
   - **Contenuto** (editor a blocchi Gutenberg)
4. Impostare la **descrizione breve** (short description visualizzata nelle pagine elenco).
5. impostare la priorità (ordine dei gruppi nelle pagine elenco)
6. impostare la relazione con il cluster di servizi (cluster)
7. impostare la relazione con l'ufficio di competenza (office)
8. impostare il titolo per l'how-to (il titolo che viene visualizzato nell'elenco how to, in genere più descrittivo)
9. impostare la url del servizio (service link)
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

## 3.9 Uffici

Rappresenta l'articolazione degli **uffici** del servizio ICT.

### Creazione/modifica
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