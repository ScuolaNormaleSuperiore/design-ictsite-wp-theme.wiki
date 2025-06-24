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

