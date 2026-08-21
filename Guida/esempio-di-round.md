# Esempio di un round

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

Immagina quattro unità. Non serve conoscere tutte le abilità: l'esempio serve a capire **quando** accadono le cose.

## Planning

La Squadra A pianifica:

- **Wraith:** una mobilità speciale in Dash;
- **Gadget:** un attacco che risolve nel Blast;
- entrambe le unità hanno anche un normale percorso di Move per la fine del round.

La Squadra B pianifica due normali Move e un attacco.

Nessuna squadra vede il piano completo dell'altra.

## Commit

Tutti confermano. Ora i piani sono bloccati.

## Dash

Wraith esegue prima la sua mobilità speciale. La sua posizione per il Blast può quindi essere diversa da quella vista durante il Planning.

Le unità che hanno pianificato **solo Move normale non si muovono ancora**.

## Blast

Gadget e gli altri attaccanti risolvono le loro azioni offensive secondo priorità e regole di targeting.

Questo significa che un nemico che aveva pianificato un normale Move è ancora nella posizione pre-Move durante il Blast, salvo che un Dash, una reazione o uno spostamento forzato lo abbia già mosso.

## Move

Solo adesso vengono risolti i percorsi normali. Collisioni, celle bloccate e cambi della topologia possono fermare un percorso prima della destinazione prevista.

## Cleanup

Il gioco aggiorna gli effetti di fine round e passa al Planning successivo.

## Cosa insegna l'esempio

- Pianificare un Move non permette di schivare automaticamente un attacco del Blast.
- Una mobilità speciale pre-Blast può invece cambiare la situazione prima degli attacchi.
- Il valore tattico nasce dal prevedere **la fase**, non soltanto la destinazione finale.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CORE-TURN` · Release: `v0.1` · Roadmap: `E2.2, E2.1`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Core.PhaseOrder`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CORE-PLAYBACK` · Release: `v0.1` · Roadmap: `E11.1`  
> Stato: **INTEGRATED** · Gate: `5/7`  
> Scenario: `Visual.Core.PhaseOrder`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-10** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-COMBAT-LOG` · Release: `v0.1` · Roadmap: `E11.3`  
> Stato: **RELEASE_READY** · Gate: `6/7`  
> Scenario: `Visual.Core.PhaseOrder`  
> Verificato il `2026-08-10` su `c634c50`


## Fonti normative

- `docs/gameplay/spec-sequenza-turno.md`
- `docs/balance/RT_ActionCatalog_v0.1.md`
