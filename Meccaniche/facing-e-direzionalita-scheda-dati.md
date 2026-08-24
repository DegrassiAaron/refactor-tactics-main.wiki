# Facing e direzionalità — scheda dati

> **Tipo:** scheda tecnica, non normativa. Gemella di [[Facing e direzionalità|facing-e-direzionalita]].
> Quella pagina risponde a «cosa decido in partita»; questa risponde a «qual è il modello, e chi ne è owner».

> **Già giocabile?** Lo stato di sviluppo delle feature citate qui è [in fondo alla pagina](#stato-di-sviluppo).

> ⚠️ **Questa pagina non decide niente.** Ogni riga ha un owner nel repository del gioco. Se una frase
> qui contraddice l'owner, ha ragione l'owner e la contraddizione va in `docs/DOC_CONFLICT_MATRIX.md`.

## Chi possiede cosa

| Domanda | Owner |
|---|---|
| L'orientamento come decisione | `docs/decisions/adr-0005-orientamento.md` — ⚠️ **§1 e §3 sono superate**, vale l'emendamento §2-bis |
| Rotazione come **capacità del personaggio**, facing nei micro-step, policy dichiarative | `docs/decisions/adr-0008-rotazione-e-policy-di-facing.md` |
| Il facing cambia più volte dentro il round | `D-020` |
| Il modello attuale | `D-060` |
| I sei lati come primitiva semantica | `D-126` (2026-08-13) |
| Le nove domande ancora aperte | `docs/OPEN_DECISIONS.md` |

⚠️ **La riga su ADR-0005 è la trappola di questa pagina.** Chi apre quell'ADR e legge §1 o §3 legge
testo **superato**: la parte viva è l'emendamento §2-bis, e il resto del modello sta in ADR-0008.

## Cosa non è ancora deciso

Nove domande aperte — `FAC-3`, `FAC-5`…`FAC-9`, `FAC-12`…`FAC-14` in `docs/OPEN_DECISIONS.md`, che
resta l'owner. Qui c'è solo l'elenco, per sapere **che cosa non si può inventare**:

- se una **reazione** possa girare chi reagisce;
- se `Interact` richieda di essere già rivolti verso l'oggetto, oppure ti ci giri;
- se **stati alterati** o **terreni** (ghiaccio, condotti) possano limitare la rotazione;
- se `Brace` debba proteggere **solo di fronte** invece che da ogni lato — oggi protegge da ogni lato;
- se girarsi **costi** punti movimento, o resti soltanto un tetto — oggi è un tetto, e ruotare fin lì
  è gratis;
- da dove «arriva» un colpo che **non parte da una casella**: una traiettoria, il centro di
  un'esplosione. Oggi la direzione è quella della cella di chi attacca, e il pannello *Direzione in
  entrata* del diagramma (`FromSource`, `FromTrajectory`, `FromImpactCenter`…) è **proposta aperta**;
- se **girare a forza** un avversario debba diventare un effetto a catalogo, come spingerlo o tirarlo.

### Chiuse di recente

| Data | Domanda | Risposta |
|---|---|---|
| 2026-08-10 | Personaggi diversi si girano di più o di meno l'uno dall'altro? | **Sì.** La rotazione dipende da *chi sei*, non solo da come ti sei mosso |
| 2026-08-13 | Il facing è fatto di sei lati, o di una banda frontale unica? | **Sei lati** (`D-126`), con gli archi scelti dalla singola abilità. La geometria di difesa, vista e Overwatch **non cambia** |

## Due primitive che sembrano una sola

È l'errore più facile del dominio, ed è già costato una riga di documentazione:

| Domanda | Primitiva |
|---|---|
| *da quale mio lato è arrivato questo colpo?* | le **sei direzioni relative** |
| *quale area sto sorvegliando o vedendo?* | l'**arco frontale**, cono `HexCone` a ~120° |

Coincidono solo **da vicino**. Già a due celle esistono posizioni che il cono lascia fuori e i tre lati
frontali comprendono. Per questo la difesa continua a usare il **cono**: sostituirlo coi tre lati
proteggerebbe di più, e sarebbe un cambio di bilanciamento mascherato da cambio di parole.

Una sola forma è condivisa da difesa, vista e Overwatch: **niente tre definizioni diverse di «davanti»**.

## Il modello, dal grafo al facing autorevole

![Movement + Facing System — UML: mappa e dati dell'azione, resolver runtime, confine semantico delle celle attraversate, regola del facing corrente, pivot finale, i quattro percorsi di movimento](images/wiki/technical/53_movement-facing-uml.png)

> 📌 `VIS-11` · v1.0 · 23 agosto 2026 · UE 5.8.1, con tre badge — `RUNTIME`, `CANON`, `IMPL. DEBT`.
> La riga che tiene insieme la figura sta in fondo: **tre librerie, tre domande diverse**.
> `URTHexPathLibrary` risponde a *«quale percorso è pianificabile?»*, `URTHexSimLibrary` a *«che cosa
> succede davvero durante il movimento simultaneo?»*, `URTMovementActionLibrary` a *«come attraversa
> questo stile di movimento?»*. Non è una gerarchia: sono responsabilità separate, e la figura nega
> esplicitamente che il pathfinding di Unreal sia l'autorità tattica.
>
> **Verificata su `Source/`**: `URTHexPathLibrary` 23 file, `URTHexSimLibrary` 25,
> `URTMovementActionLibrary` 13, `ERTHexDirection` 68, `ERTMovementStyle` 28, `FRTHexMoveResult` 12,
> `URTPerceptionLibrary` 5, `URTHexCombatLibrary` 24. `ERTMovementStyle` ha i cinque valori del
> diagramma e nient'altro.
>
> 🎯 **Il riquadro `FACING` è la regola di `adr-0008` in forma di contratto**: `FacingAt(k)` è la
> direzione dell'ultimo passo **completato**, il prossimo passo pianificato è input **non ammesso**, e
> i consumatori — copertura direzionale, arco frontale della percezione, geometria di reazione e
> Overwatch — leggono sempre il valore corrente. La figura la chiama *«no future-path leak into
> current state»*, che è l'invariante `#6` detta dal lato dei dati.
>
> ⚠️ **Due nomi del riquadro `URTHeroData` sono canone e non codice.** `MoveEndPivotMaxSteps` e
> `DashEndPivotMaxSteps` hanno **zero occorrenze** in `Source/`, mentre `MovePoints`, nello stesso
> riquadro, ne ha 11. I due campi sono decisi — `D-060`, `adr-0008` §1, con la tabella per eroe che
> [[la pagina del giocatore|facing-e-direzionalita]] pubblica — ma il **budget di pivot non è
> implementato**. La figura non distingue i due casi dentro il riquadro; questa nota lo fa al posto
> suo, ed è la stessa lacuna che `FAC-12` registra qui sopra.
>
> ℹ️ **Il riquadro `«FUTURE — E39»`** — `Blink`, `Swap`, `Recall` — è dichiarato senza forma del dato:
> non sono valori dell'enum corrente, e la figura lo scrive invece di disegnarli come se esistessero.

## Copertura degli scenari — fotografia del 2026-08-13

![Mappa di copertura degli scenari del facing](images/wiki/technical/23_facing-scenario-coverage-snapshot.png)

> 🔴 **Questa immagine è una fotografia datata, non un cruscotto.** È stata disegnata il 2026-08-13 e
> conteneva **già allora** due righe superate: dà per «da fare» uno scenario sul percorso curvo che
> **esiste** da quel giorno, e segna come «in lavorazione» un checkpoint dell'Overwatch che era **già
> chiuso**. I colori della sua legenda sono suoi e non corrispondono agli stati del Feature Registry.
>
> Fino al 2026-08-21 questa nota rimandava al blocco in fondo alla pagina, che era generato e diceva
> lo stato vivo. Non lo dice più: ⛔ è fermo al **2026-08-13** su `83fb5ee9`, cioè allo **stesso
> giorno** dell'immagine. Le due non si correggono più a vicenda — sono due fotografie della stessa
> data. Lo stato di oggi sta nel codice e nei test in `Source/RefactorTactics/`; il perché e le altre
> fonti sono in [[Stato delle feature|Stato-delle-feature]].

## Una nota per chi manutiene questa coppia

La pagina del giocatore conteneva fino al 2026-08-17 una sezione scritta a mano su *«che cosa il gioco
esegue già, e che cosa no»*. È stata rimossa perché il blocco generato dice la stessa cosa **con più
precisione** — nomina l'issue `#291` per l'input della rotazione dichiarata — e perché quella sezione
aveva già dimostrato di invecchiare in silenzio: dichiarava la meccanica non implementata fino al
2026-08-13, mentre `E16` era chiusa dal **2026-08-09**.

È il caso che giustifica la regola: lo stato non si scrive a mano da nessuna delle due parti della
coppia.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-13** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-FACING` · Release: `v0.1` · Roadmap: `E16.1, E16.2`  
> Stato: **IMPLEMENTING** · Gate: `6/10`  
> Scenario: `Spec.Facing.RearHitOnCoverIsTraced`  
> I pezzi che mancano li porta: `RT-FEAT-UI-PLANNING`  
> Il facing e' **stato di gioco autorevole** e il turno lo esegue: deriva dal movimento, un'azione con bersaglio riorienta prima di risolvere, e la difesa direzionale lo legge. Restano scoperti l'**input** della rotazione dichiarata (#291) e l'**indicatore in HUD** dell'arco frontale: la regola c'e', il modo di sceglierla e di vederla no.  
> Verificato il `2026-08-13` su `83fb5ee9`


## Fonti normative

- `docs/decisions/adr-0008-rotazione-e-policy-di-facing.md`
- `docs/decisions/adr-0005-orientamento.md` — solo l'emendamento §2-bis
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-020`, `D-060`, `D-126`
- `docs/OPEN_DECISIONS.md`
