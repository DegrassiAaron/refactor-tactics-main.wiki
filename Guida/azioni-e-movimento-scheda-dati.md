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

## Quattro assi che la parola «condizione» confonde

Un'azione è una definizione con una lista di **effetti atomici** — `Damage`, `Heal`, `Shield`, `Push`,
`Pull`, `Status`, `DamageReduction`, `SetDoorState`, `SelfReposition`, `CancelDisplacement`,
`CancelStatus` e poche altre. L'effetto porta poco: che cosa fa, quanto, con quale tag di status e per
quanto tempo.

La tentazione ricorrente è di appendere all'effetto una «condizione» generica. Sotto quella singola
parola stanno però **quattro domande diverse**, che nel progetto hanno già quattro proprietari:

| Domanda | Come si chiama | Dove vive |
|---|---|---|
| *Chi viene individuato dall'azione?* | targeting / acquisizione | forma, `MovementStyle`, sistema predittivo |
| *Fra i bersagli acquisiti, chi riceve **questo** effetto?* | instradamento per destinatario | **non esiste ancora** — vedi `Circular Tide` variante `Impact` |
| *Come cambia un effetto in base allo stato del bersaglio?* | modificatore condizionale | resta un **modificatore del singolo colpo** |
| *Quando viene valutata l'azione o la reazione?* | trigger, decision boundary, prediction boundary | sistemi Reaction e Predictive |

> **La regola che le tiene separate:** un effetto atomico non deve diventare il contenitore universale
> di targeting, movimento, reazione, boundary predittivo e interazione col mondo.

Tre esempi reali di che cosa **non** va scritto come condizione sull'effetto:

```text
"colpisce chi attraversa"       → è MovementStyle = LinearPass       (Passing Blade)
"se il nemico entra nella cella" → è una Predictive Action            (Intercept Shot)
"se il bersaglio è bagnato, +8"  → è un modificatore dello stesso hit  (Linear Discharge)
```

L'ultimo merita una precisazione, perché è quello su cui si sbaglia più spesso: `24 + 8` deve restare
**un colpo solo**. Trasformarlo in due eventi `Damage` separati cambierebbe il TurnLog, e la combo è
già eseguibile end-to-end oggi — non serve un framework generico per renderla giocabile.

**Quando si può aggiungere un asse nuovo**, e sono sei condizioni tutte insieme: esiste un consumer
reale della v0.1; il comportamento non appartiene già a un asse esistente; è verificabile end-to-end;
ha TurnLog e replay coerenti; non richiede una diramazione per `ActionId` nel core; e non introduce un
mini-linguaggio arbitrario.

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

I due limiti hanno anche un nome: `StepBudget` — *quanto lontano arrivi* — e `MoveBudget` — *quanta
asperità assorbi*.

### Il legame movimento ↔ azione è deciso, e ha una forma precisa

> 🔵 **Aggiornato il 2026-08-20.** Questo paragrafo diceva che *«un Move lungo toglie precisione»* era
> **candidato, non canone**, e che il profilo di movimento cambiava solo distanza, rumore ed
> esposizione. Non è più così: `AE-2` è **chiusa positivamente**, con owner
> `docs/gameplay/spec-compatibilita-azioni-movimento.md` e feature
> `RT-FEAT-ACTION-MOVEMENT-COMPAT` — il blocco in fondo dice quanto ne esegue il gioco.

Il profilo di movimento può rendere una skill **normale, ridotta o non pianificabile**. La forma
scelta non è una matrice abilità × profilo, ma **una soglia**:

```text
sull'azione   MinStability
sul profilo   Stability

Stability ≥ MinStability      →  azione normale
Stability inferiore di 1      →  azione ridotta
Stability troppo bassa        →  non pianificabile
```

Il vantaggio è misurato, non estetico: circa **31 interi** al posto di circa **124 celle** di una
matrice. Pochi dati, monotona, deterministica, e soprattutto leggibile in Planning — perché il
giocatore vede l'effetto mentre sceglie il movimento.

> 🎯 **In Planning si mostra il risultato, non il delta.** `Range 6 → 4` è leggibile; `−2 range`
> obbliga a fare un conto per sapere che cosa succede davvero.

**Due cose che il modello tiene fuori dalla baseline**, e conviene sapere perché:

| | |
|---|---|
| `ENHANCED` | *«più corri, più forte colpisci»* **non** fa parte della soglia. La soglia degrada, non potenzia |
| fatti del percorso | celle percorse, dislivello, superfici, hazard attraversati, percorso troncato — si conoscono **dopo** la risoluzione, mentre il profilo si conosce già in Planning. Sono materia di `AE-3`, non di questa decisione |

La distinzione è la ragione per cui il modello resta pianificabile: tutto ciò che decide la legalità
di un'azione deve essere noto **quando la scegli**.

### I profili non sono ancora entità

`Sneak` · `Move` · `Sprint` · `Withdraw` sono oggi nomi, non oggetti autorabili. Perché il modello
funzioni devono dichiarare almeno `Id`, `StepBudget`, `MoveBudget` e `Stability`.

## Conflitti aperti

Da leggere in `docs/DOC_CONFLICT_MATRIX.md` e `docs/OPEN_DECISIONS.md` — **non risolti qui**.

| | |
|---|---|
| `AE-4` | L'**economia delle risorse** è dichiarata in tre posti che non concordano: `ARTUnit` (`MaxEnergy = 100`, `EnergyPerTurn = 25`), il catalogo eroi (risorsa firma per personaggio, cap **4**, ricarica **1**) e il **costo**, che non è nemmeno un campo del catalogo azioni — `EnergyCost` vive su `URTActionData`, il data asset legacy, non su `FRTActionDef`. Il cooldown è a posto; la risorsa no |
| `D-116` | `Sprint` è **ancora pre-`Blast` nel codice**: D-116 lo riporta nella fase `Move` |
| `AE-3` | I **fatti del percorso** — celle percorse, dislivello, superfici, hazard, percorso troncato — possono modificare un effetto? Fuori dalla baseline `Stability` finché non è deciso |
| `AE-5` | `Sneak` non ha ancora `StepBudget`, `MoveBudget`, `Stability`, rumore né svantaggi dichiarati |
| `AE-6` | `Wait` restituisce risorsa firma? Oggi non concede **nulla** in automatico: né armatura, né precisione, né furtività, né bonus di reazione |
| `AE-7` | `Dash + Attack + Move` è illegale come regola generale, perché `Dash` e `Move` competono sullo stesso slot. Resta registrata come **possibile eccezione dichiarata nel kit** di un eroe, con un costo suo |
| `FAC-12` | Il **pivot** consuma Movement Point? Oggi no: il budget di rotazione è in **step**, separato. Owner `#339` |

> ⚠️ **Un buco senza owner, dichiarato.** Oggi `Sprint` nega la reazione **quando viene eseguito**, e
> l'esecuzione avviene nella fase `Dash`. Ma `D-116` sposta `Sprint` dopo il `Blast`: aspettare
> l'esecuzione per negare la reazione diventerebbe **troppo tardi**. La domanda — *il costo si applica
> al piano o all'esecuzione?* — non ha ancora un identificativo in `OPEN_DECISIONS.md`.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-11** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-EQUIPMENT` · Release: `v0.1` · Roadmap: `E7.1, E7.2, E7.3, E7.4, E7.5`  
> Stato: **IMPLEMENTING** · Gate: `1/8`  
> Scenario: `Spec.Reaction.AnchorCancelsPush`  
> Verificato il `2026-08-11` su `891534c`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-PATHFINDING` · Release: `v0.1` · Roadmap: `E2.2`  
> Stato: **RELEASE_READY** · Gate: `6/7`  
> Scenario: `Movement.Basic`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-ENGINE` · Release: `v0.1` · Roadmap: `E4.1, E4.3, E4.8`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Movement.Collision`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-17** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-GENERIC` · Release: `v0.1` · Roadmap: `E4.4, E4.6, E4.7`  
> Stato: **IMPLEMENTING** · Gate: `3/9`  
> Scenario: `Combat.BasicAttack`  
> I pezzi che mancano li porta: `RT-FEAT-REACTION-OVERWATCH` · `RT-FEAT-OBJECTIVE-SYSTEM`  
> Quattro azioni generiche su sette sono complete: `Wait`, `Move`, `BasicAttack`, `Guard`. `Brace` funziona ma come reazione; `Interact` dichiara l'apertura della porta ma non ha ancora un produttore lato giocatore; di `Overwatch` il resolver costruisce le opportunity, e quello che manca è la UI con cui rispondere.  
> Verificato il `2026-08-17` su `a3affe04`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-MOVE-PROFILES` · Release: `v0.1` · Roadmap: `E4.2, E4.5`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Movement.Charge`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-BASIC-ATTACK-PROFILES` · Release: `v0.1` · Roadmap: `E4`  
> Stato: **RELEASE_READY** · Gate: `7/9`  
> Scenario: `Combat.BasicAttack`  
> Verificato il `2026-08-09` su `8a43866`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-DASH-DISPLACEMENT` · Release: `v0.1` · Roadmap: `E2.5, E2.5`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Combat.PushResistance`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-COOLDOWNS` · Release: `v0.1` · Roadmap: `E4.4`  
> Stato: **TESTABLE** · Gate: `6/9`  
> Scenario: `Spec.ActionEconomy.CooldownBlocksWithSlotFree`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-BUDGET` · Release: `v0.2` · Roadmap: `E38`  
> Stato: **DEFERRED** · Gate: `0/9`  
> Scenario: `—`  
> Verificato il `—` su `—`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-MOVEMENT-COMPAT` · Release: `v0.2` · Roadmap: `E38`  
> Stato: **SPECIFIED** · Gate: `1/9`  
> Scenario: `Spec.ActionEconomy.MoveImpairsPrecision (pianificato)`  
> Verificato il `—` su `—`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-SUPERS` · Release: `v0.2` · Roadmap: `—`  
> Stato: **IMPLEMENTING** · Gate: `0/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/gameplay/spec-economia-del-turno.md`
- `docs/gameplay/spec-tassonomia-movimento.md`
- `docs/gameplay/spec-sequenza-turno.md`
- `docs/decisions/adr-0008-rotazione-e-policy-di-facing.md`
- `docs/balance/RT_ActionCatalog_v0.1.md`
- `docs/DOC_CONFLICT_MATRIX.md`
