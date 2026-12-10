# N3c — CAA: Comunicare con le Immagini (Pittogrammi, Tabelle e In-Book)

> **Autore:** Prof. Marco R. Cristaldi · **Realizzato con:** Intelligenza Artificiale Google Gemini  
> **Ruolo nel corso:** OPZIONALE / FOGLIA · **Incontro:** Incontro 2 · Nodo Opzionale · **Durata:** 45–60 minuti  
> **Prerequisiti:** N3 (Materiali Multimodali ad Alta Leggibilità)  
> **Strumenti:** ARASAAC (arasaac.org), Cboard (cboard.io), AsTeRICS Grid, Google Slides, Google Gemini

---

## 1. Perché questo argomento serve a scuola

Fornisce un ponte comunicativo immediato per studenti con disabilità complessa, autismo non verbale, disturbi del linguaggio o alunni NAI appena arrivati.

Questa dispensa segue i criteri **Easy-to-Read**: frasi brevi, forma attiva e parole chiave in grassetto. Per la stampa consigliamo il font **Lexend** (12–13 pt), allineamento a sinistra e interlinea 1,5.

---

## 2. Concetti chiave

### 2.1 Cos'è la CAA (Comunicazione Aumentativa Alternativa)

**Due parole chiave molto chiare**

- **Aumentativa**: potenzia e sostiene la comunicazione che la persona già possiede (voce, gesti, sguardo).
- **Alternativa**: offre un canale visivo (pittogrammi, foto, simboli) quando la parola parlata fatica.
- **Mito da sfatare**: la CAA **favorisce** lo sviluppo del linguaggio orale e abbassa la frustrazione.

**A chi serve (dall'Infanzia 3–6 anni a Primaria e Secondaria)**

- Studenti con **autismo minimamente verbale** o disabilità intellettiva media/grave.
- Studenti con **disturbi complessi del linguaggio** o motori.
- Alunni **NAI neo-arrivati**: le immagini creano comprensione immediata dal primo giorno.
- Studenti con forte **ansia scolastica** o mutismo selettivo.

### 2.2 Le regole visive della CAA (calibrate su Infanzia, Primaria e Secondaria)

**Codice colori (Chiave Fitzgerald)**

- 🟦 **Giallo**: Persone e pronomi (*io, docente, compagno*).
- 🟩 **Verde**: Verbi e azioni (*leggere, chiedere pausa, ascoltare*).
- 🟧 **Arancione**: Nomi e oggetti (*quaderno, computer, bagno*).
- 🟦 **Blu**: Aggettivi ed emozioni (*calmo, stanco, difficile*).

**Adattare la CAA ai preadolescenti**

- Calibra i simboli **ARASAAC** sull'età: **pittogrammi grandi, chiari e familiari per l'Infanzia (3–6 anni) e la Primaria**; **simboli sobri o foto reali per gli 11–14 anni**.
- Usa **fotografie reali** dei luoghi della scuola (laboratorio, palestra, mensa).
- Scrivi la parola in **carattere stampato minuscolo leggibile** (font **Lexend**) sopra o sotto il simbolo.
- Mantieni sempre la **stessa posizione** dei simboli chiave (es. *Aiuto*, *Pausa*, *Sì*, *No*).

### 2.3 Strumenti gratuiti e pronti per costruire materiali CAA

**Librerie e comunicatore digitale**

- **ARASAAC (`arasaac.org`)**: migliaia di pittogrammi gratuiti in italiano; personalizzi sfondo, cornice e colore pelle.
- **Cboard (`cboard.io`)**: comunicatore web gratuito con pittogrammi e **sintesi vocale in italiano** (funziona su tablet, PC e LIM).
- **AsTeRICS Grid**: tabelle comunicative interattive gratuite, anche offline.

**3 materiali CAA da portare subito in classe**

- **1. Tabella a tema** (1 pagina A4 plastificata): 12–16 simboli per una situazione (es. *Laboratorio di Scienze*, *Intervallo*, *Verifica*).
- **2. Passaporto Comunicativo**: 1 pagina che spiega ai colleghi come l'alunno dice *Sì, No, Pausa, Ho capito*.
- **3. Mini-testo in simboli (stile In-Book)**: frasi da 4–6 parole accompagnate da pittogrammi.

### 2.4 Come usare Gemini come ponte verso la CAA

**Cosa fa bene Gemini per la CAA**

- Scompone un testo di studio in **micro-frasi da 4–6 parole** (Soggetto + Verbo + Oggetto).
- Estrae per ogni frase l'elenco esatto delle **parole chiave da cercare su ARASAAC**.
- Organizza una **Tabella a tema 4×4** già divisa per colori Fitzgerald.
- Genera in **Canvas** una tavola HTML cliccabile con emoji/immagini e sintesi vocale!

**Laboratorio pratico (35 minuti)**

- **1.** Personalizza il **Prompt A** (Tabella a tema 4×4) oppure il **Prompt B** (testo in micro-frasi + lista simboli ARASAAC).
- **2.** Scarica 6–8 pittogrammi da **arasaac.org** e montali in una griglia pulita su **Google Slides** (o testa **Cboard**).
- **3.** Salva nel tuo Kit come `03c_Tavola_CAA`.

---

## 3. Laboratorio passo dopo passo

Segui questi passaggi in ordine durante l'officina pratica:

1. Scegli una situazione scolastica concreta (es. *lezione in laboratorio*, *verifica* o *accoglienza NAI*).
2. Personalizza il **Prompt A** o il **Prompt B** nella slide e incollalo in Gemini.
3. Apri **arasaac.org** e scarica i pittogrammi suggeriti (o prova a creare una mini-tavola vocale su **cboard.io**).
4. Impagina la tabella 4×4 in **Google Slides** con font **Lexend** e bordi colorati secondo il codice Fitzgerald.

---

## 4. Prompt pronti da personalizzare

### 📋 Prompt A — Tabella CAA a tema (16 caselle con codice colori Fitzgerald)

```text
Agisci come esperto di Comunicazione Aumentativa Alternativa (CAA) per [ordine di scuola: Infanzia 3–6 anni / Primaria / Secondaria I grado].
Contesto scolastico: [contesto: es. Laboratorio di Scienze / Lezione di Arte / Intervallo].
Progetta una Tabella Comunicativa di 16 caselle (4×4) in formato tabella Markdown con 4 colonne:
(1) Parola scritta breve, (2) Categoria e Colore Fitzgerald (Giallo=Persona, Verde=Verbo, Arancione=Oggetto, Blu=Stato/Emozione),
(3) Parola esatta da cercare su ARASAAC, (4) Frase di esempio d'uso. Includi sempre 'Aiuto', 'Pausa', 'Finito', 'Ripeti'.
```

### 📋 Prompt B — Traduci un testo di studio in frasi CAA + lista pittogrammi ARASAAC

```text
Agisci come esperto di storie/testi accessibili e CAA per [ordine di scuola: Infanzia 3–6 anni / Primaria / Secondaria I grado].
Testo di partenza: [incolla 5–8 righe del capitolo di studio].
Trasforma il testo in 6 micro-frasi CAA (massimo 5–6 parole ciascuna, struttura Soggetto-Verbo-Oggetto, forma attiva).
Sotto ogni frase elenca i 3–4 termini chiave esatti da cercare su ARASAAC per costruire la striscia illustrata su Google Slides.
```

---

## 5. Checklist di verifica finale

Controlla questi punti prima di chiudere il modulo:

- [ ] Ho scelto pittogrammi o foto reali calibrati sull'età dell'alunno (Infanzia, Primaria o Secondaria).
- [ ] La tabella include sempre i simboli essenziali di autoregolazione (*Aiuto, Pausa, Sì, No*).
- [ ] I colori seguono in modo coerente la chiave Fitzgerald (Giallo, Verde, Arancione, Blu).
- [ ] Ho salvato la tabella CAA (o il Passaporto Comunicativo) nella cartella del Kit.

---
*Autore: Prof. Marco R. Cristaldi · Realizzato con il supporto dell'intelligenza artificiale Google Gemini · Corso C2110831 — L'IA per l'inclusione: officina didattica · Nodo N3c*
