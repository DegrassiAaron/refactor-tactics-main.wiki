# TurnLog e determinismo

> **Tipo:** pagina tecnica orientata al giocatore curioso, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

Ogni turno lascia un **registro** di cosa è stato pianificato, cosa è successo e come è finito. Non è
un log di debug: è la fonte da cui il gioco ricostruisce il turno.

Da lì viene la garanzia che regge tutto il resto: **stesso punto di partenza, stessi input, stesso
risultato**. Le animazioni raccontano un esito già calcolato — non lo decidono, e non c'è niente che
dipenda dalla velocità del tuo computer.

![TurnLog e determinismo: intenti accettati, eventi risolti, stato finale e gli usi del log](images/wiki/core/10_turnlog-determinismo.png)

## Il TurnLog è la verità del turno

Ogni turno produce un registro di ciò che è successo. Non è un log di debug scritto a lato: è **la fonte** da
cui il gioco ricostruisce il turno.

Contiene tre cose:

- **intenti accettati** — cosa ha pianificato ciascuna unità;
- **eventi risolti** — movimenti, attacchi, danni, stati, reazioni, in ordine;
- **stato finale** — il risultato del turno.

Le voci hanno un ordine totale e un hash **indipendente dalle permutazioni**: due esecuzioni che producono gli
stessi eventi danno lo stesso hash anche se il container interno li ha visitati in ordine diverso. È il modo
per accorgersi di una divergenza vera senza inseguire falsi allarmi.

## Che cosa significa deterministico

> Stesso snapshot + stesso seed + stesse regole = stesso log e stesso stato finale.

Da qui discende una regola che vale in tutto il progetto: **la presentazione non decide niente**. Animazioni,
VFX e rallentamenti raccontano un esito già calcolato; se cambiassero il risultato, il replay non
combacerebbe più.

Per questo il tempo reale non entra nella logica: una finestra di reazione ha un esito che dipende dalla
risposta, non da quanti millisecondi sono passati.

## Le tre modalità di esecuzione

![Modalità di test Visual, Fast e Headless, e il contenuto del log deterministico](images/wiki/technical/16_test-modes-log.png)

| Modo | Cosa fa |
|---|---|
| **Visual** | playback osservabile, con la presentazione completa |
| **Fast** | mondo reale senza attese di presentazione |
| **Headless** | nessun rendering, eseguibile da riga di comando |

I tre modi devono produrre **lo stesso esito logico**, e questa equivalenza è essa stessa un test: se un modo
divergesse, vorrebbe dire che la presentazione sta decidendo qualcosa.

> La figura ha la prima colonna tagliata nel ritaglio d'origine; la tabella qui sopra è la versione completa.

## A cosa serve

- **Replay** — rieseguire un turno o una partita e ottenere lo stesso risultato.
- **Test automatici** — uno scenario che fallisce dice *che* qualcosa non va; il log dice *dove*.
- **Debug** — ogni fallimento riporta turno, fase, micro-step, unità, cella e codice di motivo.
- **Audit** — capire perché un'azione ha prodotto un certo esito, senza congetture.

Il file serializzato porta con sé la versione del formato e la topologia della mappa, e il confronto fra due
tracce guarda **il contesto prima del contenuto**: un formato diverso non viene scambiato per una divergenza
di gioco.

## Cosa deve ricordare il giocatore

> **Se due partite partono uguali e ricevono gli stessi input, finiscono uguali.** Non c'è margine nascosto e
> non c'è nulla che dipenda dalla velocità del tuo computer.

## Collegamenti

- [[Struttura del round|struttura-del-round]]
- [[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]]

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
- `docs/technical/tooling/test-automatico-unreal.md`
- `docs/technical/systems/h6-hex-sim-spec.md`

---

## Per sviluppatori

Che cosa entra nell'hash e che cosa no, la differenza fra riprodurre e ri-simulare, e come una
decisione live resta deterministica: la scheda tecnica è
[[TurnLog e determinismo (scheda dati)|turnlog-e-determinismo-scheda-dati]], ed è un documento
**separato per scelta**. Questa pagina risponde a «cosa mi garantisce il gioco»; quella risponde a
«qual è il modello, e chi ne è owner».
