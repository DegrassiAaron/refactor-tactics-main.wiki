# TurnLog e determinismo — scheda dati

> **Tipo:** scheda tecnica, non normativa. Gemella di [[TurnLog e determinismo|turnlog-e-determinismo]].
> Quella pagina risponde a «cosa mi garantisce il gioco»; questa risponde a «qual è il modello, e chi ne è owner».

> **Già giocabile?** Lo stato di sviluppo delle feature citate qui è [in fondo alla pagina](#stato-di-sviluppo).

> ⚠️ **Questa pagina non decide niente.** Ogni riga ha un owner nel repository del gioco. Se una frase
> qui contraddice l'owner, ha ragione l'owner e la contraddizione va in `docs/DOC_CONFLICT_MATRIX.md`.

## Chi possiede cosa

| Domanda | Owner |
|---|---|
| Architettura del codice, confini fra logica e presentazione | `docs/technical/architecture/architettura-codice.md` |
| Simulazione esagonale, snapshot, hash | `docs/technical/systems/h6-hex-sim-spec.md` |
| Modalità di test e automazione | `docs/technical/tooling/test-automatico-unreal.md` |
| Corpus di test del determinismo | `docs/product/piano-canonico-mvp.md` — il runbook che li elencava è stato **cancellato** con `D-178`; i test restano, e sono in `Source/` |
| Verifier, invarianti di ri-simulazione | `docs/technical/piano-riduzione-hotspot.md` |
| Decisioni live nel TurnLog | `docs/decisions/adr-0004-finestre-di-reazione.md` §3 |

## Riprodurre non è ri-simulare

È la distinzione che la pagina del giocatore non fa, e senza la quale «replay» vuol dire due cose
diverse:

| | Cosa fa | Cosa **non** fa |
|---|---|---|
| **Replay Player** | riproduce una traccia registrata — è quello che si guarda (`RT-FEAT-REPLAY-ARCHIVE`, `#472`/`#999`) | non ricalcola |
| **Replay Verifier** | **ri-simula** dallo snapshot e confronta il risultato | non presenta |

### L'invariante del Verifier

```text
TurnLog decision → verifier → resolver → stesso risultato
```

Le decisioni di reazione **tornano dal TurnLog**: il Verifier le **consuma come input**, non le
richiede a nessuno (`#886`). Un Verifier che ri-simulasse *senza* usare la decisione registrata
romperebbe l'invariante — otterrebbe un risultato legittimo e diverso, che è il modo peggiore di
fallire, perché non sembra un errore.

Il legame con le finestre di reazione è `OpportunityId → Response` (ADR-0004 §3): vedi
[[Reazioni (scheda dati)|reazioni-overwatch-e-previsioni-scheda-dati]]. Una scelta live resta
deterministica perché diventa **dato**, non perché venga rifatta uguale.

## L'hash, e cosa ne resta fuori

L'hash è **indipendente dalle permutazioni**: due esecuzioni che producono gli stessi eventi danno lo
stesso hash anche se il container interno li ha visitati in ordine diverso. Serve a distinguere una
divergenza vera da un falso allarme d'ordinamento.

Non tutto ciò che viaggia nel TurnLog entra nell'hash. Il caso pinnato da un test:

> `RefactorTactics.TurnLog.BaseActionIdSurvivesRoundTripAndStaysOutOfHash`
>
> `BaseActionId` **sopravvive** alla serializzazione e **resta fuori** dall'hash.

Un campo che identifica senza determinare l'esito non deve entrare nel confronto: se ci entrasse,
aggiungere un identificatore diventerebbe una divergenza di gioco.

### I test che tengono ferma la proprietà

| Test | Cosa pinna |
|---|---|
| `Simulation.ChecksumStableAcrossPermutations` | l'ordine di visita non cambia l'hash |
| `Simulation.StateHashDistinguishesOutcomes` | ma un esito diverso **sì** — un hash che non distingue non serve a niente |
| `Replay.Verifier.ResimulationIsDeterministic` | la ri-simulazione su uno scenario con decisioni reali |

Le due righe in alto vanno lette insieme: la prima da sola descriverebbe anche un hash costante.

## Il confronto guarda il contesto prima del contenuto

Il file serializzato porta **versione del formato** e **topologia della mappa**. Il confronto fra due
tracce le legge per prime: un formato diverso non viene scambiato per una divergenza di gioco.

## Le tre modalità sono un test, non tre implementazioni

`Visual` · `Fast` · `Headless` devono produrre **lo stesso esito logico**. L'equivalenza è essa stessa
una verifica: se un modo divergesse, vorrebbe dire che la presentazione sta decidendo qualcosa — cioè
che l'invariante «la presentazione non decide niente» è rotta, non che un modo è più preciso.

## Una nota per chi manutiene questa coppia

Fino al **2026-08-17** questa pagina aveva **zero** `wiki_refs`: parlava di determinismo, TurnLog e
replay senza che alcuna feature la dichiarasse, e teneva al loro posto una riga scritta a mano —
*«implementato e verificato»* — che è esattamente l'affermazione che il registry esiste per non far
scrivere a mano.

Le cinque feature ora mappate sono giustificate una per sezione: determinismo e TurnLog dal corpo
della pagina, il replay da *«A cosa serve»*, harness e golden dalle *«tre modalità di esecuzione»*.

⚠️ **Resta scoperta** `RT-FEAT-UI-REPLAY-VIEWER`: è UI, e questa pagina non descrive uno schermo.
Non ha una pagina Wiki, ed è una delle 24 feature `v0.1` senza alcun riferimento.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-16** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CORE-DETERMINISM` · Release: `v0.1` · Roadmap: `E12.1, E12.6`  
> Stato: **INTEGRATED** · Gate: `6/8`  
> Scenario: `RT_Showcase_Relay_v01`  
> Verificato il `2026-08-16` su `79633a3`



> ⛔ **Fotografia ferma al 2026-08-10** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CORE-TURNLOG` · Release: `v0.1` · Roadmap: `E12.1, E12.6`  
> Stato: **RELEASE_READY** · Gate: `7/8`  
> Scenario: `Visual.Core.PhaseOrder`  
> Verificato il `2026-08-10` su `51b5afa`



> ⛔ **Fotografia ferma al 2026-08-10** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REPLAY-ARCHIVE` · Release: `v0.2` · Roadmap: `E12`  
> Stato: **INTEGRATED** · Gate: `4/6`  
> Scenario: `—`  
> Verificato il `2026-08-10` su `b9c096c`



> ⛔ **Fotografia ferma al 2026-08-11** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TEST-SCENARIO-HARNESS` · Release: `v0.1` · Roadmap: `E15.3`  
> Stato: **INTEGRATED** · Gate: `6/8`  
> Scenario: `Movement.Basic`  
> Verificato il `2026-08-11` su `eb3cc42`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TEST-GOLDEN` · Release: `v0.1` · Roadmap: `E15.1, E15.2, E15.4, E15.5`  
> Stato: **IMPLEMENTING** · Gate: `3/8`  
> Scenario: `RT_Showcase_Relay_v01`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/technical/architecture/architettura-codice.md`
- `docs/technical/systems/h6-hex-sim-spec.md`
- `docs/technical/tooling/test-automatico-unreal.md`
- `docs/decisions/adr-0004-finestre-di-reazione.md`
