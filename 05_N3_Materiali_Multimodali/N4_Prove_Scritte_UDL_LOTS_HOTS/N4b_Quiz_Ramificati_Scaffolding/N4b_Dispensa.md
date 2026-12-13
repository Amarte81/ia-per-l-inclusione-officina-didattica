# N4b — Quiz e Giochi Digitali Accessibili e Ramificati con Scaffolding Visivo e Testuale

> **Autore:** Prof. Marco R. Cristaldi · **Realizzato con:** Intelligenza Artificiale Google Gemini  
> **Ruolo nel corso:** FOGLIA AI TAVOLI (3–14 anni) · **Incontro:** Incontro 3 · 17 Dicembre · **Durata:** 45 minuti  
> **Prerequisiti:** N4i (Compiti Autentici Ludici) oppure N4 (Prove Scritte UDL)  
> **Strumenti:** Google Gemini (Canvas con voce Web Speech API), Moduli Google (sezioni ramificate)  
> **Versione:** v2 — Materiale completo con esempi operativi per l'aula

---

## 1. Perché questo argomento serve a scuola

Trasformi l'errore digitale da croce rossa punitiva in un **indizio gentile immediato**: con un **gioco visivo-vocale in Gemini Canvas** per i più piccoli (3–8 anni) o con **Moduli Google ramificati** per i più grandi (9–14 anni).

Questa dispensa segue le regole **Easy-to-Read**: frasi brevi di 10–15 parole, forma attiva, struttura diretta e **parole chiave in grassetto**. Per la stampa consigliamo il font **Lexend** (12–13 pt), allineamento a sinistra e interlinea 1,5.

---

## 2. Confronto PRIMA e DOPO: dal quiz punitivo allo scaffolding gentile

### 2.1 Binario A — Infanzia (5 anni) e 1ª–3ª Primaria (Casi "Samira" ed "Edo" · Gemini Canvas)

- **PRIMA (Quiz standard online inadatto ai 5–7 anni):** schermata piena di testo scritto piccolo, timer da 20 secondi che scorre con musica frenetica, suono di errore e scritta rossa `"0 punti — Sbagliato!"`. **Samira** (italiano L2) non riesce a leggere le opzioni; **Edo** (ipersensibilità sensoriale) va in allarme per il suono improvviso.
- **DOPO (Gioco Visivo-Vocale gentile generato in 60 secondi con Gemini Canvas):**
  - Sulla LIM o sul tablet compaiono **3 grandi carte illustrate con emoji nitide** (`🍎` · `☀️` · `🐟`), sfondo pastello riposante, zero timer e un grande pulsante **`🔊 Ascolta la missione`**.
  - La voce italiana legge: *"Aiuta l'esploratrice! Tocca la figura che inizia con il suono MMM, come Mano!"*.
  - **Se Samira tocca `☀️` (Sole):** nessuna croce rossa! Compare un riquadro giallo morbido e la voce dice con calma: *"Questo è SO-LE: inizia col serpente SSS! Ascolta bene: MMM... ME-LA! Vuoi riprovare?"*.
  - **Se Samira tocca `🍎` (Mela):** compare una stella dorata e la voce festeggia: *"Bravissima! ME-LA inizia proprio con MMM!"*.

### 2.2 Binario B — 4ª–5ª Primaria e Secondaria (Casi "Giulia", "Sofia" e "Youssef" · Moduli Google)

- **PRIMA (Modulo Google lineare tradizionale):** l'alunna risponde a 10 domande chiuse e scopre solo alla fine di averne sbagliate 4, senza capire il perché.
- **DOPO (Modulo Google a sezioni ramificate con *Sezione Aiuto*):**

| Passo nel Modulo Google | Cosa vede Giulia (4ª Primaria · Scienze) | Dove salta il modulo |
| :--- | :--- | :--- |
| **Sezione 1 — Domanda 1** | *"Quale parte di un animale diventa più facilmente un fossile?"* (`A. Parti molli` · `B. Gusci e ossa dure` · `C. Piume leggere`) | Se sceglie **B** → salta a **Sezione 3 (Domanda 2)**. Se sceglie **A** o **C** → salta a **Sezione 2 (Aiuto 1)**. |
| **Sezione 2 — Aiuto Guidato 1** | *"💡 Indizio da Paleontologa: le parti morbide si sciolgono in fretta nel fango. Resistono per milioni di anni le parti solide come una conchiglia o un dente!"* | Pulsante unico **`Torna alla Domanda 1 e riprova`** → riporta a **Sezione 1**. |

---

## 3. Concetti chiave operativi

### 3.1 Le 4 regole d'oro dello Scaffolding Digitale Inclusivo (UDL)

1. **Massimo 3 opzioni chiare per schermata:** riduce il carico visivo e permette di concentrarsi sul ragionamento invece che sulla caccia al distrattore trabocchetto.
2. **Zero timer e zero classifiche pubbliche:** ognuno procede al proprio ritmo cognitivo ed emotivo senza confronto ansiogeno coi compagni.
3. **Indizio graduato invece della soluzione servita:** l'aiuto offre un **esempio concreto** o mette in risalto il dettaglio chiave, lasciando all'alunno la soddisfazione di scegliere da solo la risposta giusta.
4. **Doppio canale visivo + vocale (TTS):** nei giochi Canvas la **Web Speech API** (`speechSynthesis` in lingua `it-IT`) legge consegne, opzioni e suggerimenti con un tocco, senza installare app esterne e **senza account studente**.

### 3.2 Quando scegliere Gemini Canvas e quando scegliere Moduli Google

| Criterio pratico | 🎨 Gioco HTML in Gemini Canvas (3–10 anni) | 📋 Modulo Google Ramificato (9–14 anni) |
| :--- | :--- | :--- |
| **Ordine ideale** | **Infanzia (5 anni)** e **1ª–3ª Primaria** (anche LIM di sezione). | **4ª–5ª Primaria** e **Secondaria di I grado**. |
| **Lettura ad alta voce** | **Nativa automatica** su ogni pulsante e su ogni indizio. | Tramite lettore vocale del browser / Chromebook. |
| **Registrazione risposte** | Allenamento libero senza login (perfetto anche a casa in `N5`). | Salva automaticamente i tentativi su **Google Fogli / Classroom**. |
| **Tempo di creazione** | **2 minuti** (copi il prompt in Canvas e clicchi *Anteprima*). | **15 minuti** (crei 3 domande + 3 sezioni Aiuto con i 3 puntini `⋮`). |

### 📊 Perché questo metodo funziona (Evidenze scientifiche di efficacia)

- **Correzione immediata con suggerimento graduato:** le sintesi dell'[**Education Endowment Foundation — Feedback (+6 months) & Digital Technology (+4 months)**](https://educationendowmentfoundation.org.uk/education-evidence/teaching-learning-toolkit/digital-technology) mostrano che la tecnologia didattica migliora gli apprendimenti soprattutto quando offre **pratica personalizzata con feedback istantaneo**, impedendo che l'errore si consolidi in memoria e raddoppiando la persistenza nel compito.
- **Worked Examples e riduzione del carico estraneo:** la teoria del carico cognitivo di **Sweller** e i principi multimediali di **Mayer** (*Cambridge Handbook of Multimedia Learning*), integrati nelle [**CAST UDL Guidelines 3.0**](https://udlguidelines.cast.org/), confermano che mostrare un micro-esempio guidato proprio nel momento dell'impasse sblocca gli alunni con memoria di lavoro fragile, DSA o ADHD.

---

## 4. Revisione critica Human-in-the-loop (Tenere / Riscrivere / Scartare)

| Cosa produce Gemini | Azione del docente | Correzione operativa |
| :--- | :--- | :--- |
| Gioco Canvas con 3 bottoni grandi, font Lexend, voce italiana lenta (`rate: 0.9`) e indizio parlante. | **✅ TENERE** | Salva il file `.html` nel Kit per usarlo sulla LIM o inviarlo in `N5`. |
| App Canvas con suoni acuti di errore, conto alla rovescia o punteggio `-10`. | **✏️ RISCRIVERE** | Chiedi in chat a Canvas: *"Rimuovi timer e penalità; usa solo messaggi gentili"*. |
| Sezione Aiuto di Moduli Google che svela direttamente *"La risposta giusta è la B"*. | **✏️ RISCRIVERE** | Sostituisci con un **esempio-ponte** che fa ragionare lo studente prima di riprovare. |
| Domande per l'Infanzia che richiedono di leggere parole scritte senza icona né audio. | **❌ SCARTARE** | Rigenera imponendo **grandi emoji/illustrazioni + lettura vocale automatica**. |

---

## 5. Prompt R.C.O.V. pronti da copiare

### Prompt 1 — Binario A (Infanzia 5 anni e 1ª–3ª Primaria): Gioco Visivo-Vocale Gentile in Gemini Canvas

```text
[R] Agisci come sviluppatore di giochi didattici accessibili per bambini di [fascia d'età: Infanzia 5 anni / 1ª-3ª Primaria].
[C] Argomento del gioco: [es. Caccia al suono iniziale M e S per Samira / Contare i biglietti del treno da 1 a 5 per Edo].
    Profilo ICF: bambini con bisogno di alta prevedibilità visiva, italiano L2 o fragilità metafonologica.
[O] Attiva Gemini Canvas e crea una singola pagina HTML5 interattiva autosufficiente con 4 tappe-gioco:
    - Font Lexend grande, sfondo chiaro ad alto contrasto, ZERO timer e ZERO punteggi punitivi o croci rosse;
    - Ogni tappa mostra 3 grandi carte-pulsante con EMOJI gigante + parola breve in stampato maiuscolo;
    - Usa la Web Speech API italiana (lang 'it-IT', rate 0.88) per leggere la consegna e parlare quando il bambino tocca una carta;
    - Se il bambino sbaglia, mostra un box giallo gentile e fai pronunciare alla voce un INDIZIO concreto per riprovare subito.
[V] Codice HTML/CSS/JS completo in un unico file funzionante offline su LIM, tablet e smartphone.
```

### Prompt 2 — Binario B (4ª–5ª Primaria e Secondaria): Traccia completa per Modulo Google Ramificato

```text
[R] Agisci come progettista UDL esperto di Moduli Google ramificati nella [ordine di scuola: 4ª-5ª Primaria / Secondaria di I grado].
[C] Argomento o testo semplificato di partenza: [incolla il testo di N3 o l'argomento della verifica di N4].
    Profilo anonimo ICF: [es. Giulia 4ª Primaria DSA / Sofia 2ª Media / Youssef 3ª Media L2].
[O] Progetta un Modulo Google ramificato di 4 domande progressive (LOTS -> HOTS). Per ogni domanda scrivi esattamente:
    1. Titolo Sezione Domanda + testo breve della domanda + 3 opzioni (A, B, C) indicando dove punta ciascuna opzione;
    2. Messaggio breve di conferma positiva per chi risponde giusto;
    3. Testo completo della relativa "Sezione Aiuto Guidato" (massimo 3 righe con esempio concreto o analogia visiva, senza svelare la lettera corretta) che rimanda alla domanda per riprovare.
[V] Frasi di massimo 14 parole, forma attiva, zero doppie negazioni e parole chiave in grassetto.
```

### Prompt 3 — Prompt Chaining (2° messaggio per Canvas): Personalizzazione sensoriale e livello di aiuto

```text
[R] Mantieni il ruolo di sviluppatore accessibile in Gemini Canvas.
[C] Ho provato l'anteprima del gioco con gli occhi del mio alunno.
[O] Aggiorna il file HTML aggiungendo:
    1. Un interruttore in alto "Voce lenta / Voce normale" e un tasto grande "🔊 Ripeti indizio";
    2. Una schermata finale di festa calma (senza lampeggi forti) con mini-autovalutazione a 3 faccine cliccabili.
[V] Mantieni tutto in un singolo file HTML pulito, testato e privo di librerie esterne bloccate a scuola.
```

---

## 6. Laboratorio pratico passo-passo a 3 livelli (45 minuti)

| Livello | Attività pratica nei 45 minuti ai tavoli | Prodotto salvato nel Kit |
| :--- | :--- | :--- |
| **Livello Base** | **Infanzia / 1ª–3ª Primaria:** lancia il **Prompt 1** in **Gemini Canvas**, testa l'audio in *Anteprima* cliccando anche le risposte errate e scarica il file `.html`. | `04b_Gioco_Vocale_Gentile.html` |
| **Livello Intermedio** | **4ª–5ª Primaria / Secondaria:** genera le 3–4 domande con **Prompt 2**, apri **Moduli Google**, attiva `⋮ → Vai alla sezione in base alla risposta` e collauda col collega. | `04b_Quiz_Ramificato_Forms` |
| **Livello Avanzato** | Personalizza il gioco Canvas con il **Prompt 3** (controllo velocità voce + schermata finale a 3 faccine) oppure inserisci immagini schematiche nelle *Sezioni Aiuto* di Forms. | `04b_Kit_Scaffolding_Digitale` |

### Raccordo con gli altri nodi dell'Incontro 3

- Il file `.html` creato oggi in **Gemini Canvas** diventerà protagonista anche nel nodo obbligatorio **`N5` (Autonomia a Casa — Canale A)**: potrai condividerlo con la famiglia tramite link o QR code senza alcun account!

---

## 7. Checklist di verifica finale

- [ ] Ogni quesito presenta al massimo **3 opzioni** chiare, distinte e prive di trabocchetti linguistici.
- [ ] Sono assenti timer ansiogeni, suoni d'allarme, croci rosse e penalità di punteggio.
- [ ] Ogni risposta errata attiva un **indizio concreto** (vocale in Canvas o *Sezione Aiuto* in Forms) e consente di **riprovare subito**.
- [ ] Ho fatto il **collaudo dell'errore** insieme al collega di banco verificando tutti i salti o la voce italiana.
- [ ] Ho salvato il file `.html` o il Modulo Google nella cartella `Kit_Inclusione_[Pseudonimo]`.

---

## Valutazione delle Fonti secondo il Criterio KSM

Tutte le fonti di questa dispensa sono selezionate secondo il **Criterio KSM**: **K — Knowledge (35%)** solidità scientifica/tecnica; **S — Skills & Methodology (40%)** evidenze sperimentali replicabili; **M — Mindset & Motivation (25%)** assenza di bias commerciali (escluso ogni Grado D).

| Fonte / Riferimento Esterno | K — Knowledge (35%) | S — Skills & Methodology (40%) | M — Mindset & Motivation (25%) | Grado KSM |
| :--- | :--- | :--- | :--- | :---: |
| [**CAST — Universal Design for Learning (UDL) Guidelines 3.0**](https://udlguidelines.cast.org/) | Standard scientifico primario mondiale sull'accessibilità multimodale e digitale. | Linee guida evidence-based su feedback orientati alla padronanza e riduzione delle minacce emotive. | Organizzazione di ricerca non-profit indipendente e aperta. | **Grado A** |
| [**Education Endowment Foundation (EEF) — Digital Technology (+4m) & Feedback (+6m)**](https://educationendowmentfoundation.org.uk/education-evidence/teaching-learning-toolkit/digital-technology) | Meta-analisi indipendente su decine di sperimentazioni scolastiche controllate. | Dimostra l'efficacia dei quiz adattivi con feedback istantaneo per il recupero dell'errore in tempo reale. | Fondazione pubblica/filantropica priva di legami con editori software. | **Grado A** |
| **Mayer, R. E. & Sweller, J. — *Cognitive Load Theory & Worked Examples / Scaffolding*** | Letteratura accademica peer-reviewed fondativa sull'apprendimento multimediale guidato. | Documenta che gli indizi graduati (*scaffolding*) liberano memoria di lavoro e prevengono il blocco cognitivo. | Ricerca scientifica universitaria indipendente validata su larga scala. | **Grado A** |
| [**Google Docs Editors Help (Branching Forms)**](https://support.google.com/docs/answer/141062?hl=it) & [**MDN Web Speech API**](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) | Documentazione tecnica ufficiale di Google Workspace e degli standard web W3C/MDN. | Specifica istruzioni esatte e riproducibili per ramificazioni Forms e sintesi vocale browser `speechSynthesis`. | Documentazione tecnica aperta, gratuita e priva di lock-in proprietario a pagamento. | **Grado B** |

---
*Autore: Prof. Marco R. Cristaldi · Realizzato con il supporto dell'intelligenza artificiale Google Gemini · Corso C2110831 — L'IA per l'inclusione: officina didattica · Nodo N4b (v2 Completo con esempi)*
