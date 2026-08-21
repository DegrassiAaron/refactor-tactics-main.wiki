# Tactical Designer — costruire una situazione tattica e rieseguirla

> **Tipo:** pagina della Developer Zone, orientata a chi **usa** gli strumenti. Non è normativa.

Questa pagina risponde a una domanda pratica: *come faccio a costruire una situazione tattica, farla girare e
capire perché è finita così?*

⚠️ **Descrive quello che esiste oggi, non quello che è previsto.** Dove uno strumento manca, questa pagina lo
dice invece di lasciarlo intuire — una wiki che promette un comportamento che il codice non ha è il difetto
peggiore che possa avere. La scala di maturità e il lavoro aperto vivono nell'epic
[#1105](https://github.com/DegrassiAaron/refactor-tactics-main/issues/1105); il modello e i suoi confini
stanno in `docs/technical/tooling/spec-tactical-designer.md`.

---

## La regola che spiega tutte le altre

Uno strumento d'authoring **non decide mai** un esito di gioco. Legge gli stessi dati e chiama le stesse
funzioni che il gioco usa in partita:

```text
dati canonici + regole del gioco
        │
        ├── resolver              ← l'unica autorità sull'esito
        ├── scenario harness      ← esegue il percorso reale
        ├── TurnLog / replay      ← spiega cosa è successo
        │
        └── query pure → visualizzazione d'editor
```

![Tactical Designer: architettura del sistema, capability interne, gate della v0.1 e anti-pattern da bloccare](images/wiki/technical/39_tactical-designer-system.png)

> 📌 **Il contenuto della figura coincide con questa pagina** — è stato verificato riquadro per
> riquadro: la regola *«editor UX ≠ autorità»*, le otto capability interne, il gate della v0.1 e gli
> anti-pattern, incluso quello che conta di più, *«secondo pathfinder / LOS / resolver editor-only»*.
>
> ⚠️ **Ha però difetti di resa, non di contenuto.** Il sottotitolo si sovrappone al riquadro *Concetto
> chiave*, l'etichetta *Regola* ci finisce sopra, e gli ultimi due punti dei *Principi fondamentali*
> sono tagliati. Sono: **«candidate skill separata dai dati production»** e **«niente regole gameplay
> dentro il modulo Editor»**. Il testo valido è quello di questa pagina.

Se l'editor e il gioco potessero dare risposte diverse sulla stessa domanda, lo strumento smetterebbe di
essere una lente sul gioco e diventerebbe un secondo gioco che nessuno testa. È il motivo per cui i calcoli
non vivono dentro il modulo dell'editor: quel modulo non ha test, e ciò che nasce lì nasce non verificabile.

---

## 1. Disegnare una mappa

La mappa si costruisce dentro Unreal con la **modalità Hex Map**, che ha cinque strumenti.

| Strumento | Cosa fa |
|---|---|
| **Select** | clicca una cella e ne legge i dati |
| **Paint** | dipinge superficie, costo, blocchi e quota — a click o a pennellata trascinata |
| **Fill** | riempie l'intera regione contigua della stessa superficie, con un solo annulla |
| **Arch** | crea e rimuove le transizioni fra piani (ponti, scale, ascensori) |
| **Geometry** | disegna muri e muretti come segmenti agganciati agli assi della griglia |

Il pennello di **Paint** ha un raggio (`BrushRadius`): a `0` dipinge una cella sola, a `N` un esagono pieno.
Una pennellata trascinata è **un solo annulla**, non uno per cella.

### Vedere quello che si sta facendo

- **Overlay delle superfici** (`bShowOverlay`, disponibile in Select e Paint): colora ogni cella secondo la
  sua superficie e segna in rosso quelle che bloccano il movimento.
- **Vista a livelli**: `AllLayers` mostra tutti i piani impilati, `ActiveOnly` isola quello su cui si lavora,
  **`Focus`** disegna il piano attivo e gli altri a contorno attenuato entro `GhostLayerRange`. In `Focus` il
  click non può agganciare un piano che non è quello attivo.

### Muri: cosa succede quando li disegni

Il segmento che disegni **non è** ciò che il gioco legge. Viene *cotto* in dati di cella — una copertura sul
bordo, oppure una cella che blocca il movimento — e dopo la cottura la geometria è solo arte: il gioco non sa
che sia mai esistita.

La cottura ricorda cosa ha prodotto lei: **rimuove e riscrive solo le coperture generate**, e non tocca mai
quelle dipinte a mano. Un rebake non cancella il tuo lavoro manuale.

> ⏳ **Non esiste ancora**: una griglia di lavoro che mostri **dove non ci sono celle** — oggi si vede solo
> ciò che già esiste, e sul bordo della mappa si disegna al buio ([#622](https://github.com/DegrassiAaron/refactor-tactics-main/issues/622)).

#### Tre regole del gesto, e nessuna delle tre è cosmetica

> 🟡 Da un consolidamento vault del 2026-08-17, archiviato in
> `refactor-tactics-main.vault/docs/_consumati/`.

**Un gesto, un annulla.** Vale già per la pennellata di Paint, e vale per il disegno di un muro: premere,
trascinare e rilasciare è **una** transazione, non cinquanta. Uno strumento che ne apre una per ogni
movimento del mouse rende `Ctrl+Z` inutilizzabile.

**Il ghost mostra la legalità, non la decide.** Mentre trascini, l'anteprima ti dice se il segmento è
valido — e lo chiede allo stesso validatore che accetterà o rifiuterà il commit. Se il ghost avesse
regole proprie, ci sarebbero due grammatiche e un giorno divergerebbero.

**Lo snap viene dalla grammatica.** Le direttrici su cui il segmento si aggancia sono quelle della
geometria e dei layer, non una lista curata a parte.

> ⚙️ **`L_DevSandbox.umap` è un file binario.** Prima di modificarlo serve una *lease* dichiarata
> (`D-139`): un solo detentore alla volta, deciso da una persona. I `.umap` e gli `.uasset` non si
> fondono a tre vie come il testo, e fare finta di sì significa perdere lavoro.

---

## 2. Costruire una situazione

Uno **scenario** è un file JSON in `Scenarios/`: chi c'è in campo, cosa fa turno per turno, e cosa deve
risultare vero alla fine. Il runner lo esegue attraverso il percorso di gioco reale — piani sulle unità,
risoluzione, TurnLog — mai con scorciatoie.

Uno scenario può dichiarare:

- **le unità**: eroe, squadra, cella di partenza, direzione, vita, scudo, portata visiva, equipaggiamento;
- **le celle che cambia** rispetto all'arena generata: blocchi, costo, ostruzione della vista;
- **i turni**, con gli ordini di ciascuna unità: dove si muove, quale abilità usa, su quale bersaglio;
- **le risposte alle finestre di reazione**, scritte in anticipo: `FIRE` su un bersaglio, oppure `HOLD`;
- **le aspettative**: dove finisce un'unità, quanta vita le resta, quante volte un evento compare nel
  TurnLog, in che ordine due eventi si presentano, quanto vale il numero che un evento porta con sé;
- **le varianti**: lo stesso allestimento con le unità che partono da celle diverse;
- **le capability che un turno richiede**: se il gioco non le ha ancora, lo scenario esce `Blocked` invece
  che rosso — così una partita dimostrativa può essere versionata prima che tutti i suoi sistemi esistano.

> ⏳ **Non esiste ancora**: un'interfaccia per comporre tutto questo. Oggi gli scenari si scrivono a mano nel
> JSON, e sono decine. Quanti esattamente, e chi li verifica fra macchina e persona, lo dice
> `docs/technical/tooling/scenario-map.md`: è l'owner di quel conteggio, e ripeterlo qui creerebbe un secondo numero
> da tenere allineato.

---

## 3. Farla girare e leggerla

Dalla console del gioco:

Le descrizioni qui sotto sono **quelle che i comandi dichiarano di sé**, non parafrasi: sono l'help che
Unreal stampa, copiato dal codice.

| Comando | Cosa fa |
|---|---|
| `rt.Test.List` | elenca gli scenari versionati |
| `rt.Test.Run <ScenarioId>` | esegue lo scenario **nel mondo corrente** e scrive `Saved/RTTests/<Id>/<Run>/result.json` |
| `rt.Test.DumpResult [ScenarioId]` | **stampa** l'ultimo `result.json` — non lo scrive: lo scrive `Run` |
| `rt.Test.Scenario <Id>` | ⚠️ **variabile, non comando**: lo scenario da eseguire **automaticamente** all'avvio della partita. Si imposta *prima* di premere Play |
| `rt.Test.RegenerateGolden` | `1` = riscrive il corpus golden invece di confrontarlo. *«Mai in automatico: la PR dichiara il perché»* |
| `rt.Arena.Check` | misura i tre criteri dell'arena — copertura, costo, due rotte — sulla mappa esagonale del livello |
| `rt.Map.Source` | sorgente della mappa: scavalca `MapSource` del GameMode. Vuoto = vale la proprietà |
| `rt.Debug.DrawCells` | overlay di leggibilità: superficie, blocchi del movimento e della vista |
| `rt.Debug.Pacing` | sommario del pacing della sessione — **telemetria: nessun effetto sul gioco** |
| `rt.Match.Autobattle` | partita non presidiata, entrambe le squadre al bot. `-1` non impostata · `0` normale · `1` autobattle |
| `rt.Match.PlanningSeconds` | secondi della fase di Planning. Negativo = non impostata |
| `rt.Reaction.Condition` | dichiara la condizione sulla reazione armata dell'unità selezionata |

Ogni esecuzione produce un **TurnLog** — intenti accettati, eventi risolti, stato finale — che è la fonte da
cui si ricostruisce il turno. Come si legge sta in [[TurnLog e determinismo|turnlog-e-determinismo]].

Una partita allestita **registra da sola il proprio archivio**, e c'è un lettore che la riproduce senza
ricalcolare nulla.

> ⚠️ Un esito può essere `Pass`, `Fail`, `Error` o `Blocked`, e la distinzione conta: `Fail` è un difetto del
> **gioco**, `Error` è un difetto dello **scenario**. Confonderli fa cercare il bug nel posto sbagliato.

---

## 4. Capire *perché*

Quello che il gioco già sa dire, e che l'editor non mostra ancora:

- dove arriva un'unità con un certo budget di movimento, e **perché** una certa cella no
  ([#711](https://github.com/DegrassiAaron/refactor-tactics-main/issues/711));
- chi può aprire quale porta, e in quale stato è
  ([#695](https://github.com/DegrassiAaron/refactor-tactics-main/issues/695));
- quali celle sono bersagliabili, dove si applica una copertura, dove finisce uno spostamento.

Oggi per rispondere a queste domande si esegue una partita o uno scenario e si legge il TurnLog.

---

## 5. Provare un bilanciamento diverso

Non c'è modo di configurare una **variante** di un'abilità senza toccare il dato di produzione, né di
confrontare due configurazioni su una serie di scenari.

E quando arriverà, arriverà con un vincolo dichiarato: un risultato bot-contro-bot **non è evidenza di
bilanciamento** finché non si sa che il bot sa usare la capability misurata. Un bot che non usa una reazione
produce un numero in cui quella reazione sembra debole — il numero è vero, la conclusione è falsa, e niente
nel numero lo segnala.

Per la stessa ragione non esisterà un punteggio unico che decide: un valore senza la scomposizione di ciò
che lo compone non è una misura, è un'opinione con i decimali.

---

## Quanto è maturo lo strumento

> 🟡 Scala di maturità dal consolidamento vault del 2026-08-17. Non è un impegno di roadmap.

> ⚠️ **`TD 0.1` non è la `v0.1` di RefactorTactics.** Sono due numerazioni indipendenti che si
> somigliano, ed è l'equivoco più facile da fare leggendo questa tabella.

![Roadmap di maturità del Tactical Designer da v0.1 a v1.0, con le issue live consegnate e i work package proposti per lo Scenario Composer](images/wiki/technical/40_tactical-designer-roadmap.png)

> 📌 **La figura porta la stessa avvertenza nel proprio sottotitolo** — *«maturity roadmap della
> capability, NON coincide automaticamente con le release del gioco»* — ed è il motivo per cui vale la
> pena averla accanto alla tabella.
>
> ⚠️ **Difetti di resa**: il titolo è tagliato ai due lati, le intestazioni *Issue live* e *Gap
> Scenario Composer* si sovrappongono, e l'ultima riga del riquadro delle issue è troncata.
>
> ⏳ **E porta numeri di issue con il loro stato**, fotografati al 16 agosto 2026. Quelli invecchiano:
> la fonte viva sono le issue del repository, non questa immagine. I `SC-1…SC-4` dello Scenario
> Composer lo dichiarano già da sé — *«work package proposti, NON numeri GitHub live»*.

| Stadio | Il designer può | Dove siamo |
|---|---|---|
| **TD 0.1** | aprire una mappa canonica, disegnarla, caricare ed eseguire uno scenario, vedere gli errori | quasi chiuso — restano i residui elencati sopra |
| **TD 0.2** | creare uno scenario **senza scrivere JSON** | Scenario Composer |
| **TD 0.3** | configurare una variante di abilità **senza toccare il dato di produzione** | Skill Workbench |
| **TD 0.4** | legare una variante agli scenari e leggere il confronto con la baseline | futuro |
| **TD 0.5** | farsi spiegare **con dati veri** perché un percorso, un bersaglio o una copertura sono validi | `#711` · `#695` |
| **TD 0.6** | trasformare una sessione registrata in uno scenario modificabile | manca la conversione |
| **TD 0.7** | confrontare varianti a lotti, con metriche derivate dal TurnLog | `E43` · `#776` |
| **TD 0.8** | sapere **quali scenari** una modifica impatta | futuro |
| **TD 0.9** | promuovere una variante a produzione con un gate esplicito | futuro |

Il punto della scala non è la numerazione: è che il Tactical Designer **non parte da zero**. Celle,
strumenti, viste per piano, grammatica geometrica, occupancy, bake, validazione, raggiungibilità,
harness degli scenari e TurnLog esistono già. Il lavoro corrente è chiudere il ciclo fra pezzi che ci
sono, non costruirne di nuovi.

> Quando arriverà la sonda del movimento (`#711`), riuserà il servizio di raggiungibilità del runtime.
> **Non un secondo Dijkstra**: una seconda implementazione dello stesso calcolo è il modo più rapido
> per far dire all'editor una cosa e alla partita un'altra.

## Le due tavole di design

> 📌 **Che cosa sono, e che cosa non sono.** `PDR-03-03` e `PDR-03-04`, versione **0.1**, datate
> **3 agosto 2026**: precedono di due settimane il testo di questa pagina. Mostrano l'**intento** dei
> due workspace, non ciò che l'editor esegue oggi — per quello valgono il testo qui sopra e i blocchi
> in fondo. Nessun difetto di resa: si leggono per intero.

![Map Editor: capacità, workspace esagonale, flusso di authoring, editing di celle ed edge, overlay e validazioni](images/wiki/technical/32_map-editor-design-pdr.png)

Il riquadro più utile è quello in basso a destra: l'elenco delle **validazioni** — `Duplicate CellId`,
cella referenziata mancante, transizione invalida, edge duplicato o incoerente, layer non valido,
cover incoerente, interattivo non agganciato, spawn/objective invalido, superficie o tag non valido,
cella isolata. Il testo di questa pagina dice *che* esiste una validazione; la tavola dice **quali
domande fa**.

E la nota in fondo alla tavola è la stessa regola del §0, scritta da chi ha disegnato la UI:
*«l'editor non implementa regole di gioco; tutte le query usano gli stessi servizi runtime su stato
provvisorio»*.

![Map Editor — UML](images/wiki/technical/33_map-editor-uml-pdr.png)

![Scenario Composer: concetti, flusso di composizione, modello dati, varianti e separazione mappa/scenario](images/wiki/technical/34_scenario-composer-design-pdr.png)

Qui il concetto che regge tutto è la **separazione fra mappa e scenario**: la Tactical Map è
immutabile e ha la propria `Revision`; lo scenario è mutabile e ha la sua. È la ragione per cui uno
scenario può dichiarare *«le celle che cambia rispetto all'arena»* senza toccare la mappa.

> ⚠️ **Una divergenza da non pubblicare come regola.** La tavola dichiara come output uno
> **`Scenario Asset` (Data Asset)**; oggi gli scenari sono **file JSON in `Scenarios/`**, come dice il
> §2. `RT-FEAT-TOOL-SCENARIO-COMPOSER` è `DESIGNED 0/7` e fuori dalla v0.1, quindi le due cose non si
> contraddicono necessariamente — la seconda potrebbe essere il formato di domani. Ma **non è deciso**,
> e questa pagina non lo dichiara.

![Scenario Composer — UML](images/wiki/technical/35_scenario-composer-uml-pdr.png)

## Dove guardare

| Domanda | Dove |
|---|---|
| Che cos'è il TurnLog | [[TurnLog e determinismo\|turnlog-e-determinismo]] |
| Com'è fatta la griglia, e perché i settori sono dodici | [[Griglia e geometria\|griglia-e-geometria]] |
| Com'è strutturato un round | [[Struttura del round (dettaglio)\|struttura-del-round]] |
| A che punto è ciascuna feature | ⛔ nessuna vista: la pagina *Stato delle feature* è ritirata dal 2026-08-21, si legge la roadmap nel repository |
| Il modello e i confini fra editor e runtime | `docs/technical/tooling/spec-tactical-designer.md` |
| Che lavoro è aperto | [#1105](https://github.com/DegrassiAaron/refactor-tactics-main/issues/1105) |

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-SCENARIO-BROWSER` · Release: `v0.1` · Roadmap: `fuori scope`  
> Stato: **INTEGRATED** · Gate: `6/8`  
> Scenario: `Movement.Basic`  
> Verificato il `2026-08-08` su `2094b86`


Le cinque sezioni qui sopra sono cinque workspace, e ognuna ha la propria riga: è il motivo per cui
i titoli non portano più un'etichetta scritta a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TOOL-VALIDATION` · Release: `v0.1` · Roadmap: `E1.4`  
> Stato: **DONE** · Gate: `5/5`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TOOL-DEBUG-CONSOLE` · Release: `v0.1` · Roadmap: `E11.4`  
> Stato: **IMPLEMENTING** · Gate: `3/6`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TOOL-BALANCE-GROUND` · Release: `v0.1` · Roadmap: `E1.2`  
> Stato: **IMPLEMENTING** · Gate: `3/6`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TOOL-SCENARIO-COMPOSER` · Release: `future` · Roadmap: `M9`  
> Stato: **DESIGNED** · Gate: `0/7`  
> Scenario: `—`  
> Verificato il `—` su `—`



> ⛔ **Fotografia ferma al 2026-08-12** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TOOL-MAP-EDITOR` · Release: `v0.1` · Roadmap: `M9`  
> Stato: **INTEGRATED** · Gate: `5/6`  
> Scenario: `—`  
> Verificato il `2026-08-12` su `4fce92ca`


## Fonti normative

- `docs/technical/tooling/spec-tactical-designer.md` — il modello e i confini fra editor e runtime
- `docs/technical/tooling/scenario-map.md` — owner del conteggio degli scenari
- `docs/technical/architecture/architettura-codice.md`
