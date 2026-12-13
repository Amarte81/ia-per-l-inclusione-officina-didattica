# N7 — IA Agentica Base: Google Antigravity + Google Workspace per il Kit Inclusione

> **Autore:** Prof. Marco R. Cristaldi · **Realizzato con:** Intelligenza Artificiale Google Gemini  
> **Ruolo nel corso:** CORE IA AGENTICA · **Incontro:** Incontro 4 · 21 Dicembre · **Durata:** 85 minuti  
> **Prerequisiti:** N2 (PEI/ICF) + N3 (Materiali) + N5 (Casa) + N6 o E_A — Cartella Drive `Kit_Inclusione_[Pseudonimo]` popolata (100% anonima)  
> **Strumenti:** Google Antigravity (account personale) + Plugin Drive, Docs, Gmail · **Piano B:** Google Gemini + Drive  
> **Versione:** v2 — Materiale completo multi-ordine (Infanzia, Primaria e Secondaria) con esempi su Edo e Giulia e fonti KSM

---

## 1. Perché questo argomento serve a scuola

Fa fare il salto dal **copia-incolla manuale** alla **delega controllata (*Human-in-the-loop*)**. Invece di aprire cinque file diversi e ricopiare tabelle per preparare il fascicolo di sintesi del Kit Inclusione o la comunicazione alle famiglie, affidi a un **Agente IA (Google Antigravity)** il lavoro ripetitivo di lettura, impaginazione su **Google Docs** e preparazione di una **bozza Gmail** — mantenendo sempre il docente come unico decisore prima di qualsiasi invio.

Questa dispensa usa criteri **Easy-to-Read**: frasi brevi, forma attiva, zero doppie negazioni e parole chiave in grassetto. Per la stampa usa il font **Lexend** (12–13 pt), allineamento a sinistra e interlinea 1,5.

---

## 2. Confronto PRIMA e DOPO: dal copia-incolla manuale all'Agente IA

### ❌ PRIMA — Lavoro manuale frammentato (45 minuti di impaginazione)
> Il docente apre `01_Scheda_Caso_Studio_ICF`, poi `02_Obiettivi_PEI`, poi `03a_Angolo_della_Calma` e `04_Learning_Story` (per **Edo, Infanzia 5 anni**). Copia a mano titoli, link dei QR code audio e checklist in un nuovo documento, sistema i font uno alla volta e scrive da zero l'email per spiegare tutto alla famiglia.

### ✅ DOPO — Flusso Agentico controllato con Google Antigravity (5 minuti + revisione umana)
1. **Legge la cartella anonima:** Antigravity apre `Kit_Inclusione_Edo_5anni` (o `Kit_Inclusione_Giulia_4Primaria`) su Google Drive.
2. **Crea e impagina il documento di sintesi:** genera automaticamente il Google Doc `00_Indice_e_Sintesi_Kit_Edo` in font **Lexend**, con tabella dei facilitatori per il team di sezione, indice dei materiali e istruzioni casa via QR code.
3. **Prepara la bozza Gmail (SENZA inviare!):** salva nelle Bozze di Gmail un messaggio caldo e accogliente per i genitori, pronto per essere riletto, personalizzato e spedito solo dal docente.

---

## 3. Chatbot vs Agente IA e Sorveglianza Umana (Art. 14 AI Act)

| Caratteristica | Chatbot (es. Gemini Chat) | Agente IA (Google Antigravity + Workspace) |
| :--- | :--- | :--- |
| **Cosa fa** | Risponde con testo o codice dentro la finestra di chat. | **Esegue azioni multi-step** leggendo Drive, creando Docs/Sheets e preparando bozze Gmail. |
| **Lavoro del docente** | Copia, incolla, crea file e formatta manualmente. | Scrive l'obiettivo chiaro, approva i passaggi e valida il risultato finale. |
| **Regola Privacy** | **Zero dati sensibili** (solo pseudonimi ICF). | **DOPPIA CAUTELA:** lavora **solo** sulla cartella anonima `Kit_Inclusione_[Pseudonimo]` e mai su cartelle con PEI/diagnosi reali! |
| **Controllo umano** | Legge la risposta prima di copiarla. | **Human-in-the-loop obbligatorio:** nessuna email parte in automatico e nessuna condivisione pubblica si attiva senza clic umano. |

### 📊 Perché questo metodo funziona (Evidenze scientifiche e normative)

- **Recupero di tempo educativo:** la riduzione del carico burocratico e di formattazione ripetitiva tramite flussi strutturati restituisce al docente **oltre il 60% del tempo organizzativo**, permettendo di investire più ore nella relazione diretta con i bambini e nella co-progettazione di sezione/classe.
- **Sorveglianza Umana obbligatoria (*Human Oversight*):** l'Articolo 14 dell'[AI Act europeo (Reg. UE 2024/1689)](https://eur-lex.europa.eu) e le [Linee Guida MIM sull'IA a Scuola (D.M. 166/2025)](https://www.mim.gov.it) stabiliscono che i sistemi IA in ambito educativo operano sempre sotto supervisione attiva del docente, con possibilità di verifica e blocco in ogni fase.

---

## 4. Revisione critica: Human-in-the-loop (Prima di approvare l'Agente)

| Controllo obbligatorio | Cosa verifichi prima di dare l'OK finale |
| :--- | :--- |
| **1. Perimetro cartella** | L'agente legge **solo** la cartella anonimizzata `Kit_Inclusione_[Pseudonimo]`? |
| **2. Zero invio automatico** | L'email per i genitori è salvata in **Bozze Gmail** (e mai inviata)? |
| **3. Qualità pedagogica** | Il Google Doc creato rispetta il tono accogliente, l'ordine di scuola e i criteri **Easy-to-Read**? |

---

## 5. Prompt Agentici pronti da copiare (Antigravity & Piano B)

### Prompt 1 — Flusso Agentico Antigravity + Workspace (Caso Edo 5 anni / Giulia 4ª Primaria)

```text
Opera ESCLUSIVAMENTE sulla cartella Google Drive anonimizzata "Kit_Inclusione_[Pseudonimo: es. Edo_5anni / Giulia_4Primaria]".
Non condividere alcun file esternamente e NON inviare email in automatico.
Esegui questi 4 passaggi in ordine:
1. Elenca e leggi i materiali presenti nella cartella (Scheda ICF, Obiettivi Campi di Esperienza/PEI, Albo/Storia Sociale/Scheda CPA, Learning Story o Verifica, link QR audio).
2. Crea nella stessa cartella un Google Doc formattato ad alta leggibilità intitolato "00_Indice_e_Sintesi_Kit_[Pseudonimo]" con:
   - Tabella riassuntiva dei materiali pronti;
   - Elenco dei 4 facilitatori chiave per i colleghi di sezione/classe;
   - Mini-guida di 5 righe per la famiglia (uso sereno via QR code senza account IA).
3. Salva in Gmail una BOZZA (senza destinatario reale e SENZA inviare) con tono accogliente che presenta ai genitori i materiali pronti per casa.
4. Dammi il riepilogo finale con i link diretti ai file creati per la mia revisione Human-in-the-loop.
```

### Prompt 2 — Piano B (se non colleghi l'account personale ad Antigravity: Gemini Web + Docs)

```text
[R] Agisci come coordinatore didattico esperto di inclusione nella [ordine di scuola: Infanzia / Primaria / Secondaria].
[C] Ecco i titoli e i contenuti sintetici dei materiali anonimi del mio Kit Inclusione: [incolla l'elenco dei tuoi file di N1-N6].
[O] Genera: (1) la "Scheda Sintesi del Kit" pronta da esportare in Google Docs con tabella indice e checklist facilitatori per i colleghi;
    (2) una bozza di comunicazione accogliente per la famiglia (10 righe, tono sereno, zero tecnicismi).
[V] Frasi brevi, forma attiva, parole chiave in grassetto, zero dati sensibili.
```

---

## 6. Laboratorio passo dopo passo (85 minuti)

1. **Demo live del formatore (20 min):** osservi dal vivo Google Antigravity collegato a Drive, Docs e Gmail mentre assembla il `Kit_Inclusione_Edo_5anni` e si ferma prima dell'invio.
2. **Officina pratica (65 min) — scegli il tuo percorso:**
   - **Livello Base (Piano B Gemini + Drive):** usa il **Prompt 2** in Gemini, esporta `00_Indice_e_Sintesi_Kit` in Google Docs dentro la tua cartella Drive e salva la bozza di comunicazione.
   - **Livello Intermedio (Antigravity guidato):** collega il tuo account Google personale ai plugin **Drive, Docs e Gmail** su Antigravity, lancia il **Prompt 1** sulla tua cartella anonima e revisiona i file generati.
   - **Livello Avanzato:** chiedi ad Antigravity di applicare anche il font **Lexend** e l'auto-adattamento delle tabelle nel Google Doc appena creato, poi passa a **`E_D`** per creare una Skill di dipartimento.

---

## 7. Checklist di verifica finale

- [ ] Ho verificato che nella cartella letta dall'agente siano presenti **zero dati sensibili** (Art. 9 GDPR).
- [ ] Ho generato il Google Doc `00_Indice_e_Sintesi_Kit_[Pseudonimo]` (con Antigravity o Piano B).
- [ ] Ho controllato personalmente il documento e la **bozza Gmail** applicando la regola *Human-in-the-loop*.
- [ ] Il mio Kit Inclusione è completo e pronto per lo **Showcase finale (`N8`)**.

---

## 8. Valutazione delle Fonti secondo il Criterio KSM

| Fonte / Riferimento Esterno | K — Knowledge (35%) | S — Skills & Methodology (40%) | M — Mindset & Motivation (25%) | Grado KSM |
| :--- | :--- | :--- | :--- | :---: |
| **[Unione Europea — AI Act (Reg. UE 2024/1689, Art. 14 Sorveglianza Umana)](https://eur-lex.europa.eu)** | Regolamento europeo primario vincolante sull'Intelligenza Artificiale e sugli ambiti ad alto impatto educativo. | Definisce obblighi precisi di supervisione umana (*Human Oversight*), trasparenza e intervento di arresto dell'operatore. | Tutela giuridica imparziale dei diritti fondamentali dei cittadini e dei minori. | **Grado A** |
| **[Garante Privacy — GDPR Art. 9](https://www.garanteprivacy.it) & [MIM Linee Guida IA a Scuola (D.M. 166/2025)](https://www.mim.gov.it)** | Fonti regolatorie nazionali primarie per dati sanitari/educativi e uso dell'IA nelle istituzioni scolastiche. | Protocolli verificabili di minimizzazione, anonimizzazione e responsabilità professionale del docente. | Massima autorevolezza pubblica e neutralità istituzionale. | **Grado A** |
| **[Google Antigravity & Google Workspace Plugins Documentation](https://support.google.com/a/topic/9196)** | Documentazione tecnica ufficiale su plugin Drive, Docs, Gmail e flussi operativi controllati. | Procedure riproducibili passo-passo per automazioni documentali sicure e gestione bozze. | Fonte tecnica ufficiale triangolata con i vincoli normativi di Grado A. | **Grado B** |

---
*Autore: Prof. Marco R. Cristaldi · Realizzato con il supporto dell'intelligenza artificiale Google Gemini · Corso C2110831 — L'IA per l'inclusione: officina didattica · Nodo N7 (v2 Completo multi-ordine con fonti KSM)*
