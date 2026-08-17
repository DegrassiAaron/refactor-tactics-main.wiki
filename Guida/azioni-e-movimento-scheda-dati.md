# Azioni e movimento — scheda dati

> **Tipo:** scheda tecnica, non normativa. Gemella di [[Azioni e movimento|azioni-e-movimento]].
> Quella pagina risponde a «cosa decido in partita»; questa risponde a «quali sono i numeri, e chi ne è owner».

> **Già giocabile?** Lo stato di sviluppo delle feature citate qui è [in fondo alla pagina](#stato-di-sviluppo).

> ⚠️ **Questa pagina non decide niente.** Ogni riga ha un owner nel repository del gioco. Se una frase
> qui contraddice l'owner, ha ragione l'owner e la contraddizione va in `docs/DOC_CONFLICT_MATRIX.md`.

## Chi possiede cosa

L'economia del turno è l'unico posto del progetto dove **quattro documenti diversi** decidono quattro
limiti diversi. La spec di economia non li sostituisce: possiede solo **come si tengono insieme**.

| Domanda | Owner |
|---|---|
| Come i quattro budget si tengono insieme | `docs/gameplay/spec-economia-del-turno.md` |
| Gli slot | `D-028` (Decision Log) |
| I profili di movimento | `D-015` · `docs/gameplay/spec-tassonomia-movimento.md` |
| Il budget di pivot e la policy di facing | `D-060` · `docs/decisions/adr-0008-rotazione-e-policy-di-facing.md` |
| **I numeri** — danni, costi, cooldown | `docs/balance/RT_ActionCatalog_v0.1.md` |
| L'ordine delle fasi | `docs/gameplay/spec-sequenza-turno.md` |
| Overwatch | `docs/gameplay/brief-azioni-generiche-overwatch.md` |

## I quattro budget

| Budget | Unità | Domanda |
|---|---|---|
| slot | movimento · principale · reazione | *cosa posso fare?* |
| Movement Point | MP | *fin dove arrivo?* |
| budget di pivot | step | *con quale orientamento ci arrivo?* |
| cooldown e risorsa firma | turni · punti | *ogni quanto posso ripeterlo?* |

Non si convertono l'uno nell'altro, ed è la proprietà che il resto poggia sopra: un'azione vietata deve
poter dire **quale dei quattro** la sta vietando, con reason code distinti.

## Non è un sistema di Action Point

La differenza non è terminologica. Con gli AP due azioni leggere valgono una pesante e la legalità è una
**sottrazione**; qui la legalità è **strutturale** — `Guard` e `BasicAttack` non si sommano perché
occupano la stessa cosa, non perché il totale sfori.

> **Chiuso il 2026-08-12** — [D-114](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md),
> issue [#604](https://github.com/DegrassiAaron/refactor-tactics-main/issues/604). La proposta di
> sostituire gli slot con una **capacità numerica** è respinta, e la ragione è la frase qui sopra letta
> al contrario: *due azioni leggere non valgono una pesante*, e senza una grandezza non c'è modo di
> farle valere.

### La nota terminologica che sembra contraddirlo

Il catalogo registra `Slot ≡ Action Points` come **sinonimo**: il workbook
`RefactorTactics_Balance_Matrices_v0.1.xlsx` modella gli stessi slot come risorse `RES_ACTION` (cap 2)
e `RES_REACTION` (cap 1). È un sinonimo ammesso **nei soli documenti di bilanciamento**, non un secondo
sistema — e quel workbook resta `RESEARCH`
([D-023](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md)).

## Il peso si paga in drawback, non in costo

Se non esiste una grandezza da spendere, resta la domanda che il costo risolveva: come si impedisce a
un'azione forte di dominare quella debole, se occupano lo stesso slot? La risposta è uno **svantaggio
dichiarato sull'azione stessa** — comportamento che il catalogo già aveva, promosso a regola da `D-114`.

Le forme sono **quattro**, misurate sul catalogo e non dedotte:

```text
cooldown                    HeavyAttack: 2 contro 1
status auto-inflitto        Sprint → Exposed · Brace → Root
rinuncia alla reazione      Sprint
slot diverso dall'atteso    Charge è mobilità e occupa la PRINCIPALE
```

| Azione | Guadagna | Paga |
|---|---|---|
| `HeavyAttack` contro `PrecisionAttack` | **35** danni contro 24 | cooldown **2** contro 1 |
| `Sprint` contro `Move` | 8 MP contro 5 | `Status.Exposed` (+5 al primo danno diretto) e nessuna reazione |
| `Brace` | tiene da ogni lato, a ogni colpo | si radica da sé: `Root` |
| `Charge` | arriva addosso al bersaglio | occupa la **principale**, non il movimento |

> I numeri sono quelli dell'owner doc al 2026-08-12 e servono da evidenza della regola, non da catalogo:
> l'owner resta `RT_ActionCatalog_v0.1.md`. Se divergono, ha ragione il catalogo.

**Criterio di revisione del catalogo.** Se due azioni occupano lo stesso slot e una domina l'altra in
ogni situazione, la correzione **non** è dare un costo alla più forte: è dichiararle un drawback, oppure
fonderle. Un'azione pesante che non ne dichiara nessuno non è bilanciata in un altro modo — è un
**difetto di dato**.

## Che cosa dichiara un piano

Percorso di movimento · azione principale · reazione (se disponibile) · facing finale · fallback.

Bersaglio, cella, area, direzione, destinazione e politica di trigger sono **parametri** di quelle voci,
non voci in più. È la ragione per cui il piano non cresce quando cresce il kit.

| Voce del piano | Slot | Fase di risoluzione | Esempi |
|---|---|---|---|
| mobilità speciale | Movimento | `Dash` | `Dash`, `Leap`, `Reposition` |
| movimento normale | Movimento | `Move` | profili `Sneak` · `Move` · `Sprint` · `Withdraw` |
| azione principale | Principale | dipende dall'azione | `BasicAttack`, `Interact`, `Charge` → `Blast` · `Guard`, `Brace`, `Overwatch`, `CreateCover` → `Prep` |
| reazione | Reazione | al trigger | `Counter`, `Intercept`, `Deflect` |
| facing finale | — | fine `Move` | rotazione dichiarata entro il budget di pivot |

`Charge` sta nella riga della **principale**, non del movimento: è la quarta forma di drawback, non
un'eccezione.

## Cosa cambia dopo la v0.1

**I limiti diventeranno cinque** — [D-117](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md).
Oggi i Movement Point rispondono da soli a «fin dove arrivo?», e per questo distanza e terreno
accidentato consumano lo stesso numero. D-117 li separa: i **passi** diranno quanto lontano si arriva, i
**Movement Point** quanta asperità si assorbe. Serve a rendere esprimibile «indifferente al terreno
rotto **senza** essere più veloce», che oggi non si può dire. Numeri provvisori, banco di prova il
playtest.

Il legame fra movimento scelto e azione possibile — *un Move lungo toglie precisione* — è **candidato,
non canone**: il modello corrente dice che il profilo di movimento cambia distanza, rumore ed
esposizione, e finisce lì. Lo stato è nel blocco `RT-FEAT-ACTION-MOVEMENT-COMPAT` in fondo.

## Conflitti aperti

Da leggere in `docs/DOC_CONFLICT_MATRIX.md` e `docs/OPEN_DECISIONS.md` — **non risolti qui**.

| | |
|---|---|
| `AE-4` | L'**economia delle risorse** è dichiarata in tre posti che non concordano: `ARTUnit` (`MaxEnergy = 100`, `EnergyPerTurn = 25`), il catalogo eroi (risorsa firma per personaggio, cap **4**, ricarica **1**) e il **costo**, che non è nemmeno un campo del catalogo azioni — `EnergyCost` vive su `URTActionData`, il data asset legacy, non su `FRTActionDef`. Il cooldown è a posto; la risorsa no |
| `D-116` | `Sprint` è **ancora pre-`Blast` nel codice**: D-116 lo riporta nella fase `Move` |

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-EQUIPMENT -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-EQUIPMENT` · Release: `v0.1` · Roadmap: `E7.1, E7.2, E7.3, E7.4, E7.5`  
> Stato: **IMPLEMENTING** · Gate: `1/8`  
> Scenario: `Spec.Reaction.AnchorCancelsPush`  
> Verificato il `2026-08-11` su `891534c`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-EQUIPMENT -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-MAP-PATHFINDING -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-MAP-PATHFINDING` · Release: `v0.1` · Roadmap: `E2.2`  
> Stato: **RELEASE_READY** · Gate: `6/7`  
> Scenario: `Movement.Basic`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-MAP-PATHFINDING -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-ENGINE -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-ENGINE` · Release: `v0.1` · Roadmap: `E4.1, E4.3, E4.8`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Movement.Collision`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-ENGINE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-GENERIC -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-GENERIC` · Release: `v0.1` · Roadmap: `E4.4, E4.6, E4.7`  
> Stato: **IMPLEMENTING** · Gate: `3/9`  
> Scenario: `Combat.BasicAttack`  
> I pezzi che mancano li porta: `RT-FEAT-REACTION-OVERWATCH` · `RT-FEAT-OBJECTIVE-SYSTEM`  
> Quattro azioni generiche su sette sono complete: `Wait`, `Move`, `BasicAttack`, `Guard`. `Brace` funziona ma come reazione; `Interact` dichiara l'apertura della porta ma non ha ancora un produttore lato giocatore; di `Overwatch` il resolver costruisce le opportunity, e quello che manca è la UI con cui rispondere.  
> Verificato il `2026-08-17` su `a3affe04`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-GENERIC -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-MOVE-PROFILES -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-MOVE-PROFILES` · Release: `v0.1` · Roadmap: `E4.2, E4.5`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Movement.Charge`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-MOVE-PROFILES -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-BASIC-ATTACK-PROFILES -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-BASIC-ATTACK-PROFILES` · Release: `v0.1` · Roadmap: `E4`  
> Stato: **RELEASE_READY** · Gate: `7/9`  
> Scenario: `Combat.BasicAttack`  
> Verificato il `2026-08-09` su `8a43866`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-BASIC-ATTACK-PROFILES -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-DASH-DISPLACEMENT -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-DASH-DISPLACEMENT` · Release: `v0.1` · Roadmap: `E2.5, E2.5`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Combat.PushResistance`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-DASH-DISPLACEMENT -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-COOLDOWNS -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-COOLDOWNS` · Release: `v0.1` · Roadmap: `E4.4`  
> Stato: **TESTABLE** · Gate: `6/9`  
> Scenario: `Spec.ActionEconomy.CooldownBlocksWithSlotFree`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-COOLDOWNS -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-BUDGET -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-BUDGET` · Release: `v0.2` · Roadmap: `E38`  
> Stato: **DEFERRED** · Gate: `0/9`  
> Scenario: `—`  
> Verificato il `—` su `—`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-BUDGET -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-MOVEMENT-COMPAT -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-MOVEMENT-COMPAT` · Release: `v0.2` · Roadmap: `E38`  
> Stato: **SPECIFIED** · Gate: `1/9`  
> Scenario: `Spec.ActionEconomy.MoveImpairsPrecision (pianificato)`  
> Verificato il `—` su `—`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-MOVEMENT-COMPAT -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-SUPERS -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-SUPERS` · Release: `v0.2` · Roadmap: `—`  
> Stato: **IMPLEMENTING** · Gate: `0/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-SUPERS -->

## Fonti normative

- `docs/gameplay/spec-economia-del-turno.md`
- `docs/gameplay/spec-tassonomia-movimento.md`
- `docs/gameplay/spec-sequenza-turno.md`
- `docs/decisions/adr-0008-rotazione-e-policy-di-facing.md`
- `docs/balance/RT_ActionCatalog_v0.1.md`
- `docs/DOC_CONFLICT_MATRIX.md`
