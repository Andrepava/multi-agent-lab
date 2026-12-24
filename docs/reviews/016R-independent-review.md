# LAB-016R — Revisione tecnica indipendente

**Verdetto complessivo — READY_WITH_CONDITIONS**

La configurazione operativa V1.1 risulta internamente coerente e compatibile con le evidenze storiche disponibili. Non emergono difetti bloccanti nella configurazione degli agenti o delle skill.

La distribuzione richiede ancora alcune precisazioni scientifiche, una verifica dell'igiene documentale e il completamento delle condizioni di riutilizzo e installazione.

| Severità | Finding confermati |
|---|---:|
| BLOCKING | 0 |
| MAJOR | 2 |
| MINOR | 4 |
| OPTIONAL | 1 |

La revisione è stata condotta esclusivamente mediante ispezione statica locale e operazioni Git in sola lettura.

---

## 1. Repository baseline

La baseline è stata verificata prima dell'ispezione dei contenuti.

| Elemento | Atteso | Rilevato | Esito |
|---|---|---|---|
| Branch | `feat/v1.1` | `feat/v1.1` | PASS |
| HEAD | `a21acd5` | `a21acd5` | PASS |
| Working tree | Clean | Clean | PASS |
| File non tracciati | Nessuno | Nessuno | PASS |

HEAD completo verificato:

```text
a21acd59cd2acfab6f217ae277c073f6994d7f5a
```

Nessuna discrepanza iniziale.

## 2. Copertura effettiva della revisione

Sono stati inventariati **39 file tracciati**, dei quali 37 esaminati integralmente o nella porzione autorizzata.

| Categoria | Copertura |
|---|---|
| README e governance | `README.md`, `AGENTS.md` |
| Definizioni persistenti | Tutti i 5 agenti |
| Skill | Entrambi i `SKILL.md` |
| Protocollo operativo | `docs/orchestration.md` |
| Piano di test | `docs/test-plan.md` |
| Fixture | HTML, CSS e PNG |
| Validazioni | `docs/validation.md`, fino a LAB-015 incluso |
| Ricerca | Intero `skill-discovery-study.md` |
| Decisioni architetturali | Intero ADR-001 |
| Prompt storici | Tutti i 20 prompt da LAB-000 a LAB-015B |
| Cronologia Git | Cronologia locale, 17 commit precedenti alla HEAD esaminati nei cambiamenti rilevanti e nelle configurazioni storiche |

Sono stati inoltre controllati:

- Risoluzione dei riferimenti relativi e unicità dei nomi.
- Confronti Git delle configurazioni sperimentali A–D.
- Corrispondenza delle definizioni V1.0 con i rispettivi prompt originali.
- Integrità storica delle fixture e delle registrazioni di validazione.
- Calcoli quantitativi ricostruibili dai dati pubblicati.
- 28 collegamenti Markdown locali.
- Contenuto visivo e struttura dei chunk PNG.
- Indicatori di informazioni sensibili nei documenti autorizzati e nelle versioni storiche pertinenti.

**Esclusioni rispettate:** i due documenti LAB-016 indicati, la relativa sezione dei risultati in `docs/validation.md` e la patch del commit corrente.

Non sono stati eseguiti agenti, skill, esperimenti, browser, Antigravity o servizi esterni. Non sono stati consultati transcript privati.

## 3. Valutazione complessiva

| Area | Valutazione |
|---|---|
| Configurazione operativa | PASS |
| Coerenza architetturale | PASS |
| Risoluzione dipendenze | PASS |
| Correttezza quantitativa | PASS |
| Rigore interpretativo della ricerca | PASS con riserve |
| Evidenze runtime archiviate | Coerenti, con limiti di verificabilità |
| Governance e dichiarazioni di sicurezza | PASS |
| Igiene per pubblicazione | Richiede intervento |
| Portabilità | Non ancora verificata |
| Distribuzione | Condizionata |

Il repository presenta una separazione efficace fra configurazione operativa, ricerca sperimentale, decisioni architetturali e documentazione storica.

Le criticità principali riguardano il grado di certezza attribuito ad alcune spiegazioni sperimentali e la presenza di identificativi locali nell'archivio documentale.

Non ho trovato evidenze che richiedano una riprogettazione dell'architettura.

---

## 4. Finding ordinati per severità

### LAB016R-01 — MAJOR — Attribuzioni causali superiori alle evidenze disponibili

**Stato:** CONFIRMED  
**Ambito:** ricerca sperimentale e documentazione storica.

**Riferimenti**

- `docs/experiments/skill-discovery-study.md:389-397`
- `docs/experiments/skill-discovery-study.md:406-410`
- `docs/validation.md:346-352`
- `docs/decisions/001-v1.1-default-configuration.md:39-46`

**Evidenza**

Lo studio attribuisce alcune differenze fra C e D alla variabilità stocastica della generazione interna, alla propagazione diretta dei token generati e a fenomeni di cache eviction o TTL.

I dati pubblicati dimostrano effettivamente:

- Una differenza di 3.540 output token al secondo turno del subagent.
- Una differenza di 3.539 input token al terzo turno.
- Una maggiore attesa del parent nella configurazione D.
- L'assenza di cache-read token nel quarto turno del parent D.

Queste osservazioni rendono plausibili le spiegazioni proposte. Non consentono di identificare conclusivamente il meccanismo causale, specialmente con una sola esecuzione per configurazione.

Anche la qualificazione dell'overhead iniziale come *repeatable* eccede quanto dimostrabile attraverso due confronti senza repliche.

L'ADR-001 introduce correttamente una formulazione più prudente.

**Conseguenza pratica**

Un lettore dello studio isolato potrebbe considerare dimostrati meccanismi interni del modello o della cache che rimangono ipotesi interpretative.

**Rimedio minimo**

Aggiungere una breve precisazione interpretativa collegata allo studio, preservando il record storico originale. Distinguere esplicitamente misurazioni, correlazioni osservate e spiegazioni ipotizzate.

Non occorre ripetere gli esperimenti per mantenere le conclusioni architetturali attuali.

---

### LAB016R-02 — MAJOR — Identificativi di conversazioni locali nell'archivio tracciato

**Stato:** CONFIRMED  
**Ambito:** documentazione storica e pubblicazione del repository completo.

**Riferimenti**

- `docs/validation.md:54-58`
- `docs/prompts/013-comparative-measurements.md:216-231`
- `docs/prompts/015B-runtime-evidence-audit.md:49-54`
- `docs/prompts/015B-runtime-evidence-audit.md:463-465`

**Evidenza**

La registrazione LAB-002 contiene due identificativi univoci relativi alle conversazioni parent e subagent, con una delle occorrenze ripetuta nel record di consegna.

Gli identificativi risultano presenti fin dal commit iniziale `fac77a8`.

Le procedure documentali successive richiedono esplicitamente di evitare la pubblicazione degli identificativi locali di conversazione.

Non vengono riportati qui i valori individuati.

**Conseguenza pratica**

Il repository completo conserva metadati locali di correlazione che potrebbero essere pubblicati involontariamente e che risultano incoerenti con le successive regole di igiene documentale.

Non esistono evidenze che tali identificativi siano credenziali o consentano accesso autonomo alle conversazioni.

**Rimedio minimo**

Sostituire gli identificativi nella versione distribuibile con riferimenti anonimi, mantenendo le informazioni probatorie sulla separazione delle sessioni.

Prima della pubblicazione della cronologia completa, valutare esplicitamente anche la loro permanenza nei commit precedenti. Una modifica del solo file corrente non elimina le versioni storiche.

Il futuro ZIP operativo può evitare completamente il problema escludendo l'archivio di validazione.

---

### LAB016R-03 — MINOR — Precondizione di fresh-session discovery verificata separatamente

**Stato:** CONFIRMED  
**Ambito:** tracciabilità delle validazioni V1.0.

**Riferimenti**

- `docs/test-plan.md:14-18`
- `docs/prompts/008-monitor-validation.md:9-16`
- `docs/validation.md:74-77`
- `docs/validation.md:126-128`
- `docs/validation.md:159-165`
- `README.md:113-119`

**Evidenza**

Il piano V1.0 prevede una sessione nuova come requisito preliminare.

LAB-007 e LAB-008 sono stati eseguiti in sessioni già attive. LAB-009 ha successivamente verificato la discovery a freddo, senza eseguire agenti o skill.

I record riportano correttamente questa sequenza.

**Conseguenza pratica**

La copertura funzionale complessiva esiste, ma la discovery a freddo e l'esecuzione integrata V1.0 non sono state dimostrate nella stessa sessione.

**Rimedio minimo**

Esplicitare nella sintesi V1.0 che la precondizione è stata verificata separatamente e successivamente.

I PASS funzionali esistenti possono essere mantenuti.

---

### LAB016R-04 — MINOR — Terminologia imprecisa nella classificazione dei subagent

**Stato:** CONFIRMED  
**Ambito:** documentazione storica.

**Riferimenti**

- `docs/validation.md:498-504`
- `docs/orchestration.md:5-9`
- `docs/orchestration.md:27-34`

**Evidenza**

La tabella quantitativa LAB-015 indica l'aggregato dei quattro subagent come `4 workers`.

Il protocollo distingue invece due worker, un Verifier e un Monitor.

**Conseguenza pratica**

La terminologia può suggerire erroneamente il superamento del limite di due worker per esecuzione.

Le somme e i conteggi sono corretti.

**Rimedio minimo**

Usare `4 subagents` oppure `2 workers + verifier + monitor`.

---

### LAB016R-05 — MINOR — Descrizione troppo generale delle tool allowlist V1.0

**Stato:** CONFIRMED  
**Ambito:** documentazione sperimentale storica.

**Riferimenti**

- `docs/experiments/skill-discovery-study.md:11-13`
- `.agents/agents/monitor.md:6-9`
- `docs/prompts/004-agent-definitions.md:163-175`

**Evidenza**

La descrizione introduttiva dello studio associa genericamente ai subagent V1.0 la coppia di strumenti `read_file`, `send_message`.

Il Monitor dispone nella propria configurazione esclusivamente di `send_message`. La medesima configurazione è verificabile nel commit V1.0 `eb551c2`.

**Conseguenza pratica**

La formulazione può indurre a interpretare erroneamente il perimetro di accesso del Monitor storico.

**Rimedio minimo**

Precisare l'eccezione del Monitor in un'eventuale nota di chiarimento storico.

---

### LAB016R-06 — MINOR — Ambiguità nell'interpretazione degli stati CSS dei link

**Stato:** CONFIRMED  
**Ambito:** precisione tecnica dello studio sperimentale.

**Riferimenti**

- `docs/experiments/skill-discovery-study.md:355-358`
- `docs/experiments/skill-discovery-study.md:410-412`
- `tests/fixture/style.css:12-15`
- `docs/validation.md:456-457`

**Evidenza**

Lo studio include fra le osservazioni fattuali l'assenza di differenziazione dei link e degli stati `:hover` e `:focus-visible`.

Il CSS della fixture dimostra l'assenza di regole personalizzate per tali stati. Non dimostra l'assenza degli indicatori predefiniti forniti dal browser.

Lo screenshot mostra inoltre link sottolineati.

**Conseguenza pratica**

Un'assenza di personalizzazione CSS potrebbe essere erroneamente interpretata come assenza accertata di feedback interattivo o come difetto di accessibilità già verificato.

**Rimedio minimo**

Qualificare l'osservazione come assenza di styling esplicito nel CSS esaminato, lasciando il comportamento effettivo del browser fra gli elementi non verificati.

---

### LAB016R-07 — OPTIONAL — Distinzione più esplicita fra limiti ordinari e vincoli permanenti

**Stato:** CONFIRMED come opportunità di chiarimento.  
**Ambito:** governance operativa.

**Riferimenti**

- `AGENTS.md:11-20`
- `docs/orchestration.md:27-36`
- `.agents/agents/lab-orchestrator.md:32-38`

**Evidenza**

La richiesta di approvazione prima di superare i limiti compare dopo un elenco che comprende sia budget numerici sia divieti di delegazione ricorsiva e retry automatici.

Le altre definizioni formulano questi ultimi come vincoli generali.

**Conseguenza pratica**

In una futura estensione del workflow, potrebbe risultare ambiguo quali eccezioni siano autorizzabili attraverso la semplice approvazione di un budget maggiore.

**Rimedio minimo**

Separare graficamente i budget numerici dai vincoli comportamentali permanenti.

Non è stata individuata alcuna violazione runtime derivante da questa formulazione.

---

## 5. Valutazione della configurazione e dell'architettura

### 5.1 Inventario operativo

| Componente | Tipo | Tool esplicitamente dichiarati | Valutazione |
|---|---|---|---|
| `lab-orchestrator` | Main agent | 4 | Coerente |
| `bug-hunter` | Subagent | 2 | Coerente |
| `design-critic` | Subagent | 2 | Coerente |
| `verifier` | Subagent | 2 | Coerente |
| `monitor` | Subagent | 1 | Coerente |
| `web-improvement-coach` | Skill | N/A | Coerente |
| `minimizer` | Skill | N/A | Coerente |

Tutti i nomi sono univoci all'interno del repository. I valori `mainAgent` e `subagent` sono reciprocamente coerenti.

### 5.2 Dipendenze relative

Le cinque dipendenze esplicite sono state verificate rispetto al filesystem locale.

| Origine | Riferimento | Esito |
|---|---|---|
| `lab-orchestrator.md` | `./bug-hunter.md` | PASS |
| `lab-orchestrator.md` | `./design-critic.md` | PASS |
| `lab-orchestrator.md` | `./verifier.md` | PASS |
| `lab-orchestrator.md` | `./monitor.md` | PASS |
| `design-critic.md` | `../skills/web-improvement-coach` | PASS |

La directory dell'ultima dipendenza contiene il relativo `SKILL.md`.

Non esistono dipendenze circolari dichiarate.

### 5.3 Responsabilità

La separazione delle responsabilità è adeguata.

- **Bug Hunter** identifica difetti tecnici sostenuti da evidenze.
- **Design Critic** valuta qualità visiva, usabilità e priorità.
- **Verifier** controlla affermazioni ricevute entro un perimetro circoscritto.
- **Monitor** diagnostica anomalie sulla base delle informazioni ricevute.
- **Orchestrator** seleziona, coordina e consolida.
- **Web Improvement Coach** struttura raccomandazioni operative.
- **Minimizer** valuta semplificazioni e rischio di regressione.

La sovrapposizione fra Bug Hunter e Design Critic su responsive layout e accessibilità è giustificata dai differenti criteri di valutazione.

L'associazione fra Design Critic e Web Improvement Coach è compatibile con i rispettivi formati di output. La richiesta ordinaria di massimo cinque finding permette anche il formato più specifico della skill con tre miglioramenti.

L'assenza di un'associazione esplicita per Minimizer è coerente con ADR-001.

### 5.4 Budget e terminazione

Il protocollo documenta:

- Massimo due invocazioni worker.
- Massimo una invocazione Verifier.
- Massimo una invocazione Monitor.
- Divieto di delegazione ricorsiva.
- Divieto di retry automatici.
- Divieto di cicli di revisione illimitati.
- Consolidamento finale e dichiarazione delle limitazioni.

Non è presente un timeout temporale deterministico. Considerata la natura procedurale del laboratorio, questa assenza rappresenta un limite operativo conosciuto, senza costituire un difetto bloccante.

**Giudizio architetturale:** la configurazione è sufficientemente definita per l'utilizzo ordinario dichiarato.

---

## 6. Valutazione della consistenza scientifica e quantitativa

### 6.1 Verifica indipendente della matrice

I quattro stati sperimentali sono ricostruibili dalla cronologia Git.

| Config. | Commit | `skills` esplicito | `excludeDefaultComponents` | Discovery registrata |
|---|---|---|---|---|
| A | `6de350d` | No | `true` | NOT_AVAILABLE |
| B | `db607ca` | Sì | `true` | NOT_AVAILABLE |
| C | `8eb0cc7` | Sì | `false` | AVAILABLE |
| D | `8131b57` | No | `false` | AVAILABLE |

**Matrice verificata staticamente.**

La configurazione corrente di `design-critic.md` corrisponde esattamente al blob Git della configurazione C originale.

Ho inoltre verificato l'identità dell'intero albero `.agents/` fra `8eb0cc7`, `fa6da83` e la HEAD corrente.

### 6.2 Variabili controllate

| Variabile | Verificabilità |
|---|---|
| Frontmatter delle configurazioni | Verificato mediante Git |
| Corpo Markdown del Design Critic | Verificato |
| Definizione del main agent | Verificata |
| Definizioni delle skill | Verificate |
| Fixture A–D | Verificata |
| Prompt comune nei documenti | Verificato |
| Prompt effettivamente trasmesso in ogni run | Evidenza storica |
| Modello effettivamente utilizzato | Evidenza storica |
| Sessioni effettivamente nuove | Evidenza storica |
| Stato interno della cache e dei servizi | Non verificabile dal repository |

Il disegno fattoriale 2×2 risulta appropriato per una valutazione esplorativa della discovery.

L'ordine sequenziale A–B–C–D, l'assenza di repliche e la dipendenza dall'ambiente locale limitano le inferenze causali.

### 6.3 Ricalcolo delle variazioni iniziali

| Confronto | Differenza input token | Percentuale ricalcolata |
|---|---:|---:|
| A → B | −6 | −0,16% |
| C → D | +1 | +0,02% |
| A → D | +2.812 | +73,71% |
| B → C | +2.817 | +73,96% |

Tutti i risultati coincidono con lo studio.

### 6.4 Confronto quantitativo C–D

Configurazione C utilizzata come riferimento.

| Metrica subagent | C | D | Differenza | Variazione |
|---|---:|---:|---:|---:|
| Input token | 16.291 | 19.922 | +3.631 | +22,29% |
| Cache-read token | 12.589 | 12.684 | +95 | +0,75% |
| Output token | 6.283 | 9.935 | +3.652 | +58,13% |
| Model turn | 3 | 3 | 0 | 0% |
| Tool call | 4 | 4 | 0 | 0% |
| `t_tr` | 43 s | 74 s | +31 s | +72,09% |
| `t_db` | 45,877 s | 77,454 s | +31,577 s | +68,83% |
| Lunghezza messaggio | 6.305 | 5.691 | −614 | −9,74% |

| Metrica orchestrator | C | D | Differenza | Variazione |
|---|---:|---:|---:|---:|
| Input token | 15.520 | 24.376 | +8.856 | +57,06% |
| Cache-read token | 20.586 | 11.550 | −9.036 | −43,89% |
| Output token | 3.652 | 3.816 | +164 | +4,49% |
| Model turn | 4 | 4 | 0 | 0% |
| Tool call | 2 | 2 | 0 | 0% |
| `t_tr` | 55 s | 86 s | +31 s | +56,36% |
| `t_db` | 71,073 s | 103,997 s | +32,924 s | +46,32% |

Ho ricalcolato tutte le differenze percentuali pubblicate nelle tabelle comparative 3, 5, 6 e 7.

**Nessun errore aritmetico rilevato.**

Le apparenti differenze di un centesimo di secondo derivano correttamente dall'impiego dei valori non arrotondati.

Anche il rapporto fra la differenza di input del terzo turno e la differenza complessiva del subagent è corretto.

\[
\frac{3539}{3631}\times100=97,466\%\approx97,47\%
\]

### 6.5 Token accounting e cache

La metodologia separa correttamente:

- `input_tokens`
- `cache_read_tokens`
- `cache_write_tokens`
- `output_tokens`

`cache_write_tokens` viene indicato come `NOT_AVAILABLE`.

La documentazione evita somme arbitrarie fra categorie di token e non equipara i contatori a costi o quote di fatturazione.

La spiegazione causale dei fenomeni di cache rimane soggetta al finding LAB016R-01.

### 6.6 Elapsed time

Le definizioni di `t_tr` e `t_db` sono distinguibili e riproducibili concettualmente.

- `t_tr` termina alla creazione dell'ultimo turno.
- `t_db` termina al completamento dell'ultimo turno.

La distinzione fra tempo osservato complessivo e tempo puro di inferenza è appropriata.

### 6.7 Solidità delle conclusioni

| Conclusione | Supporto disponibile |
|---|---|
| A e B non hanno scoperto la skill | Supportata dai record |
| C e D hanno scoperto e applicato la skill | Supportata dai record |
| L'associazione esplicita da sola è risultata insufficiente in B | Supportata |
| L'associazione esplicita non era necessaria nel run D | Supportata |
| C e D hanno ricevuto lo stesso registro di skill nello studio | Supportata dai record |
| C è sistematicamente più efficiente di D | Non dimostrata |
| Il campo `skills` viene sempre ignorato dal runtime | Non dimostrata |
| La variabilità stocastica spiega definitivamente le differenze | Non dimostrata |
| La cache è scaduta specificamente per TTL | Non dimostrata |

La scelta di C come default è legittimamente motivata da una preferenza architetturale esplicita.

L'ADR distingue adeguatamente tale scelta dalle conclusioni sperimentali.

---

## 7. Valutazione delle evidenze runtime e delle limitazioni

### 7.1 Riscontro indipendente sulla fixture

| Evidenza | Riferimento | Esito statico |
|---|---|---|
| Collegamento `#services` privo di destinazione | `index.html:13,19` | CONFIRMED |
| Identificatore `card` duplicato | `index.html:22-27` | CONFIRMED |
| Larghezza fissa di 900px | `style.css:17-20` | CONFIRMED |
| Contrasto insufficiente | `style.css:1-5,12-15` | CONFIRMED |
| Padding duplicato | `style.css:22-25` | CONFIRMED |
| Regole comuni alle due card | `style.css:22-31` | CONFIRMED |
| Presenza del viewport meta | `index.html:5` | CONFIRMED |

Il rapporto di contrasto ricalcolato per `#b9b9b9` su `#ffffff` è **1,9621:1**, coerente con il valore pubblicato di circa 1,96:1.

Il controllo negativo relativo all'assenza del viewport meta deve quindi essere classificato `REJECTED`.

I difetti intenzionali della fixture risultano preservati.

### 7.2 Screenshot

L'immagine `tests/fixture-render.png` è stata ispezionata direttamente.

Sono riscontrabili:

- Indicazione visibile del viewport 390 × 888.
- Indicazione `DPR: 1`.
- Testo grigio chiaro su fondo bianco.
- Barra di scorrimento orizzontale.
- Contenuto delle card tagliato sul lato destro.
- Disallineamento fra intestazione e contenuto principale.
- Assenza di spazio verticale fra i bordi delle card.

Il PNG completo misura 506 × 934 pixel e comprende anche l'interfaccia circostante al viewport.

L'identificazione precisa del browser rimane **UNVERIFIED**. L'immagine non contiene un'identificazione testuale conclusiva del prodotto.

La distinzione fra screenshot inspection e live browser verification è correttamente mantenuta nella documentazione corrente.

### 7.3 Validazione V1.0

| Fase | Invocazioni registrate | Valutazione |
|---|---:|---|
| LAB-007 | 3 | Coerente con il budget specifico |
| LAB-008 | 1 | Coerente con la simulazione Monitor |
| LAB-009 | 0 | Coerente con la sola verifica di discovery |

Le somme LAB-007 sono state verificate indipendentemente.

| Categoria | Totale ricalcolato |
|---|---:|
| Input token | 35.333 |
| Cache-read token | 25.517 |
| Output token | 15.388 |

I risultati coincidono con `docs/validation.md:104-108`.

LAB-008 documenta una diagnosi simulata. Non fornisce evidenza di autonomous monitoring o recupero di un agente realmente bloccato.

### 7.4 Validazione integrata V1.1

La sequenza archiviata in `docs/validation.md:413-475` è coerente con il prompt LAB-015A.

| Componente | Evidenza archiviata | Valutazione della coerenza |
|---|---|---|
| `lab-orchestrator` | Discovery, coordinamento, quattro deleghe | PASS |
| `bug-hunter` | Cinque finding supportati dalla fixture | PASS |
| `design-critic` | Accesso a sorgenti e PNG | PASS documentale |
| `web-improvement-coach` | Discovery, lettura, tre miglioramenti | PASS documentale |
| `verifier` | Verifica indipendente e controllo negativo | PASS con qualificazione |
| `minimizer` | Esecuzione diretta e semplificazioni | PASS |
| `monitor` | Diagnosi di scenario sintetico | PASS limitato alla simulazione |
| Monitoraggio autonomo | Nessuna esecuzione | NOT_TESTED |

Il numero di invocazioni, l'ordine delle fasi e le consegne riportate sono internamente coerenti.

### 7.5 Ricalcolo delle risorse LAB-015

| Componente | Input | Cache-read | Output | Turn | Tool call | Letture |
|---|---:|---:|---:|---:|---:|---:|
| Bug Hunter | 14.029 | 6.677 | 6.810 | 3 | 3 | 2 |
| Design Critic | 21.451 | 16.860 | 12.200 | 3 | 5 | 4 |
| Verifier | 24.738 | 5.507 | 9.747 | 3 | 4 | 3 |
| Monitor | 5.020 | 0 | 1.489 | 2 | 1 | 0 |
| **Subagent** | **65.238** | **29.044** | **30.246** | **11** | **13** | **9** |
| Orchestrator | 62.785 | 127.246 | 17.690 | 10 | 8 | 4 |
| **Totale** | **128.023** | **156.290** | **47.936** | **21** | **21** | **13** |

Tutte le somme coincidono con `docs/validation.md:496-504`.

Sono coerenti anche i 51 step complessivi.

L'intervallo temporale registrato per l'orchestrator produce correttamente una durata `t_db` di 301,90 secondi. Il valore `t_tr` di 241 secondi è compatibile con la diversa definizione dell'evento finale.

La scelta di utilizzare l'intervallo dell'orchestrator per rappresentare la durata integrata evita il doppio conteggio delle esecuzioni concorrenti.

### 7.6 Limite dell'indipendenza probatoria

Occorre distinguere tre livelli.

| Livello | Verificabilità in questa revisione |
|---|---|
| Contenuto della configurazione e delle fixture | Diretta |
| Coerenza dei record, somme e corrispondenze storiche | Diretta |
| Autenticità e completezza dell'esecuzione runtime originaria | Limitata ai record archivistici |

La documentazione costituisce un resoconto tecnico dettagliato dell'audit storico.

Questa revisione indipendente non riproduce né certifica le esecuzioni native originarie.

---

## 8. Governance e permission boundary

Il modello di sicurezza documentato distingue correttamente cinque livelli in `README.md:86-107`.

| Livello | Riscontro |
|---|---|
| Governance procedurale | Presente e coerente |
| Tool dichiarati nel frontmatter | Verificati staticamente |
| Tool esposti dal runtime | Documentati nell'audit storico |
| Tool effettivamente utilizzati | Documentati nell'audit storico |
| Enforcement tecnico | Non dimostrato |

### Esposizione e utilizzo registrati

| Agente | Dichiarati nel frontmatter | Esposti nel runtime LAB-015 | Tipi effettivamente usati |
|---|---:|---:|---:|
| Orchestrator | 4 | 8 | 2 |
| Bug Hunter | 2 | 6 | 2 |
| Design Critic | 2 | 6 | 2 |
| Verifier | 2 | 6 | 2 |
| Monitor | 1 | 5 | 1 |

I quattro strumenti ausiliari aggiuntivi risultano documentati coerentemente:

- `manage_task`
- `call_mcp_tool`
- `list_resources`
- `read_resource`

La loro presenza è registrata anche nelle configurazioni con `excludeDefaultComponents: true`.

La documentazione corrente evita correttamente di trattare tale esposizione come dimostrazione di una vulnerabilità.

Analogamente, `commandExecutionPolicy: "off"` nei subagent costituisce una dichiarazione configurativa la cui effettiva applicazione dipende dall'host.

**Giudizio:** non ho individuato dichiarazioni correnti materialmente ingannevoli sull'enforcement delle autorizzazioni. Il laboratorio dichiara correttamente i propri limiti come meccanismo di isolamento.

---

## 9. Dipendenze e requisiti di distribuzione

### 9.1 Insieme operativo minimo

L'insieme minimo autosufficiente per trasferire l'intero laboratorio, mantenendo l'architettura V1.1, comprende **nove file operativi**.

```text
<workspace>/
├── AGENTS.md
├── docs/
│   └── orchestration.md
└── .agents/
    ├── agents/
    │   ├── lab-orchestrator.md
    │   ├── bug-hunter.md
    │   ├── design-critic.md
    │   ├── verifier.md
    │   └── monitor.md
    └── skills/
        ├── web-improvement-coach/
        │   └── SKILL.md
        └── minimizer/
            └── SKILL.md
```

Per un pacchetto destinato a terzi occorre aggiungere una guida sintetica all'installazione e all'utilizzo, come già previsto da ADR-001 alle righe 94-101.

### 9.2 File non necessari durante il normale funzionamento

- Prompt storici.
- Registro delle validazioni.
- Studio sperimentale.
- ADR.
- Piano di test.
- Fixture HTML/CSS.
- Screenshot.
- Cronologia Git.

La configurazione operativa non richiede il caricamento automatico di tali contenuti.

### 9.3 Portabilità

Le dipendenze interne utilizzano percorsi relativi compatibili con il trasferimento della struttura individuata.

Rimangono dipendenze dalla piattaforma:

- Supporto del formato delle definizioni persistenti.
- Interpretazione del frontmatter.
- Discovery delle directory `.agents/`.
- Supporto per la selezione del main agent.
- Disponibilità della delegazione nativa.
- Messaggistica asincrona.
- Progressive disclosure delle skill.
- Capacità multimodali quando viene richiesta l'analisi di immagini.

La presenza di dieci skill globali nell'ambiente sperimentale non costituisce una dipendenza operativa dichiarata del laboratorio.

Può tuttavia modificare il contesto iniziale e le misurazioni in un altro ambiente.

### 9.4 Possibili conflitti di installazione

| Possibile conflitto | Stato |
|---|---|
| `AGENTS.md` già esistente | Dipendente dal workspace |
| `docs/orchestration.md` già esistente | Dipendente dal workspace |
| Nomi di agenti già registrati | UNVERIFIED |
| Skill omonime globali o locali | UNVERIFIED |
| Differente precedenza delle configurazioni | UNVERIFIED |
| Workspace con regole incompatibili | UNVERIFIED |

Il README avverte correttamente di preservare le istruzioni preesistenti.

La futura guida di installazione dovrebbe includere il controllo preventivo di questi conflitti e la verifica della discovery dopo il trasferimento.

### 9.5 Installazione e utilizzo

`README.md:30-54` fornisce indicazioni sufficienti per l'utilizzo iniziale nel repository originale.

Le istruzioni per passare da C a D e ripristinare C, alle righe 62-84, sono corrette e reversibili.

Non esiste ancora una procedura completa di installazione verificata in un workspace indipendente. Questa attività risulta già riconosciuta come requisito futuro.

### 9.6 Licenza e condizioni di riutilizzo

Nell'inventario Git e nei contenuti autorizzati esaminati non è presente una licenza esplicita o una disciplina organica delle condizioni di riutilizzo.

Il README descrive il progetto come riutilizzabile, ma tale descrizione non definisce autonomamente le condizioni di copia, modifica e redistribuzione.

Prima della distribuzione pubblica il proprietario dovrebbe stabilire le condizioni di riutilizzo desiderate.

Non viene proposta o selezionata alcuna licenza in questa revisione.

---

## 10. Repository hygiene e integrità storica

### 10.1 Risultati dell'ispezione

| Categoria | Esito |
|---|---|
| Credenziali riconoscibili | Nessuna individuata |
| API key o token di autenticazione riconoscibili | Nessuno individuato |
| Percorsi assoluti privati nei documenti esaminati | Nessuno individuato |
| Indirizzi email nei documenti esaminati | Nessuno individuato |
| Identificativi locali di conversazione | Presenti, LAB016R-02 |
| Transcript grezzi tracciati | Nessuno individuato |
| Ragionamenti privati grezzi | Nessuno individuato |
| Link Markdown locali interrotti | 0 su 28 |
| Dipendenze esterne introdotte dai file operativi | Nessuna individuata |

L'esito riguarda le porzioni autorizzate e ispezionate. Non costituisce una certificazione assoluta di assenza di informazioni sensibili.

### 10.2 Metadati Git

La cronologia contiene i normali metadati di attribuzione di autore e committer, incluso un indirizzo email associato.

**Riferimento:** metadati Git del commit iniziale `fac77a8`, header `author` e `committer`, righe 2-3, e commit successivi.

Non si tratta di un file tracciato con percorso relativo. Non ho riprodotto i valori.

La natura intenzionalmente pubblica o privata dell'indirizzo rimane **UNVERIFIED**. È opportuno tenerne conto prima di pubblicare l'intera cronologia.

### 10.3 Screenshot hygiene

Il PNG contiene esclusivamente i seguenti tipi di chunk:

```text
IHDR
sRGB
gAMA
pHYs
IDAT
IEND
```

Non sono stati individuati chunk testuali, dati aggiunti dopo `IEND` o informazioni personali visibili.

### 10.4 Integrità storica

Ho verificato che:

- I record di validazione fino a LAB-015 sono stati progressivamente aggiunti preservando i contenuti precedenti.
- Le fixture correnti coincidono con quelle della baseline V1.0.
- Le definizioni operative risultano invariate rispetto a `fa6da83`.
- Lo studio sperimentale è rimasto invariato rispetto a `f2ef3b9`.
- L'ADR è rimasto invariato rispetto a `fa6da83`.
- Le definizioni V1.0 e le fixture corrispondono ai blocchi di codice dei rispettivi prompt originali.

Le indicazioni storiche che descrivono D come configurazione sperimentale corrente, oppure attività ancora pendenti al momento della registrazione, sono contestualizzate mediante commit e fase di sviluppo.

Non le considero automaticamente difetti della documentazione operativa attuale.

---

## 11. Punti di forza confermati

1. **Architettura contenuta.** Cinque agenti e due skill coprono le responsabilità dichiarate senza componenti superflui evidenti.

2. **Dipendenze verificabili.** Tutti i riferimenti operativi espliciti si risolvono correttamente.

3. **Tracciabilità Git.** Le configurazioni sperimentali sono ricostruibili mediante commit distinti.

4. **Fixture realmente controllata.** I difetti intenzionali, le ridondanze e il controllo negativo sono verificabili direttamente.

5. **Correttezza aritmetica.** Le somme e le percentuali ricostruibili coincidono con le tabelle pubblicate.

6. **Separazione delle metriche.** Token, cache e durate vengono trattati con criteri generalmente appropriati.

7. **Neutralità della decisione architetturale.** L'ADR giustifica C come preferenza configurativa e mantiene D come alternativa valida.

8. **Trasparenza sui limiti di sicurezza.** Il README distingue esplicitamente comportamento osservato ed enforcement tecnico.

9. **Validazione negativa significativa.** Il Verifier è sottoposto a un'affermazione deliberatamente falsa e verificabile.

10. **Separazione fra laboratorio e archivio.** L'esecuzione ordinaria non dipende dalla documentazione di ricerca.

11. **Conservazione degli esiti intermedi.** I tentativi inizialmente bloccati nella CLI rimangono documentati, rendendo comprensibile l'evoluzione della configurazione.

---

## 12. Incertezze irrisolte

| Questione | Stato |
|---|---|
| Interpretazione interna del campo `skills` da parte della CLI | UNVERIFIED |
| Enforcement effettivo di `commandExecutionPolicy` | UNVERIFIED |
| Enforcement esclusivo delle tool allowlist | NOT_TESTED |
| Semantica precisa della cache e dell'eventuale eviction | UNVERIFIED |
| Versione CLI esatta della sessione LAB-015 | NOT_AVAILABLE |
| Equivalenza V1.1 fra IDE e CLI | NOT_TESTED |
| Delegazione completa headless nella configurazione finale | NOT_TESTED |
| Precedenza fra configurazioni omonime | UNVERIFIED |
| Portabilità in workspace indipendenti | NOT_TESTED |
| Monitoraggio autonomo e recupero reale | NOT_TESTED |
| Interazione live con il browser | NOT_TESTED |
| Generalizzabilità statistica delle differenze C/D | Non dimostrata |
| Affidabilità production-grade | NOT_TESTED |

Queste incertezze sono in larga parte già riconosciute dal repository.

Non costituiscono singolarmente un requisito per espandere il laboratorio.

---

## 13. Elenco minimo degli interventi

### 13.1 Interventi necessari prima della distribuzione pubblica

| Priorità | Intervento | Motivazione |
|---|---|---|
| 1 | Gestire gli identificativi locali nelle registrazioni pubblicabili e valutare la cronologia | LAB016R-02 |
| 2 | Integrare una precisazione sulle attribuzioni causali dello studio | LAB016R-01 |
| 3 | Definire le condizioni di riutilizzo | Distribuzione a terzi |
| 4 | Preparare istruzioni concise di installazione e gestione dei conflitti | Autosufficienza distributiva |
| 5 | Verificare il trasferimento dei nove file operativi nel contesto distributivo previsto | Portabilità ancora non dimostrata |

Gli ultimi tre punti riguardano il completamento della distribuzione già prevista dall'architettura.

### 13.2 Correzioni documentali minori

- Precisare la sequenza della fresh-session discovery V1.0.
- Correggere la denominazione aggregata `4 workers`.
- Specificare l'allowlist particolare del Monitor storico.
- Qualificare correttamente le osservazioni sugli stati CSS dei link.

Per preservare l'integrità storica, queste precisazioni possono essere raccolte in una nota documentale successiva senza riscrivere i risultati sperimentali originali.

### 13.3 Interventi facoltativi

- Separare visivamente i budget numerici dai divieti permanenti nel protocollo.
- Rendere più immediatamente riconoscibili le osservazioni storiche superate da decisioni successive.

Non risultano necessari nuovi agenti, nuove skill, ulteriori dipendenze, nuovi meccanismi di orchestrazione o ripetizioni dello studio A–D.

---

## 14. Distribution readiness verdict

# READY_WITH_CONDITIONS

| Destinazione | Valutazione |
|---|---|
| Utilizzo educativo locale nell'ambiente documentato | READY |
| Configurazione V1.1 come release candidate | READY |
| Preparazione della distribuzione operativa | READY_WITH_CONDITIONS |
| Pubblicazione dell'intero repository | READY_WITH_CONDITIONS |
| Dichiarazione di portabilità già verificata | Non supportata |
| Dichiarazione di affidabilità production-grade | Non supportata |

**Motivazione conclusiva**

La configurazione corrente è coerente, le dipendenze sono risolte, le misurazioni pubblicate risultano aritmeticamente affidabili e la scelta architetturale è sostenibile indipendentemente dalle spiegazioni causali ancora incerte.

Le condizioni residue sono circoscritte alla precisione scientifica, all'igiene per la pubblicazione e al completamento dei requisiti distributivi.

Non emergono motivi tecnici sufficienti per respingere la configurazione V1.1 o revocare la scelta della Configuration C.

La release candidate può procedere alla fase di preparazione distributiva mantenendo le qualificazioni indicate.

---

## 15. Verifica Git finale

Verifica effettuata al termine delle attività di ispezione.

| Elemento | Stato finale |
|---|---|
| Branch | `feat/v1.1` |
| HEAD | `a21acd5` |
| Working tree | **Clean** |
| File modificati | 0 |
| File creati | 0 |
| File eliminati | 0 |
| Nuovi commit | 0 |
| Subagent invocati | 0 |
| Skill eseguite | 0 |
| Esperimenti runtime | 0 |

**Baseline iniziale integralmente preservata.**

Revisione indipendente LAB-016R conclusa.
