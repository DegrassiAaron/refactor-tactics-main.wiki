# Griglia esagonale e geometria del mondo — scheda dati

> **Tipo:** scheda tecnica, non normativa. Gemella di [[Griglia esagonale e geometria del mondo|griglia-e-geometria]].
> Quella pagina risponde a «cosa decido in partita»; questa risponde a «qual è il modello, e chi ne è owner».

> **Già giocabile?** Lo stato di sviluppo delle feature citate qui è [in fondo alla pagina](#stato-di-sviluppo).

> ⚠️ **Questa pagina non decide niente.** Ogni riga ha un owner nel repository del gioco. Se una frase
> qui contraddice l'owner, ha ragione l'owner e la contraddizione va in `docs/DOC_CONFLICT_MATRIX.md`.

## Chi possiede cosa

| Domanda | Owner |
|---|---|
| Ingombro, pivot, presentazione degli oggetti di mappa | `docs/technical/systems/spec-graybox-placement-contract.md` |
| Inventario degli asset graybox | `docs/technical/tooling/asset-map.md` |
| Calpestabilità e passaggi ricavati dalla geometria | `docs/roadmap/plans/handoff-geometry-reazioni-conflict-report-2026-08-10.md` |
| Grammatica visiva degli stati | `D-146` — il contratto la **estende**, non la duplica |

> ⚠️ L'owner apre dichiarando qual è **il difetto più caro di quest'area: il secondo owner.** Un
> secondo contratto di ingombro, scritto altrove in buona fede, è il modo tipico in cui questo dominio
> si rompe. Questa pagina è una **vista**, non una fonte: se serve una regola nuova, va nel contratto.

## La distinzione che regge tutto

**`Safe Placement Volume` ≠ clearance** (§1.1 del contratto). Sono due domande diverse e non si
sostituiscono:

| | |
|---|---|
| **Safe Placement Volume** | dove un oggetto può essere *piazzato* senza rompere la lettura della cella |
| **clearance** | quanto spazio serve per *passare* |

Confonderle produce mappe che sembrano corrette all'autore e non lo sono per il pathfinding.

### Cell Placement Volume

| | |
|---|---|
| `outer footprint` | il **100%** della cella |
| `safe footprint` | un **inset**, misurato in frazione di `C` — ⚠️ il valore è **aperto** (§9 del contratto) |

`CellBound`: il pivot è il **bottom-center del footprint**. Le parti mobili di un oggetto **non
spostano l'identità logica** (§4.1): una porta che si apre resta la stessa porta, nella stessa cella.

## Tre griglie di direzione, e due «dodici» che non sono lo stesso dodici

È l'insieme di trappole più fitto del dominio. La pagina del giocatore ne disinnesca già una — *le
fette non sono direzioni* — ma ce ne sono altre due, e stanno tutte qui.

| Griglia | Quante | A che serve |
|---|---|---|
| movimento, facing, bordi | **6** direzioni pointy-top: `E` `NE` `NW` `W` `SW` `SE` | dove si va, dove si guarda, dove si è coperti |
| geometria d'authoring | **6** assi **bidirezionali** a 30° — `0/30/60/90/120/150` | come si disegna un muro |
| occupancy | **12** settori da 30° | quanto volume entra in una cella |

E poi c'è il secondo dodici:

```text
RT_GeometryQuanta = 12
```

> 🔴 **I 12 quanti NON sono i 12 settori.** I settori sono angolari e misurano l'ingombro; il quanto è
> un **passo radiale di authoring**, relativo al punto notevole della direzione — un vertice, oppure
> il punto medio di un lato.

Serve a una cosa precisa: rendere esprimibili in **interi** sia le geometrie sulle direttrici sia
quelle sul perimetro, senza dover serializzare l'apotema `HexSize · √3/2` come float arbitrario.

### Pointy-top: non esiste un «lato nord»

In alto e in basso l'esagono ha **vertici**, non lati. Un vocabolario tipo `NorthWall` / `SouthWall`
descrive una griglia che il progetto non usa.

## Chi decide e chi disegna — `D-127`

```text
AUTORITÀ              enum dell'asse + offset intero + estremi interi + layer + tipo di muro
        ↓
DERIVATO              polilinea di punti, per disegnare e calcolare
```

> **Float per disegnare e calcolare; interi ed enum per decidere, serializzare e validare.**

Un segmento di geometria **non** è definito come «da questa cella a quella»: i suoi estremi non
coincidono con i centri delle celle. È la correzione di un'idea precedente — *il centro dell'esagono è
il vertice della griglia dei muri*, con muri da centro a centro — che è **superata**. Il principio che
sopravvive è l'altro: la geometria è indipendente dal bordo dell'esagono.

Due conseguenze pratiche:

- **le giunzioni non sono una primitiva.** La geometria è una polilinea di segmenti, e la continuità
  emerge dai segmenti: non esiste una seconda grammatica che dica quali incroci sono legali;
- il rifiuto di un gesto illegale ha un **enum di violazione** — fuori asse, lunghezza zero, segmento
  duplicato, layer non valido, fuori dai limiti editabili — non una stringa libera. Ed è separato dal
  controllo che segnala tutti i problemi di una collezione: sono due strati diversi.

### `OccupancySurcharge` non è `MoveCost`

L'ingombro produce un **sovrapprezzo separato** dal costo di movimento della cella. La separazione
serve a un caso concreto: una superficie che cambia in partita non deve cancellare il costo dovuto a
ciò che sta fisicamente dentro la cella.

## Le misure sono relative, mai in centimetri

La dimension grammar del contratto (§6) è espressa in frazioni di `C`, non in unità metriche. Non è
purismo: le mappe **si dimensionano contando i `Move`**, non i metri, e alla domanda «quanto vale `C`
in metri» il contratto risponde che le risposte sono **due**, a seconda di cosa stai misurando (§6.1).

Chiunque scriva un numero in centimetri in un documento di mappa sta creando il secondo owner di cui
sopra.

## La mesh non è autorità

È il principio più importante del dominio, e il contratto tiene a precisare che **non è nuovo** (§2).

La pagina del giocatore lo dice in forma leggibile — *«se una copertura ti protegge non è perché la
scatola grigia è in mezzo»*. La forma tecnica è: il resolver interroga il **dato dichiarato sulla
cella e sul bordo**, mai la geometria di presentazione. Il giorno in cui la scatola grigia diventa
cemento, nessun numero cambia, e nessun test cambia.

Corollario operativo: una regressione visiva non può produrre una regressione di gameplay. Se la
produce, qualcuno ha letto la mesh.

## Stati e integrità

La grammatica visiva estende `D-146` (§7). Due precisazioni che è facile sbagliare:

- **l'integrità è un intero; gli stati sono una lettura** di quell'intero (§7.2). Il numero di stati
  visivi non è un dato di gioco;
- **«acceso/spento» non basta**, e il numero di stati **non lo fissa** il contratto (§7.3).

## Le query spaziali — quattro servizi, non uno

Sopra lo stesso stato di mappa vivono **servizi distinti**, e la regola che li tiene separati è una
sola: *un arco percorribile non implica LOS; una cella visibile non implica target valido.*

| Servizio | Domanda |
|---|---|
| **Path** | esiste un percorso legale? |
| **LOS** | posso vederlo? |
| **Targeting** | posso selezionarlo? |
| **Trajectory** | il colpo ci arriva? |

Ognuno ha il proprio contratto e il proprio **reason code** per ogni esito negativo: è quello che
permette a un rifiuto di dire *perché*, invece di limitarsi a essere un rifiuto.

![LOS, Targeting e Trajectory: tre servizi distinti sopra lo stesso MapState, con i rispettivi input, output e reason code](images/wiki/technical/28_los-targeting-trajectory-infografica.png)

![LOS / Targeting / Trajectory — UML](images/wiki/technical/29_los-targeting-trajectory-uml.png)

### Pathfinding e traversal

Il movimento competitivo usa il **grafo tattico**, non una NavMesh — è il corollario di *«la mesh non
è autorità»* applicato al movimento. Ogni arco dichiara se è percorribile, quanto costa e quali
requisiti richiede; `A*` restituisce un percorso legale, deterministico e spiegabile.

Tre proprietà che è facile perdere in una riscrittura:

- i costi sono **interi / fixed-point** — la stessa ragione per cui le fette dell'esagono si contano
  invece di misurarne l'area;
- la **validity è separata dal costo**: una transizione può essere impossibile, non solo cara;
- la cache è invalidata da **`GraphRevision`**, non da un TTL. Porte, ponti, scale, tunnel e ascensori
  sono transizioni, e quando cambiano è la revisione a dirlo.

![Pathfinding e traversal: flusso di una path query, modello dei costi, transizioni e invalidazione della cache](images/wiki/technical/30_pathfinding-traversal-infografica.png)

![Pathfinding + Traversal — UML](images/wiki/technical/31_pathfinding-traversal-uml.png)

> 📌 **Come leggere queste quattro figure.** Sono datate **17 agosto 2026** e si dichiarano
> `ACTIVE DESIGN`, non `CONSOLIDATO`: descrivono la forma verso cui il sistema va, e su alcuni nomi
> sono **avanti** al codice.
>
> Verificato su `Source/`: `FRTCellId` (180 file) e `GraphRevision` (12) **esistono**; `MapState`,
> `QueryPolicy` e `UnitProfile` **no** — sono nomi concettuali per cose che il codice chiama in altro
> modo o non ha ancora separato.
>
> ⚠️ Entrambe le infografiche hanno **difetti di resa**: testo sovrapposto negli *Esempi di
> divergenza* della prima e nelle etichette dei flussi circolari di entrambe. Il contenuto regge, la
> composizione no: valgono come colpo d'occhio, non come fonte.

## Come si autorano le mappe oggi

Il principio — la griglia non vincola la geometria del mondo — è **deciso e definitivo** da quando
l'ingombro è fissato al cerchio inscritto.

Quello che non esiste ancora è la pipeline che lo mette in pratica: **calpestabilità ricavata
automaticamente** dalla forma dei muri, e **passaggi chiusi** che non passino per una copertura.

Oggi le mappe si costruiscono **dichiarando a mano** quali celle sono bloccate e quali bordi hanno una
copertura. Il risultato in partita è lo stesso; il lavoro per l'autore della mappa è di più — ed è la
ragione per cui `RT-FEAT-MAP-STANDABILITY` e `RT-FEAT-MAP-TRANSITION-CLEARANCE` esistono. Il loro
stato è nei blocchi in fondo, **non** in questa frase.

## Aperto

- **Porta chiusa contro porta bloccata**: entrambe impediscono il passaggio e hanno la stessa forma,
  ma la seconda non si apre. Come distinguerle **senza affidarsi al solo colore** è una domanda
  ancora aperta — e la regola «niente si distingue solo dal colore» la rende una domanda vera, non un
  dettaglio di UI.
- Il valore del `safe footprint` (§9 del contratto).
- **Che cosa significa `Height`** — ed è un conflitto vivo, non una lacuna. Il codice
  (`Source/RefactorTactics/Map/RTHexCellData.h`) lo descrive come quota **per il rendering**, con la
  logica affidata a `Layer` e agli archi; la spec del multilivello lo dichiara invece quota che
  **vale per la geometria** — vista, occlusione, accessibilità. La misura sui consumatori reali dà
  ragione al codice: rendering, bounds, hash di stato e strumenti, e **nessun** consumatore in LOS,
  pathfinding o combattimento. Va corretta **la fonte falsa**, non fatta la media fra le due — e va
  fatto prima che qualcuno provi a calcolare una severità di caduta da una differenza di `Height`.
  Vedi [[Verticalità, layer e cadute|verticalita-e-cadute]].

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-STANDABILITY` · Release: `v0.1` · Roadmap: `E23.6`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Map.WallCrossesCellStillStandable (pianificato)`  
> La pagina Wiki spiega il **principio** (la griglia non vincola i muri); il dato cotto e la pipeline di cottura non esistono ancora.  
> Verificato il `—` su `—`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-TRANSITION-CLEARANCE` · Release: `v0.1` · Roadmap: `E23.7`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Map.ValidCellsBlockedTransition (pianificato)`  
> Il caso «due celle valide, passaggio chiuso» è già spiegabile; il dato che lo esprime senza passare da una copertura non esiste ancora.  
> Verificato il `—` su `—`



> ⛔ **Fotografia ferma al 2026-08-17** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-GRAYBOX-KIT` · Release: `v0.1` · Roadmap: `E21`  
> Stato: **DESIGNED** · Gate: `0/5`  
> Scenario: `—`  
> La pagina spiega che la griglia non vincola i muri — cioe' il principio da cui discende `EdgeBound`. L'ingombro degli asset che stanno sulla griglia non e' spiegato da nessuna parte.  
> Verificato il `2026-08-17` su `9677bbd4`



> ⛔ **Fotografia ferma al 2026-08-13** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TOOL-MAP-GEOMETRY` · Release: `v0.1` · Roadmap: `M9`  
> Stato: **IMPLEMENTING** · Gate: `4/7`  
> Scenario: `Spec.Map.ConstrainedCellCostsMore`  
> Verificato il `2026-08-13` su `5f11a88f`


## Fonti normative

- `docs/technical/systems/spec-graybox-placement-contract.md`
- `docs/technical/tooling/asset-map.md`
- `docs/roadmap/plans/handoff-geometry-reazioni-conflict-report-2026-08-10.md`
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-146`
