# E_D — Deep-Dive Antigravity, Skill di Dipartimento e Monitoraggio ICF su Sheets

> **Autore:** Prof. Marco R. Cristaldi · **Realizzato con:** Intelligenza Artificiale Google Gemini  
> **Ruolo nel corso:** BIVIO 3B (AVANZATO — DIPARTIMENTO INCLUSIONE) · **Incontro:** Incontro 4 · 21 Dicembre · **Durata:** 120 minuti  
> **Prerequisiti:** N7 (IA Agentica Base) + sezione Skills di N1  
> **Strumenti:** Google Antigravity (`SKILL.md`) + Plugin Drive, Docs e Google Sheets  
> **Versione:** v2 — Materiale completo multi-ordine (Infanzia, Primaria e Secondaria) con Skill condivisa e monitoraggio ICF + fonti KSM

---

## 1. Perché questo argomento serve a scuola

Trasforma il lavoro del singolo docente in una **risorsa riutilizzabile per l'intero Dipartimento di Sostegno e i Team di Sezione/Classe**. Costruisci una **Skill permanente (`SKILL.md`)** che incorpora le regole Easy-to-Read, i 5 Campi di Esperienza e la Privacy ICF, e colleghi un flusso automatico **Drive → Docs → Google Sheets** per monitorare i progressi osservativi in modo anonimizzato in vista dei GLO.

Questa dispensa usa criteri **Easy-to-Read**: frasi brevi, forma attiva, zero doppie negazioni e parole chiave in grassetto. Per la stampa usa il font **Lexend** (12–13 pt), allineamento a sinistra e interlinea 1,5.

---

## 2. Confronto PRIMA e DOPO: dal prompt copiato ogni volta alla Skill di Dipartimento

### ❌ PRIMA — Regole sparse e monitoraggio su fogli volanti
> Ogni collega riscrive da capo le istruzioni su font Lexend, lunghezza delle frasi e privacy ICF. Prima del GLO intermedio servono ore per rileggere appunti cartacei sparsi e capire quante volte un facilitatore ha funzionato davvero.

### ✅ DOPO — `SKILL.md` multi-ordine + Registro ICF automatico su Google Sheets
1. **Skill permanente (`sostegno-easy-to-read-istituto`):** salvata in Google Antigravity (o condivisa su Drive), applica in automatico frasi brevi, forma attiva, taratura sull'ordine scolastico (`Infanzia / Primaria / Secondaria`) e controllo privacy a ogni richiesta.
2. **Flusso Drive → Docs → Sheets (100% anonimizzato):** l'agente legge le osservazioni settimanali della cartella `Kit_Inclusione_Edo_5anni` (o `Kit_Inclusione_Giulia_4Primaria`) e aggiorna una tabella ordinata su **Google Sheets** con: *Data · Campo di Esperienza/Disciplina · Obiettivo · Facilitatore usato · Livello autonomia (1–4)*.

---

## 3. Anatomia di una Skill (`SKILL.md`) per il Dipartimento Inclusione

Una **Skill** (introdotta a livello base nel nodo **`N1`**) è un semplice file di testo Markdown con intestazione YAML e regole chiare che l'agente legge automaticamente prima di lavorare:

```markdown
---
name: inclusione-istituto-3-14
description: Genera materiali inclusivi Easy-to-Read, Learning Stories, schede CPA e rubriche KSM per Infanzia, Primaria e Secondaria rispettando la Privacy ICF.
---
# Regole fisse del Dipartimento Inclusione
1. PRIVACY: rifiuta nomi reali, sezioni o codici clinici; usa solo pseudonimi e profili ICF.
2. ORDINE DI SCUOLA: chiedi o adatta sempre a Infanzia (Campi di Esperienza, frasi max 8-10 parole), Primaria (Lexend, approccio CPA, giudizi formativi) o Secondaria (UDL LOTS-HOTS).
3. STILE EASY-TO-READ: forma attiva, zero doppie negazioni, parole chiave in grassetto.
4. HUMAN-IN-THE-LOOP: non inviare mai email o condividere file senza approvazione esplicita del docente.
```

### 📊 Perché questo metodo funziona (Evidenze scientifiche e normative)

- **Continuità collegiale e decisioni nei GLO:** il [D.I. 182/2020 e D.I. 153/2023 sul Nuovo PEI](https://www.mim.gov.it) richiedono una verifica periodica fondata su indicatori osservabili e sull'efficacia reale dei facilitatori ambientali. Standardizzare il monitoraggio su griglie chiare e condivise riduce la variabilità tra docenti e rende i GLO più concreti e partecipati.
- **Sorveglianza Umana (Art. 14 AI Act):** codificare regole esplicite di sicurezza e blocco in una `SKILL.md` rende trasparente e verificabile il comportamento dell'agente IA in tutto l'istituto.

---

## 4. Prompt Agentici pronti da copiare

### Prompt 1 — Creare la Skill di Dipartimento in Antigravity

```text
Crea una nuova Skill riutilizzabile chiamata "inclusione-istituto-3-14" per il nostro dipartimento di sostegno (Infanzia, Primaria e Secondaria di I grado).
Inserisci nel file SKILL.md:
(1) Protocollo obbligatorio Privacy ICF (Art. 9 GDPR);
(2) Regole linguistiche Easy-to-Read calibrate per fascia d'età (3-6, 6-11, 11-14 anni);
(3) Template rapidi per: Storia Sociale/Angolo della Calma, Storia-Problema CPA, Learning Story e Verifica UDL;
(4) Obbligo Human-in-the-loop prima di ogni condivisione o bozza email.
Mostrami la bozza della Skill per la mia approvazione prima di salvarla.
```

### Prompt 2 — Flusso Multi-App Drive → Docs → Google Sheets (Monitoraggio ICF Anonimizzato)

```text
Opera SOLO sulla cartella Drive anonimizzata "Kit_Inclusione_[Pseudonimo: es. Edo_5anni / Giulia_4Primaria]".
1. Leggi gli obiettivi di "02_Obiettivi_PEI_e_Rubrica" e le osservazioni anonime salvate nella cartella.
2. Crea nella stessa cartella un foglio Google Sheets intitolato "07_Monitoraggio_ICF_[Pseudonimo]" con queste colonne:
   Data | Campo di Esperienza o Disciplina | Obiettivo Osservabile | Facilitatore Applicato | Livello Autonomia (1-4) | Nota per il GLO.
3. Popola le prime 4 righe di esempio coerenti con i documenti letti e aggiungi una formula MEDIA sul Livello Autonomia.
4. Riportami il link diretto del foglio Sheets per la mia verifica Human-in-the-loop.
```

---

## 5. Laboratorio avanzato (120 minuti)

1. **Fase 1 — Progettazione Skill (45 min):** scrivi e testa la `SKILL.md` del tuo dipartimento o team di sezione (Prompt 1), verificando che applichi automaticamente Easy-to-Read e taratura sull'ordine scolastico.
2. **Fase 2 — Registro Monitoraggio Sheets (55 min):** esegui il flusso Drive → Docs → Sheets (Prompt 2) sul tuo Caso-Studio anonimo (*Edo* sulle transizioni nei Campi di Esperienza, oppure *Giulia* sui progressi CPA in matematica).
3. **Fase 3 — Condivisione interna (20 min):** prepara una scheda di 5 righe su come presentare la Skill e il modello di monitoraggio al referente inclusione e ai colleghi durante lo **Showcase (`N8`)**.

---

## 6. Checklist di verifica finale

- [ ] Ho creato e testato una **Skill (`SKILL.md`)** multi-ordine riutilizzabile dai colleghi.
- [ ] Il foglio **Google Sheets** di monitoraggio ICF contiene **zero dati identificativi**.
- [ ] Ho verificato le colonne, i livelli di autonomia e le formule prima del salvataggio definitivo.

---

## 7. Valutazione delle Fonti secondo il Criterio KSM

| Fonte / Riferimento Esterno | K — Knowledge (35%) | S — Skills & Methodology (40%) | M — Mindset & Motivation (25%) | Grado KSM |
| :--- | :--- | :--- | :--- | :---: |
| **[MIM — Nuovo PEI su base ICF (D.I. 182/2020 e D.I. 153/2023)](https://www.mim.gov.it)** | Normativa primaria nazionale sul monitoraggio periodico degli obiettivi PEI e sul ruolo del GLO. | Modelli nazionali ufficiali basati su osservazione dei facilitatori e verifica dell'autonomia. | Ufficialità istituzionale assoluta e tutela degli alunni. | **Grado A** |
| **[Unione Europea — AI Act (Reg. UE 2024/1689, Art. 14)](https://eur-lex.europa.eu) & [Garante Privacy (GDPR Art. 9)](https://www.garanteprivacy.it)** | Fonti regolatorie primarie europee e nazionali su sorveglianza umana e dati sanitari/educativi. | Criteri chiari e verificabili di governance, tracciabilità e anonimizzazione dei dati. | Neutralità giuridica e protezione dei diritti fondamentali. | **Grado A** |
| **[Google Antigravity Skills & Google Sheets Documentation](https://support.google.com/docs/topic/9054603?hl=it)** | Documentazione tecnica ufficiale su creazione di Skill persistenti e automazione di fogli di calcolo. | Guide operative riproducibili su istruzioni di sistema, tabelle e formule di monitoraggio. | Fonte tecnica ufficiale triangolata con le norme di Grado A. | **Grado B** |

---
*Autore: Prof. Marco R. Cristaldi · Realizzato con il supporto dell'intelligenza artificiale Google Gemini · Corso C2110831 — L'IA per l'inclusione: officina didattica · Nodo E_D (v2 Completo con Skill di Dipartimento e fonti KSM)*
