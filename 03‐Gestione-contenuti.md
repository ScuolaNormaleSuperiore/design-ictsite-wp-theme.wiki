# 3. Gestione dei contenuti

Questa sezione descrive le operazioni necessarie per creare, modificare e organizzare i contenuti del sito WordPress, inclusi pagine, articoli, media, menu e componenti dinamici. La corretta gestione dei contenuti garantisce chiarezza, coerenza e aggiornamento costante delle informazioni pubblicate.

---
## 3.1 Accesso e login al sito

Per accedere all’area di amministrazione del sito WordPress, è necessario effettuare il **login con le proprie credenziali**.

###  Procedura di accesso

1. Apri il browser e vai all’indirizzo:
https://[tuo-dominio]/wp-admin


2. Inserisci:
   - **Nome utente o indirizzo email**
   - **Password**
3. Clicca su **Accedi**.

> 🔒 Se abilitata, potrebbe essere richiesta una **verifica in due passaggi (2FA)**.

---

### 🔄 Recupero password

Se hai dimenticato la password:
1. Clicca su **“Hai perso la password?”** nella schermata di login.
2. Inserisci il tuo indirizzo email.
3. Riceverai un’email con un link per impostare una nuova password.

> 📧 Se non ricevi l’email, controlla nella cartella spam oppure contatta il referente tecnico ICT.

---

### 👥 Account utente

Gli account sono assegnati con un **ruolo specifico**, che determina i permessi:

| Ruolo | Permessi principali |
|-------|----------------------|
| **Amministratore** | Controllo completo sul sito |
| **Editore** | Modifica e pubblicazione di tutti i contenuti |
| **Autore** | Scrittura e pubblicazione dei propri articoli |
| **Collaboratore** | Scrittura (ma non pubblicazione) dei propri articoli |
| **Sottoscrittore** | Solo lettura e aggiornamento del profilo |

>  Gli account vengono creati dagli amministratori del sito. I ruoli possono essere modificati in base alle necessità operative.

---

###  Buone pratiche

- Usa **password robuste**: almeno 12 caratteri con lettere, numeri e simboli.
- Non condividere le credenziali con altri utenti.
- Se lavori su un computer condiviso, **effettua il logout** al termine della sessione.
- Se disponibile, **attiva l’autenticazione a due fattori (2FA)**.

---

### 🛠 Supporto

Per problemi di accesso o richiesta di nuovi utenti, contatta il team tecnico ICT o apri una issue nel repository dedicato.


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

## 3.2 🗞️ Articoli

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

## 3.3 🖼️ Media

La libreria media raccoglie immagini, PDF e altri file caricati.

### Aggiunta file
- Accedi a **Media → Aggiungi nuovo** oppure usa il pulsante “Aggiungi media” direttamente nell’editor.
- Trascina i file o selezionali dal dispositivo.
- Inserisci **testo alternativo** descrittivo per ogni immagine (per l’accessibilità).

> 📁 I file caricati sono disponibili globalmente per tutto il sito.

---

## 3.4 🔗 Menu di navigazione

I menu gestiscono la navigazione principale del sito (es. intestazione, footer).

### Modifica menu
1. Vai in **Aspetto → Menu**.
2. Seleziona il menu da modificare (es. "Menu principale").
3. Aggiungi pagine, link personalizzati o categorie.
4. Ordina gli elementi tramite drag & drop.
5. Salva le modifiche.

> 🧭 Il menu principale dovrebbe riflettere la gerarchia logica dei contenuti.

---

## 3.5 📦 Widget e aree dinamiche

I **widget** sono componenti riutilizzabili visibili in aree predefinite (es. barra laterale, footer).

### Aggiunta/modifica
1. Vai in **Aspetto → Widget** o **Aspetto → Personalizza** (dipende dal tema).
2. Trascina i widget nelle aree disponibili.
3. Personalizza titolo, contenuto e opzioni.
4. Salva.

> 🎯 I widget più comuni includono: ricerca, ultime notizie, link utili, contatti.

---

## 3.6 🧩 Blocco riutilizzabile e shortcode

- **Blocchi riutilizzabili**: salvano sezioni frequenti per usarle in più pagine (es. banner, avvisi).
- **Shortcode**: frammenti di codice testuale che generano contenuti dinamici.

Esempio di shortcode:
