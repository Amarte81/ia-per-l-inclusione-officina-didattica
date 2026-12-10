# N1 — Prompt Engineering Inclusivo (R.C.O.V.) e Scheda Caso-Studio ICF

> **Autore:** Prof. Marco R. Cristaldi · **Realizzato con:** Intelligenza Artificiale Google Gemini  
> **Ruolo nel corso:** OBBLIGATORIO · **Incontro:** Incontro 1 · 10 Dicembre · **Durata:** 1h 40 minuti (Lab 1: 50 min + Lab 2: 50 min)  
> **Prerequisiti:** N0 (Privacy ICF) + N0b (Glossario Essenziale IA)  
> **Strumenti:** Google Gemini (Web o App), Google Drive, Google Docs  
> **Versione:** v2 — Materiale completo con esempi operativi per l'aula

---

## 1. Perché questo argomento serve a scuola

Trasforma richieste generiche in materiali didattici precisi e inclusivi. Costruisce la **Scheda Caso-Studio anonimizzata** che alimenta tutti i laboratori successivi del corso.

Questa dispensa usa criteri **Easy-to-Read**: frasi brevi, forma attiva e parole chiave in grassetto. Per la stampa usa il font **Lexend** (12–13 pt), allineamento a sinistra e interlinea 1,5.

---

## 2. Confronto PRIMA e DOPO: perché i prompt brevi deludono

Osserva cosa succede su **Google Gemini** con lo stesso argomento (**La fotosintesi clorofilliana**, Scienze 2ª media).

### PRIMA — Prompt generico (da evitare)

```text
Spiega la fotosintesi clorofilliana in modo semplice per un ragazzo con sostegno.
```

**Risultato tipico (deludente):**

> *"La fotosintesi clorofilliana è il processo biochimico attraverso il quale gli organismi vegetali autotrofi convertono l'energia luminosa solare in energia chimica, sintetizzando glucosio a partire da anidride carbonica e acqua assorbite dall'ambiente circostante, con conseguente rilascio di ossigeno nell'atmosfera."*

**Perché questo testo crea barriere:**
- Un solo periodo da **42 parole**, faticoso per la memoria di lavoro.
- Termini astratti e difficili (*autotrofi, biochimico, sintetizzando*).
- Gemini ignora la classe, le barriere e gli interessi dello studente.

### DOPO — Prompt strutturato con metodo R.C.O.V.

```text
[R] Agisci come docente di sostegno esperto nella [ordine di scuola: Infanzia / Primaria / Secondaria di I grado].
[C] Profilo anonimo: Studente M. (2ª media). Punti di forza: memoria uditiva e passione per il calcio.
    Barriere: fatica con testi lunghi e parole astratte. Facilitatori: frasi brevi ed esempi concreti.
[O] Spiega la fotosintesi clorofilliana in 5 brevi punti chiari e aggiungi 1 esempio sportivo.
[V] Usa frasi di massimo 12 parole, forma attiva e parole chiave in grassetto. Evita doppie negazioni.
```

**Risultato inclusivo reale (pronto per il banco):**

> **La fotosintesi clorofilliana in 5 passi**
> 1. Le **piante** preparano da sole il proprio cibo dentro le **foglie**.
> 2. Le radici bevono **acqua** dal terreno.
> 3. Le foglie prendono **luce del sole** e **anidride carbonica** dall'aria.
> 4. La **clorofilla** trasforma questi ingredienti in **zuccheri** per nutrire la pianta.
> 5. Alla fine le foglie liberano **ossigeno** pulito nell'aria.
>
> **Esempio del calcio:** la foglia lavora come la cucina dello spogliatoio. Mescola acqua e luce per preparare la merenda energetica della squadra!

---

## 3. Il Metodo R.C.O.V. in 4 passi (con esempi pronti)

Ogni buon prompt inclusivo contiene **4 blocchi ordinati**:

| Blocco | Cosa definisce | Esempi pronti da riutilizzare |
| :--- | :--- | :--- |
| **R — Ruolo** | La competenza che assegni a Gemini. | *"Agisci come docente di sostegno (Infanzia / Primaria / Secondaria)"* · *"Agisci come esperto di italiano L2"* · *"Agisci come progettista di prove accessibili"*. |
| **C — Contesto ICF** | Il profilo anonimo dell'alunno e l'argomento. | Classe, **punti di forza**, **interessi**, **barriere**, **facilitatori** e il testo di partenza. |
| **O — Obiettivo** | Il prodotto esatto che vuoi ricevere. | *"Scrivi 5 concetti chiave"* · *"Crea un glossario di 4 parole"* · *"Scomponi la consegna in 4 passi numerati"*. |
| **V — Vincoli** | Le regole di stile **Easy-to-Read** e il formato. | *"Frasi di max 12 parole"* · *"Forma attiva"* · *"Parole chiave in grassetto"* · *"Formato tabella a 2 colonne"*. |

### L'arma segreta: l'iterazione in 2 messaggi (Prompt Chaining)

La prima risposta di Gemini è una **bozza**. Un secondo messaggio breve migliora subito il risultato.

**Esempio reale di 2° messaggio (rifinitura critica):**

```text
Grazie, i 5 punti funzionano bene.
Però la frase 3 contiene ancora una parola difficile ("anidride carbonica").
Spiega quella parola con una breve parentesi facile.
Aggiungi poi 2 domande Vero/Falso di controllo con una frase di incoraggiamento.
```

> **Tip Smartphone (input vocale):** tocca l'icona del **microfono** nell'app Gemini e detta il prompt R.C.O.V. a voce naturale. In 20 secondi ottieni la scheda completa.

---

## 4. Tre Prompt R.C.O.V. completi pronti da testare

Scegli uno dei tre casi-esempio qui sotto e copialo in **Google Gemini** durante il Laboratorio 1.

### Esempio 1 — Caso A ("Marco", 2ª media · Scienze)

```text
[R] Agisci come docente di sostegno esperto nella [ordine di scuola: Infanzia / Primaria / Secondaria di I grado].
[C] Profilo anonimo: Studente M. (2ª media). Punti di forza: socievolezza, buona memoria uditiva, passione per il calcio.
    Barriere: fatica nella comprensione di testi lunghi e nella memoria di lavoro.
    Facilitatori: frasi corte, esempi concreti, schemi audio.
[O] Spiega la fotosintesi clorofilliana in 5 brevi punti chiari + 1 paragone legato al calcio.
[V] Usa frasi di massimo 12 parole, forma attiva e parole chiave in grassetto. Evita doppie negazioni.
```

### Esempio 2 — Caso B ("Sofia", 1ª media · Storia)

```text
[R] Agisci come docente di sostegno esperto in didattica strutturata per lo spettro autistico (scuola media).
[C] Profilo anonimo: Studente S. (1ª media). Punti di forza: ottima memoria visiva, precisione, passione per il disegno.
    Barriere: ansia davanti a compiti aperti o consegne vaghe.
    Facilitatori: passi numerati, schemi visivi, tono calmo e prevedibile.
[O] Prepara una scheda su "La civiltà dei Sumeri" divisa in:
    (1) 4 punti numerati ordinati nel tempo;
    (2) una tabella "Cosa inventano | A cosa serve";
    (3) 1 mini-attività di disegno guidato con 3 istruzioni esatte.
[V] Frasi brevi e letterali (evita metafore ambigue), forma attiva, parole chiave in grassetto.
```

### Esempio 3 — Caso C ("Youssef", 3ª media · Storia per Esame di Stato)

```text
[R] Agisci come docente di sostegno esperto di italiano L2 (livello A2) e ADHD nella scuola media.
[C] Profilo anonimo: Studente Y. (3ª media). Punti di forza: intuito logico, ottima abilità digitale.
    Barriere: lessico disciplinare italiano L2 (livello A2), calo di attenzione su pagine dense.
    Facilitatori: parole-gancio, elenchi brevi, glossario di termini chiave.
[O] Riassumi le 3 cause principali della Seconda Guerra Mondiale per preparare il colloquio d'Esame.
    Aggiungi una tabella con 4 parole-gancio e un glossario semplice di 4 parole difficili.
[V] Usa italiano chiaro livello A2, frasi di massimo 12 parole, forma attiva e parole chiave in grassetto.
```

---

## 5. Dai prompt ripetuti alle Skills: salvare le regole una volta sola

### Il problema dei prompt ripetuti

- Ogni settimana ripeti gli stessi vincoli **[V]**: font **Lexend**, frasi brevi, forma attiva, **privacy ICF**.
- Ricopiare istruzioni lunghe ogni volta fa perdere tempo prezioso.
- A volte dimentichi una regola importante nel testo del prompt.

### Cos'è una Skill (e perché potenzia il metodo R.C.O.V.)

- Una **Skill** è un piccolo manuale di istruzioni fisse salvato nell'IA (nelle **Skills** di **Google Antigravity** oppure nei **Gem** di **Google Gemini**).
- Scrivi una sola volta i tuoi **Vincoli [V]** Easy-to-Read e le regole di **Privacy ICF**.
- Quando chiedi un materiale didattico, l'IA legge la **Skill** in automatico.
- Ogni scheda esce subito coerente con i tuoi standard inclusivi.
- Puoi condividere la stessa **Skill** con tutto il **dipartimento di sostegno**.

### Esempio pronto di Skill riutilizzabile (`sostegno-easy-to-read`)

```text
Nome Skill: sostegno-easy-to-read
Regole fisse da applicare sempre:
- Usa criteri Easy-to-Read: frasi di max 12-15 parole, forma attiva e parole chiave in grassetto.
- Evita doppie negazioni e termini astratti non spiegati.
- Rispetta la Privacy ICF: usa solo pseudonimi e profili funzionali (zero dati sensibili).
- Proponi sempre alla fine un glossario di 3-4 parole difficili e 2 domande di controllo.
```

> **Collegamento nel corso:** nell'Incontro 4 (nodo **`E_D` — Deep-Dive Antigravity**) trasformerai questa Skill in un file `SKILL.md` collegato al flusso automatico **Drive → Docs → Sheets**.

---

## 6. Laboratorio 2 — Cartella Google Drive e Scheda Caso-Studio ICF

Questa scheda è il **motore del corso**: la riuserai negli Incontri 2, 3 e 4 (incluso il flusso agentico con **Google Antigravity**).

### Struttura della cartella su Google Drive

Crea nella tua area Google Drive una cartella chiamata `Kit_Inclusione_[Pseudonimo]` (esempio: `Kit_Inclusione_Marco`). Dentro salverai progressivamente i file numerati:

1. `01_Scheda_Caso_Studio_ICF` *(creata oggi)*
2. `02_Obiettivi_PEI_e_Rubrica` *(Incontro 2)*
3. `03_Materiali_Adattati_Multimodali` *(Incontro 2)*
4. `04_Verifica_Inclusiva_e_Quiz` *(Incontro 3)*
5. `05_Audio_NotebookLM_e_Guida_Famiglia` *(Incontri 3–4)*

### Template vuoto da copiare in Google Docs (`01_Scheda_Caso_Studio_ICF`)

```text
SCHEDA CASO-STUDIO ANONIMIZZATA (OTTICA ICF)
============================================
1. Pseudonimo e classe: [es. Studente M., 2ª media — evita nomi e sezioni]
2. Disciplina e argomento (UDA): [es. Scienze — La fotosintesi clorofilliana]
3. Punti di forza e interessi: [es. memoria uditiva, socievolezza, calcio, video brevi]
4. Barriere principali: [es. comprensione testi lunghi, memoria di lavoro, ansia]
5. Facilitatori efficaci: [es. frasi brevi, grassetto, mappe visive, audio di ripasso]
6. Contesto di studio a casa: [dispositivi disponibili + livello di supporto familiare]
7. Obiettivo prioritario del Kit Inclusione: [cosa vuoi portare subito in classe a gennaio]
```

---

## 7. Tre Schede Caso-Studio già compilate (pronte per Livello Base)

Se oggi preferisci lavorare su un profilo-esempio, copia integralmente una di queste 3 schede nel tuo Google Doc `01_Scheda_Caso_Studio_ICF`.

### Caso A — "Marco" (2ª media · Scienze / Storia)

- **Pseudonimo e classe:** Studente M. ("Marco"), 2ª media (12 anni).
- **Disciplina e UDA:** Scienze — *La fotosintesi clorofilliana* (oppure Storia — *La Rivoluzione Industriale*).
- **Punti di forza e interessi:** ragazzo socievole, ottima memoria uditiva, grande passione per il calcio e i video brevi.
- **Barriere principali:** fragilità nella comprensione di testi scritti lunghi e nella memoria di lavoro; si scoraggia davanti a pagine dense.
- **Facilitatori efficaci:** testi brevi Easy-to-Read (frasi da 10–12 parole), glossario con esempi concreti, mappe sintetiche e **audio-podcast** da ascoltare.
- **Contesto di studio a casa:** usa lo smartphone dei genitori; la famiglia ha poco tempo pomeridiano per seguirlo.
- **Obiettivo prioritario del Kit:** testo super-semplificato + glossario + podcast audio da **NotebookLM** accessibile via QR code + verifica differenziata.

### Caso B — "Sofia" (1ª media · Storia / Geografia)

- **Pseudonimo e classe:** Studente S. ("Sofia"), 1ª media (11 anni).
- **Disciplina e UDA:** Storia — *Le civiltà dei fiumi: i Sumeri*.
- **Punti di forza e interessi:** eccellente memoria visiva, grande precisione, passione per il disegno e le tabelle ordinate.
- **Barriere principali:** forte ansia da prestazione davanti a domande aperte, consegne vaghe o cambiamenti improvvisi di attività.
- **Facilitatori efficaci:** consegne scomposte in passi numerati, tabelle chiare, supporti visivi e linguaggio letterale e rassicurante.
- **Contesto di studio a casa:** dispone di un PC condiviso con genitori molto collaborativi e presenti.
- **Obiettivo prioritario del Kit:** schede strutturate a passi numerati + mappa visiva + verifica equipollente chiara + **Gem Tutor Socratico** con guida genitori.

### Caso C — "Youssef" (3ª media · Storia / Esame di Stato)

- **Pseudonimo e classe:** Studente Y. ("Youssef"), 3ª media (13 anni).
- **Disciplina e UDA:** Storia — *La Seconda Guerra Mondiale* (preparazione colloquio Esame di Stato).
- **Punti di forza e interessi:** rapido intuito logico, ottima dimestichezza con tablet e PC, ama le sfide interattive brevi.
- **Barriere principali:** italiano L2 (livello A2, in Italia da 18 mesi) e fatica a mantenere l'attenzione su spiegazioni lunghe (profilo attentivo fragile).
- **Facilitatori efficaci:** alta leggibilità, glossario di termini disciplinari, **flashcard interattive** a piccoli blocchi, scalette con parole-gancio per l'orale.
- **Contesto di studio a casa:** smartphone personale + tablet di casa; studia in autonomia con i fratelli maggiori.
- **Obiettivo prioritario del Kit:** sintesi L2 ad alta leggibilità + flashcard HTML con **Gemini Canvas** + scaletta semi-muta per il colloquio d'Esame.

---

## 8. Laboratorio guidato a 3 livelli (scegli il tuo passo)

| Livello | Cosa fai oggi in aula (Lab 1 + Lab 2) |
| :--- | :--- |
| **Livello Base** | Scegli uno dei 3 casi-esempio (Marco, Sofia o Youssef), copialo in Docs su Drive e testa il relativo prompt **R.C.O.V.** in Gemini. |
| **Livello Intermedio** | Compila la **Scheda Caso-Studio ICF** di un tuo alunno reale (100% anonima) e scrivi il tuo primo prompt **R.C.O.V.** su un argomento della tua classe. |
| **Livello Avanzato** | Crea la scheda anonima del tuo alunno, testa il prompt **R.C.O.V.** ed esegui **2 iterazioni critiche** (Prompt Chaining) per affinare leggibilità e domande di controllo. |

### Passi operativi in ordine

1. **Test R.C.O.V. (25 min):** invia a Gemini prima un prompt vago, poi un prompt **R.C.O.V.** e confronta la differenza di qualità.
2. **Cartella Drive (10 min):** crea `Kit_Inclusione_[Pseudonimo]` sul tuo Google Drive.
3. **Scheda ICF (25 min):** crea il Google Doc `01_Scheda_Caso_Studio_ICF` e compilalo (10–15 righe).
4. **Controllo incrociato privacy (10 min):** scambia lo schermo con il collega di banco e verifica la totale assenza di dati identificativi.

---

## 9. Zaino per l'Incontro 2 (14 Dicembre) e Checklist finale

### Cosa portare al prossimo incontro (14 Dicembre · 4 ore)

- Il tuo **PC portatile** carico (e caricabatterie).
- Accesso pronto alla tua cartella Google Drive `Kit_Inclusione_[Pseudonimo]`.
- **1 testo reale** della tua disciplina (1–2 pagine di libro, PDF o foto nitida, privo di nomi) da adattare in laboratorio.

### Checklist di verifica finale del nodo N1

- [ ] Ho confrontato un prompt generico con un prompt strutturato **R.C.O.V.** su Gemini.
- [ ] So usare i 4 blocchi **Ruolo, Contesto ICF, Obiettivo, Vincoli** (e una 2ª iterazione di rifinitura).
- [ ] Capisco cos'è una **Skill** per salvare una volta sola le mie regole Easy-to-Read e Privacy ICF.
- [ ] Ho creato la cartella Google Drive `Kit_Inclusione_[Pseudonimo]`.
- [ ] Ho salvato il file `01_Scheda_Caso_Studio_ICF` completamente anonimizzato e validato dal collega/formatore.

---
*Autore: Prof. Marco R. Cristaldi · Realizzato con il supporto dell'intelligenza artificiale Google Gemini · Corso C2110831 — L'IA per l'inclusione: officina didattica · Nodo N1 (v2 Completo con esempi e Skills)*
