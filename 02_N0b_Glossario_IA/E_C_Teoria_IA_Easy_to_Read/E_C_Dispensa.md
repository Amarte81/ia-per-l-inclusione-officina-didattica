# E_C — Introduzione Teorica all'IA Illustrata (Easy-to-Read)

> **Autore:** Prof. Marco R. Cristaldi · **Realizzato con:** Intelligenza Artificiale Google Gemini  
> **Ruolo nel corso:** FOGLIA FACOLTATIVA (EXTRA C) · **Incontro:** Incontro 1 · 10 Dicembre · **Durata:** 50 minuti  
> **Prerequisiti:** N0b (Glossario Essenziale IA)  
> **Strumenti:** Dispensa illustrata Easy-to-Read, carte cartacee per gioco unplugged, Google Gemini  
> **Versione:** v2 — Materiale completo multi-ordine (Infanzia, Primaria e Secondaria I grado) con fonti KSM

---

## 1. Perché questo argomento serve a scuola

Spiega **come funziona l'Intelligenza Artificiale "sotto il cofano"** senza formule matematiche complicate. Offre analogie chiare che il docente usa prima per orientarsi e poi per fare educazione digitale attiva in classe.

Questa dispensa usa criteri **Easy-to-Read**: frasi brevi, forma attiva, zero doppie negazioni e parole chiave in grassetto. Per la stampa usa il font **Lexend** (12–13 pt), allineamento a sinistra e interlinea 1,5.

---

## 2. Confronto PRIMA e DOPO: spiegare il Machine Learning senza spaventare

### PRIMA — Spiegazione tecnica che crea distanza

> *"Un modello di Machine Learning ottimizza una funzione di perdita tramite discesa del gradiente su uno spazio vettoriale ad alta dimensionalità."*

**Perché crea barriere:**
- Usa parole tecniche lontane dalla vita di sezione e di classe.
- Fa sembrare l'IA una scatola magica riservata agli ingegneri.

### DOPO — Spiegazione Easy-to-Read riusabile anche alla Primaria (Gioco delle Foglie)

> *"Immagina un tavolo con 20 **foglie** e 20 **sarcofagi/sassi** (o forme geometriche). Un programma classico segue una **regola rigida** scritta a mano: 'Se è verde e sottile, mettila a destra'. Il **Machine Learning** invece osserva tanti **esempi** mostrati dal docente e scopre da solo le somiglianze. Più esempi giusti vede, più diventa bravo a riconoscere una foglia nuova!"*

**Perché funziona subito (anche con Edo, 5 anni, e Samira, 6 anni):**
- Trasforma un concetto astratto in un **gioco concreto sul tappeto**.
- Mostra subito perché gli **esempi sbagliati o parziali** creano errori (*bias*).

---

## 3. Le 4 tappe dell'IA: dalle regole fisse agli Agenti

### 3.1 Dai Sistemi a Regole al Machine Learning

| Fase dell'IA | Come lavora (in 1 frase semplice) | Metafora di scuola |
| :--- | :--- | :--- |
| **1. Sistemi a Regole (Sistemi Esperti)** | Esegue solo istruzioni fisse del tipo *"SE succede A, ALLORA fai B"*. | Un semaforo o una ricetta rigida che cambia solo se la riscrivi tu. |
| **2. Machine Learning** | Impara schemi osservando molti **esempi** già etichettati. | Un bambino che vede 30 foto di cani e gatti e poi riconosce un cane nuovo. |
| **3. Reti Neurali e IA Generativa (LLM)** | Calcola quale parola o pixel ha più probabilità di continuare bene il discorso. | Un narratore velocissimo che ha letto migliaia di libri e inventa testi nuovi. |
| **4. Agente IA (es. Google Antigravity)** | Unisce il linguaggio alla capacità di **usare strumenti reali** (Drive, Docs, Gmail) su delega. | Un assistente operativo che prepara le cartelle e aspetta la tua firma finale. |

### 3.2 Perché l'IA generativa inventa errori (Allucinazioni e Bias)

- Un **LLM** (*Large Language Model*) prevede la parola più probabile, **privo di coscienza e comprensione reale del mondo**.
- Se gli manca un dato sicuro, completa comunque la frase con tono convincente (**allucinazione**).
- Se nei testi di addestramento mancano esempi inclusivi, l'IA può riprodurre stereotipi (**bias**).
- Per questo in didattica speciale il docente resta sempre **Human-in-the-loop** e usa **NotebookLM** quando serve fedeltà al 100% ai propri materiali.

### 📊 Perché questo metodo funziona (Evidenze scientifiche di efficacia)

- **Principio di Segmentazione e Analogia Visiva:** nella teoria dell'apprendimento multimediale di [Richard Mayer (Multimedia Learning)](https://www.cambridge.org), spezzare un tema complesso in passi brevi legati a esempi concreti migliora la comprensione profonda con un **Effect Size superiore a `d = 0,79`**.
- **Riduzione del carico cognitivo estraneo:** la ricerca di [John Sweller (Cognitive Load Theory)](https://www.sciencedirect.com) dimostra che sostituire il gergo astratto con esempi lavorati e metafore familiari libera memoria di lavoro e accelera il trasferimento pratico.
- **Alfabetizzazione critica all'IA:** le linee guida [UNESCO sull'IA Generativa in Educazione](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research) indicano che capire i limiti probabilistici dei modelli riduce la fiducia cieca e rafforza il giudizio pedagogico del docente.

---

## 4. Revisione critica: Human-in-the-loop

Quando chiedi a Gemini una metafora o un gioco teorico per i tuoi alunni, controlla sempre:

| Azione | Cosa controlli nella bozza di Gemini |
| :--- | :--- |
| **✅ Tenere** | Analogie concrete legate a oggetti di classe (foglie, carte, mattoncini, trenini) e passi brevi. |
| **✏️ Riscrivere** | Frasi che attribuiscono emozioni o intenzioni umane all'IA (*"il computer pensa / decide da solo"*). |
| **🗑️ Scartare** | Spiegazioni matematiche fuori età o riferimenti a strumenti non adatti ai minori di 14 anni. |

---

## 5. Prompt R.C.O.V. pronti da copiare

### Prompt Master — Spiegare come funziona l'IA ai propri alunni (3–14 anni)

```text
[R] Agisci come esperto di didattica inclusiva ed educazione digitale nella [ordine di scuola: Infanzia 5 anni / Primaria / Secondaria di I grado].
[C] Voglio spiegare il concetto di [concetto: es. come impara il Machine Learning / perché l'IA può fare errori / differenza tra Chatbot e Agente] a una classe con alunni BES e L2.
[O] Crea: (1) una metafora concreta della vita quotidiana; (2) un mini-gioco unplugged da 10 minuti senza schermo usando carte o oggetti di classe; (3) 3 domande finali di riflessione semplice.
[V] Usa frasi di massimo 12 parole, forma attiva, parole chiave in grassetto ed evita qualsiasi termine inglese non spiegato.
```

### Prompt su Caso-Guida — Gioco unplugged per Samira (6 anni) ed Edo (5 anni)

```text
[R] Agisci come docente esperto di didattica ludica inclusiva per la fascia 5–7 anni.
[C] Profilo anonimo: sezione eterogenea con un bambino appassionato di numeri e sequenze ordinate e una bambina con italiano L2 emergente.
[O] Progetta il gioco unplugged "Il Robot che impara a smistare le carte" (10 minuti sul tappeto):
    (1) 8 carte con animali e numeri semplici; (2) 3 regole facili per mostrare come il robot impara dagli esempi e cosa succede se diamo un esempio sbagliato.
[V] Frasi brevi di massimo 10 parole, tono giocoso e concreto, zero schermi.
```

---

## 6. Laboratorio passo dopo passo (35 minuti)

1. **Livello Base:** scegli uno dei 4 concetti chiave (*Regole vs Machine Learning*, *Allucinazione*, *Bias*, *Chatbot vs Agente*) e genera con Gemini una metafora di 4 righe per la tua fascia d'età.
2. **Livello Intermedio:** progetta un mini-gioco unplugged da 10 minuti sul tappeto o al banco per mostrare agli alunni perché l'IA sbaglia quando riceve pochi esempi.
3. **Livello Avanzato:** prepara una scheda Easy-to-Read da 1 pagina (in Google Docs, font **Lexend**) intitolata *"Come funziona l'IA — Guida per la mia classe"* da condividere con colleghi o genitori.

---

## 7. Checklist di verifica finale

- [ ] Distingo con chiarezza **Sistemi a Regole**, **Machine Learning**, **IA Generativa** e **Agenti IA**.
- [ ] So spiegare in modo semplice perché nascono **allucinazioni** e **bias**.
- [ ] Ho progettato almeno una metafora o un gioco concreto tarato sulla mia fascia d'età (Infanzia, Primaria o Secondaria).
- [ ] Evito sempre di descrivere l'IA come un soggetto che "pensa" o "prova emozioni".

---

## 8. Valutazione delle Fonti secondo il Criterio KSM

Tutte le fonti di questa dispensa sono selezionate secondo il **Criterio KSM** (**K**nowledge 35% · **S**kills & Methodology 40% · **M**indset & Motivation 25%), escludendo ogni fonte di Grado D.

| Fonte / Riferimento Esterno | K — Knowledge (35%) | S — Skills & Methodology (40%) | M — Mindset & Motivation (25%) | Grado KSM |
| :--- | :--- | :--- | :--- | :---: |
| **[UNESCO — Guidance for Generative AI in Education and Research](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research)** | Organizzazione internazionale primaria per l'educazione; guida autorevole e aggiornata su IA generativa a scuola. | Quadro metodologico strutturato su alfabetizzazione critica all'IA, limiti dei modelli e tutela dei minori. | Neutralità istituzionale globale priva di interessi commerciali; pieno consenso internazionale. | **Grado A** |
| **[Richard Mayer — Multimedia Learning (Cambridge Univ. Press)](https://www.cambridge.org) & Sweller (Cognitive Load Theory)** | Letteratura scientifica fondativa delle scienze cognitive dell'apprendimento multimediale. | Sintesi sperimentale replicata su *Segmenting Principle* (`d ≈ 0,79`) e riduzione del carico cognitivo estraneo. | Consenso accademico internazionale peer-reviewed libero da conflitti di interesse. | **Grado A** |
| **[Inclusion Europe — Standard Easy-to-Read](https://www.inclusion-europe.eu/easy-to-read/)** | Standard europeo di riferimento per testi ad alta accessibilità cognitiva e linguistica. | Regole redazionali concrete, verificabili e validate con persone con disabilità intellettiva. | Finalità puramente inclusiva e non commerciale, riconosciuta a livello europeo. | **Grado A** |
| **[Google AI — Generative AI & LLM Documentation](https://ai.google.dev/gemini-api/docs)** | Documentazione tecnica primaria ufficiale sul funzionamento dei modelli Gemini e dell'IA multimodale. | Spiegazioni tecniche riproducibili su token, finestre di contesto e generazione probabilistica. | Fonte del produttore usata per chiarezza tecnica e triangolata con UNESCO e letteratura accademica. | **Grado B** |

---
*Autore: Prof. Marco R. Cristaldi · Realizzato con il supporto dell'intelligenza artificiale Google Gemini · Corso C2110831 — L'IA per l'inclusione: officina didattica · Nodo E_C (v2 Completo con esempi e fonti KSM)*
