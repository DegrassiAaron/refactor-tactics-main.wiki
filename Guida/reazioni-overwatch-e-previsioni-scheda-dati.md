# Reazioni, Overwatch e predizione — scheda dati

> **Tipo:** scheda tecnica, non normativa. Gemella di [[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]].
> Quella pagina risponde a «cosa decido in partita»; questa risponde a «qual è il modello, e chi ne è owner».

> **Già giocabile?** Lo stato di sviluppo delle feature citate qui è [in fondo alla pagina](#stato-di-sviluppo).

> ⚠️ **Questa pagina non decide niente.** Ogni riga ha un owner nel repository del gioco. Se una frase
> qui contraddice l'owner, ha ragione l'owner e la contraddizione va in `docs/DOC_CONFLICT_MATRIX.md`.

## Le due viste d'insieme

![Reaction Tactic System: opportunity e decision boundary, Overwatch, Brace e Reaction Profile, declared contro executable, Reaction Clash](images/wiki/technical/54_reaction-tactic-system.png)

> 📌 **Sostituisce la coppia del 19 agosto**, che questa pagina teneva con quattro riquadri illeggibili
> dichiarati in nota. `VIS-12` · v1.0 · 23 agosto 2026 · UE 5.8.1, e si autodichiara `CURRENT RUNTIME`
> accanto a `DESIGN NOT WIRED` — due stati diversi nella stessa figura, e la distinzione è esplicita
> riquadro per riquadro.
>
> **Verificata contro gli owner doc e contro `Source/`, e coincide**: cardinalità `≤1 / ≥2`, Overwatch
> sul Main con lo slot Movement riservato al profilo `Withdraw` (2 MP), `3.0 s` di decisione, timeout
> deterministico `HOLD`, nessuna finestra dentro una finestra. I sei valori del riquadro
> `ERTReactionTrigger` sono quelli dell'enum, nell'ordine dell'enum.
>
> **Non dice** il tetto `MaxPromptsPerReaction() = 3`, che questa pagina enuncia più sotto in
> *Parametri*. È un'omissione, non una divergenza.

![Reaction Tactic System — UML: opportunity key, reaction profile catalog, brace profile flow, privacy boundary e Reaction Clash](images/wiki/technical/55_reaction-tactic-uml.png)

**Che cosa di questa UML esiste davvero.** La coppia precedente aveva quattro nomi che il codice non
portava. Questa non ne ha nessuno: ogni tipo del diagramma è un simbolo di `Source/`.

| Nel diagramma | In `Source/` |
|---|---|
| `FRTReactionOpportunity` | **esiste** — 16 file |
| `FRTReactionOpportunityKey` | **esiste** — 7 file |
| `URTReactionOpportunityLibrary` | **esiste** — 20 file |
| `FRTReactionProfileDef` · `FRTReactionResponseDef` | **esistono** — 3 e 2 file |
| `URTCatalogLibrary` | **esiste** — 58 file |
| `FRTReactionParticipant` · `FRTContestedBoundary` · `FRTContestedLock` · `FRTManeuverDef` · `ERTGrammarIntent` | **esistono** — 3 file ciascuno |

La riga che conta è l'ultima, e la figura la tratta come merita: quei cinque tipi **esistono ma non
sono cablati al resolver principale**. Il Reaction Clash è logica pura — `IsContested()`,
`SortParticipantsCanonically()`, `CompareGrammarIntents()` — che nessuno chiama ancora dalla
risoluzione. Nel diagramma la freccia verso il resolver è tratteggiata e barrata, non piena.

> ⚠️ **`ERTGrammarIntent` è marcata «proposed for playtest».** I tre valori `Stand · Read · Shift`
> sono nel codice, ma la grammatica che li ordina — `READ > STAND`, `STAND > SHIFT`, `SHIFT > READ` —
> è una proposta da banco di prova, non gameplay canonico.

## Chi possiede cosa

| Domanda | Owner |
|---|---|
| Quando si apre una finestra, e come si committa | `docs/decisions/adr-0004-finestre-di-reazione.md` |
| Overwatch universale, profilo per eroe, costo | `docs/gameplay/brief-azioni-generiche-overwatch.md` |
| Reaction Profile, Clash contested, grammatica | `docs/gameplay/spec-reaction-clash-e14.md` |
| Riserva di tempo, grace, costo del timeout | `docs/gameplay/spec-decision-time-bank.md` |
| Ordine delle fasi in cui tutto questo vive | `docs/gameplay/spec-sequenza-turno.md` |
| Stato eseguibile di ogni feature | `docs/roadmap/feature-registry.yaml` → blocchi in fondo |

## Il modello, in una regola sola

Tutte le reazioni — difensive e Overwatch — usano `opportunity → commit` (ADR-0004 §2). **Il tipo di
finestra non è dichiarato: deriva dalla cardinalità.**

```text
Reaction armata
  └─ trigger valutato                  ← funzione PURA sullo snapshot
       └─ FRTReactionOpportunity { AllowedResponses[] }
            ├─ AllowedResponses ≤ 1 → commit immediato, NESSUN boundary
            └─ AllowedResponses ≥ 2 → decision boundary + finestra
```

`Reactions.NoResolverWait` conserva il suo significato, precisato: **il trigger resta puro**, è il
*commit* che può richiedere input, ed è un passo distinto e successivo.

`Counter`, `Deflect`, `Shield`, `Cleanse` restano casi degeneri: una sola risposta legale, nessuna
finestra. `Brace` **no** — vedi sotto.

### `Brace` — [D-047](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md)

`Brace` arma un **Reaction Profile**. La sua cardinalità è 1 **per il profilo base**, non per natura:
la risposta universale è `Hold Ground` (−10 a ogni danno diretto, blocco della prima spinta), che è il
comportamento già in partita. Un profilo d'eroe che dichiara una **seconda** risposta legale porta la
cardinalità a ≥ 2 e apre il boundary **con la regola qui sopra**, senza aggiungerne una nuova.

## `Automatic` · `Conditional` · `FastSelect` — regimi, non un enum

Questa è la riga per cui la scheda esiste, ed è il motivo per cui i tre nomi **non** stanno sulla
pagina del giocatore: non sono tre modalità selezionabili.

> Il documento sorgente proponeva `enum ERTOverwatchResolutionPolicy { Automatic, Conditional,
> FastSelect }`. **Respinto**: un enum di policy affiancato ad `AllowedResponses` sarebbe una
> **seconda verità** sullo stesso comportamento (`roadmap-v0.1.md` §E14, rischio *b*).

| Regime | Come si ottiene | Ferma la resolution? |
|---|---|---|
| `Automatic` | `AllowedResponses ≤ 1` — caso degenere di ADR-0004 §2 | no |
| `Conditional` | `AllowedResponses ≥ 2` **+ condizione dichiarata in planning**, valutata al trigger; se ne resta una, commit immediato | no |
| `FastSelect` | `AllowedResponses ≥ 2`, nessuna condizione → boundary + finestra | **sì** |

L'unica cosa **nuova** rispetto ad ADR-0004 è la **condizione dichiarata**: un predicato scelto in
planning e valutato dal resolver come funzione pura sullo stato al boundary. Le condizioni ammesse
devono restare poche, leggibili e validate dal ruleset — altrimenti la finestra di reazione rientra
dalla porta di servizio come mini-linguaggio di scripting.

**`FastSelect` non è `PreferredResponse`.** Il primo è un regime della finestra; la seconda è una
preselezione dichiarata in planning e non tocca il profilo ([D-157](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md),
`spec-reaction-clash-e14.md` §2.6). Tre nomi, due concetti.

## Parametri — ADR-0004 §8

| Parametro | Valore | Nota |
|---|---|---|
| `FastReactionDuration` | **3.0 s** | baseline di sistema per **ogni** Fast Reaction, non solo per l'Overwatch |
| `DefaultTimeoutBehavior` | **`Hold`** | mai `FIRE`: un input mancato non spende una risorsa irreversibile |
| `MaxPromptsPerReaction` | **3** | limita le opportunity di **una** reaction — vedi la nota qui sotto |
| `Charges` (Overwatch v0.1) | **1** | |
| Cap aggregato delle decisioni | **Decision Time Bank** | non più «nessuno» — vedi la nota qui sotto |

> 🔴 **`MaxPromptsPerReaction` non è data-driven, e questa riga diceva il contrario.** L'ADR e il
> brief lo descrivono come parametro da dato; il codice consegnato da CP 14.5 lo ha portato in
> `URTReactionOpportunityLibrary` come `static constexpr int32 MaxPromptsPerReaction() { return 3; }`,
> cioè una **costante di compilazione**. Il valore coincide, la natura no. È una incoerenza fra
> documento e implementazione da riconciliare in un posto solo — **non** una ragione per aggiungere un
> secondo parametro «quello vero».

> 🔴 **«Nessun cap aggregato» è superato.** Questa riga citava `D20`, che rimandava la questione al
> playtest. `D-050` e le decisioni successive l'hanno chiusa in un altro modo: il cap aggregato esiste,
> ma è **in tempo e per giocatore**, non in numero di finestre. Le due grandezze non si sostituiscono:
>
> ```text
> MaxPromptsPerReaction   limite locale di UNA reaction
> Decision Time Bank      budget aggregato del GIOCATORE
> ```
>
> La finestra singola resta 3,0 s comunque, e comandare più eroi non la allunga.

Un boundary **contested** vale **un solo** prompt, condiviso fra i due partecipanti
([D-048](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md)).

## Determinismo e TurnLog — ADR-0004 §3

- La decisione del giocatore entra nel TurnLog **come dato**: `OpportunityId → Response`. Il replay la
  riproduce senza reinterrogare nessuno.
- Il timeout è una **funzione pura dello stato**: `Timeout → HOLD`.
- L'esito dipende **solo** da *quale* risposta arriva, **mai** da *quando* arriva dentro la finestra.
- La slow-motion durante la finestra è **presentazione**: non influenza esiti, seed, ordine,
  collisioni, path né timing logico.

## Privacy

Il reveal di un boundary contested avviene **a scadenza fissa**, sempre: nessuno dei due partecipanti
può dedurre dall'attesa quando l'altro ha deciso (`spec-reaction-clash-e14.md` §7). La stessa ragione
rende privata la riserva di tempo e la Preferred Response: entrambe direbbero *quando* hai deciso, che
è esattamente ciò che la scelta in cieco esiste per nascondere.

## Modello dati — mappato sui tipi reali

Non si introduce un tipo parallelo: `FRTReactionOpportunity` si **estende**
(`spec-reaction-clash-e14.md` §11).

| Concetto | Dove va | Nota |
|---|---|---|
| partecipanti | campo di `FRTReactionOpportunity` | oggi implicitamente 1 |
| risposte legali per partecipante | `AllowedResponses` | la cardinalità **deriva** il tipo di finestra |
| `OpportunityId` | derivato, **mai GUID** | regola fissata da CP 14.3 |
| maneuver | dato del profilo d'eroe | `ManeuverId`, `GrammarIntent`, costo, direzione opzionale, tre esiti |
| esiti | `FRTActionEffectSpec[]` | |

`GrammarIntent` è l'unico enum nuovo: tre valori, chiuso. Gli scenari usano **tag** (`clash`,
`reactions`), non una categoria primaria.

## Overwatch — il contratto verificato sul codice

> Questa sezione viene da un consolidamento vault del **2026-08-20**, dichiarato verificato su
> `4bcfe68`. Dove tocca il codice è verificabile; dove tocca una decisione, la decisione è citata.

### Il trigger vuole quattro condizioni, non una

```text
TargetInsideArea
AND HasLineOfSight
AND TargetDetected
AND ReactionStillArmed
```

**La linea di vista da sola non basta.** E rumore o ultima posizione nota **non autorizzano** il
`FIRE` dell'Overwatch visivo di baseline: una reazione acustica sarebbe un altro profilo e un altro
consumer, non un allentamento di questo.

Le condizioni si valutano **sui micro-step realmente completati**, mai sul percorso futuro: un `FIRE`
può troncare il movimento, quindi il futuro su cui si sarebbe calcolato non esisterebbe più.

### Geometria: si riusa, non si duplica

`FRTOverwatchWatcher::Zone` è una `FRTSuppressiveZone`, costruita dalle primitive già esistenti. Non
c'è una `OverwatchConeGeometry` separata, e **non c'è un `OverwatchDirection`**: il cono deriva dal
facing autorevole, e una direzione indipendente produrrebbe due verità sullo stesso orientamento.

> ⚠️ **`HexCone` non è «i tre lati frontali».** I sei lati relativi (`Front`, `FrontRight`, `RearRight`,
> `Rear`, `RearLeft`, `FrontLeft`) sono la grammatica semantica del facing; l'area dell'Overwatch resta
> un `HexCone`. Sono geometrie diverse, e sostituire l'una con l'altra sposta il bilanciamento.

### Che cosa spegne un watcher, e cosa no

| Evento | Effetto |
|---|---|
| movimento forzato del watcher | **rilocalizza**: il cono si ricostruisce dalla cella corrente. Non cancella |
| KO del proprietario | non spara |
| `Stun` · `Disarm` | **non applicabile**: quei due status non esistono — `D-169` |

I test `Overwatch.CancelledByStun`, `CancelledByDisarm` e `CancelledByForcedMovement` descrivono un
comportamento **non più corrente**: non vanno ricreati. Quello vivo si chiama
`RefactorTactics.Reactions.ArmedConeFollowsCurrentCell`.

### `FIRE` e `HOLD`, per esteso

```text
FIRE:<Target>   consuma la charge
                applica l'effetto
                PUÒ TRONCARE il movimento residuo
                il bersaglio resta nella cella già raggiunta
                il seguito riparte dal nuovo stato

HOLD            scarta la sola opportunity corrente
                non consuma la charge
                l'Overwatch resta armato
                una opportunity successiva può ancora comparire
```

L'ultima riga è anche un requisito di privacy: **il client non deve sapere in anticipo se ne arriverà
un'altra**, altrimenti la scelta fra tenere e spendere smette di essere una scommessa.

### L'esito entra nel TurnLog con un nome proprio

`ERTReactionDecisionOutcome` distingue sette casi, e la distinzione serve: una scelta esplicita, un
timeout e un decisore assente non sono lo stesso evento.

```text
FireChosen · HoldChosen · HoldTimeout · HoldNoDecider
HoldRejected · HoldImmediate · ResponseChosen
```

### Ordine, quando più reazioni scattano insieme

```text
ReactionPriority → AbilityPriority → UnitInitiative → StableUnitId → ReactionInstanceId
```

Mai l'ordine di `TMap`/`TSet`, l'arrivo dei pacchetti o la UI.

### `PreferredResponse` — le invarianti

`D-157` la separa nettamente dalla condizione dichiarata:

| | `Condition` | `PreferredResponse` |
|---|---|---|
| può ridurre `AllowedResponses` | **sì** | no |
| può eliminare la finestra | **sì** | no |
| tocca la legalità | **sì** | no — ordina e preseleziona la UI |

E inoltre: `PreferredResponse ≠ TimeoutResponse` — il timeout resta `HOLD` in ogni caso; preselezionato
non è committato e non consuma risorse senza conferma; deve corrispondere **esattamente** a una
risposta legale; e **non entra in `FRTReactionOpportunity`**, perché è informazione privata del
decisore.

### Difetto noto — `#1158`

Aperto il 2026-08-17. Due watcher distinti sparano sullo stesso bersaglio nello stesso micro-step; se
il primo `FIRE` lo porta a 0 HP, il secondo verifica `IsValid` ma **non** `IsAlive`. Poiché l'attore
non viene distrutto subito, il secondo `FIRE` può spendere la propria charge, chiamare
`StopUnitInPlace` e scrivere a log un `Amount = Damage` **mai inflitto**.

> La correzione tecnica è chiara — usare `IsAlive()`, non registrare danno mai applicato, rendere
> l'esito distinguibile nel log. La **regola di gioco** no: se il secondo `FIRE` incontra un bersaglio
> già abbattuto, la charge si spende o resta? È una domanda per l'owner, non per la patch.

## Cosa è deciso e cosa no

`STAND · READ · SHIFT` è marcata `PROPOSED FOR PLAYTEST`
([D-049](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md)):
la matrice è universale, i payoff no. La pagina del giocatore lo dichiara in chiaro, ed è corretto che
lo faccia.

`E14` non parte prima di `E13`: la spec del Clash descrive **come funzionerà**, non come funziona. Lo
stato verificabile è in fondo a questa pagina, non qui.

Domande aperte, da leggere in `docs/OPEN_DECISIONS.md` — **non copiate qui**:

| | |
|---|---|
| `CLASH-1` | `STAND/READ/SHIFT` canonica o grammatica di playtest? |
| `CLASH-2` | Payoff `Win/Tie/Lose` esatti per le maneuver dei quattro eroi |
| `CLASH-3` | Il Clash ha un `Charges` proprio o riusa quello della reaction? |
| `CLASH-4` | Durata della presentazione del reveal, separata dai 3,0 s logici |
| `CLASH-5` | Policy di disconnessione dentro una finestra contested |

> ✅ **`BAS-2` non è più aperta.** Questa tabella la elencava come *«meccanismo deciso, contenuto no»*.
> `D-122` ha deciso anche il contenuto — vedi la sezione qui sotto.

## I profili decisi — `D-122` e `D-132`

Due decisioni del 2026-08-17 hanno chiuso il contenuto che il meccanismo aspettava. In entrambe il
profilo è **un'entità di catalogo referenziata dall'eroe**, non un'abilità che gli appartiene: il
resolver non deve ramificare sul nome del personaggio.

**Overwatch — quattro profili** (`D-122`):

| Eroe | Profilo |
|---|---|
| [[Gadget\|gadget]] | `Profile.Conductive` |
| [[Phase\|phase]] | `Profile.Pressure` |
| [[Riktor\|riktor]] | `Profile.Frontline` |
| [[Wraith\|wraith]] | `Profile.Predictive` |

**Brace — tre profili, non quattro** (`D-132`):

| Eroe | Profilo | Risposte |
|---|---|---|
| [[Gadget\|gadget]] | `Profile.Grounding` | `GROUND` |
| [[Phase\|phase]] | `Profile.Sidestep` | `SIDESTEP` |
| [[Wraith\|wraith]] | `Profile.Glance` | `GLANCE LEFT` · `GLANCE RIGHT` |
| [[Riktor\|riktor]] | **nessuno** | solo `Hold Ground` |

> **Perché Riktor non ne ha uno**, ed è la parte interessante della decisione: un `Profile.Anchor`
> sarebbe stato ridondante. `Status.Braced` copre già la sua firma anti-spostamento, e la semantica
> esiste una terza volta in `Reaction.Anchor`. Tre nomi per lo stesso comportamento è esattamente il
> difetto che il modello a cardinalità esiste per evitare.

Solo `Profile.Glance` dichiara **due** risposte legali: per la regola generale è l'unico dei tre che
apre una finestra. Gli altri due restano casi degeneri, e si risolvono senza fermare la partita.

## Chi comanda quante unità — `D-155`, `D-156`, `D-167`

> ⚠️ **`1 giocatore = 1 eroe` non è un'invariante del gioco**: è un dato del formato di partita. E la
> v0.1 **è già** il caso in cui una persona ne comanda **due**.

Tre decisioni discendono da questo, e riguardano tutte le finestre di reazione:

| | |
|---|---|
| `D-155` | il resolver continua a ragionare per unità e ID stabili; la proprietà *giocatore → unità* serve a input, planning, `Ready`, privacy, UI e **titolarità della finestra**. Il Planning resta **una finestra per persona**, non una per eroe |
| `D-156` | `InitialBank = RoundLimit × (MaxWindow − Grace) × LoadFactor(eroi controllati)`, con `LoadFactor(1) = 1` e `LoadFactor(n) ∈ [1, n]`. I coefficienti sono `PROPOSED FOR PLAYTEST`. **L'invariante**: il carico di comandare più eroi si assorbe nel budget aggregato, mai allungando `FastReactionDuration` |
| `D-167` | più finestre dello **stesso** giocatore allo stesso boundary restano **in serie**. Niente *«Player Decision Batch»*: la prima decisione muta lo stato — danno, charge, `StopUnitInPlace` — prima che la seconda venga valutata |

**Il conto di pacing che ne esce**, e che il campione di CP 14.6 deve includere:

```text
2 unità armate  ×  3 MaxPrompts  ×  3,0 s  =  18 s teorici
```

per lo stesso giocatore in un turno. `D-133` precisa che la soglia dei 20 s **non** si legge sulla
durata indistinta: si misura su `ReactionDecisionSeconds`, separato da `ResolutionPlaybackSeconds`, a
`p50`/`p90`, con almeno 10 partite o un corpus scriptato di dimensione dichiarata.

## Proposte dalla vault, non ratificate

> 🟡 Le quattro voci qui sotto vengono dai consolidamenti vault del **19 agosto**, che si dichiarano
> *«design proveniente dalla chat, non ancora canone»*. Sono elencate perché altrimenti sparirebbero,
> non perché siano decise.

### Il Clash è un protocollo, non una mossa

Il modo produttivo di leggerlo:

```text
Clash  ≠  nuova abilità
Clash  =  modalità CONTESTED di una Reaction Opportunity
```

Sotto lo stesso protocollo starebbero *Spatial Clash*, *Opportunity / Threat Clash*, *Ability
Contest*, *CounterAction*, *Objective Contest*, *Device / Hack Contest*. Applicazioni, non motori
separati.

`CounterAction` sarebbe una **tassonomia** di interazione contesa — `Counter.Attack`,
`Counter.Ability`, `Counter.Movement`, `Counter.Interaction`, `Counter.Objective`,
`Counter.Environment` — e non una `Action.CounterAnything` universale priva di semantica.
`Counterspell` resta un possibile sottotipo futuro di *Ability Contest*: non giustifica di introdurre
un dominio «spell» nella v0.1 solo per legittimare il nome.

### Opportunity Attack — la parte più lontana dall'essere decisa

```text
Threatened(cella, reattore, bersaglio)
  = InReach  AND  InThreatArc  AND  TargetDetected  AND  ReactionAvailable
```

Direzionale e facing-aware: **non** «tutti minacciano tutte le celle adiacenti a 360°». Il trigger
proposto è l'**uscita** dalla minaccia (`WasThreatenedFrom AND !IsThreatenedTo`), quindi passare da
una cella minacciata a un'altra minacciata non provocherebbe nulla.

Restano aperte le domande che decidono tutto: provocano `Move`, `Sprint`, `Dash`, un teletrasporto, un
movimento forzato? Quale policy con più bersagli? Quale arbitrato con più reazioni sullo stesso slot?

> ⚠️ **Non riusare `Withdraw` come «disingaggio».** Nel progetto ha già un significato proprio, legato
> al vincolo di movimento dell'Overwatch.

### `ReactionCapacity` — da **non** reintrodurre

Una proposta ricorrente aggiunge una risorsa `ReactionCapacity = 1`. Il gioco ha già l'economia
strutturale del turno, e «una reazione alla volta» si esprime con lo slot, le charge, il cooldown e la
disponibilità reale. Un secondo contatore sarebbe una seconda verità comoda.

### `Quick Confirm` e la proposta `Guaranteed Base Response`

`Quick Confirm` è un obiettivo di UX: finestra aperta → risposta già preselezionata → **un** input →
commit, con percorso equivalente per mouse, tastiera e controller. La logica conosce un'azione
semantica, mai un tasto fisico.

`Guaranteed Base Response` nasce da un rischio reale: se la riserva di un giocatore si esaurisce e le
sue finestre diventano troppo corte, l'avversario può **prevedere** che vada in timeout e giocare sul
fallback. La riserva smetterebbe di essere una pressione morbida e diventerebbe un debuff prevedibile.

La proposta separa un tempo base garantito da un'estensione a carico della riserva:

```text
BaseResponseMs   = GraceMs
ExtraAvailableMs = min(RemainingBankMs, FastReactionDurationMs − GraceMs)
```

> 🔴 **Conflitto dichiarato dalla sorgente stessa, e non va nascosto.** Il progetto usa `ExhaustedGrace`,
> che dal 17 agosto scala anche in funzione degli eroi controllati. «Eliminare `ExhaustedGrace` e usare
> `Grace` come pavimento universale» **non è applicabile così com'è**: va confrontata con `D-052` e con
> `D-155`/`D-156`/`D-157`, e se modifica il contratto richiede una decisione nuova.

## Cosa resta scartato — ADR-0004 §9

Stack di reazioni LIFO interattivo · interrupt annidati (una finestra non può aprirne un'altra) ·
reveal progressivo · cinque categorie di velocità · probabilità di qualunque tipo.

Le macro-fasi `Prep → Dash → Blast → Move → Cleanup` sono **invariate**, `Move` dopo `Blast`
(ADR-0003 §1).

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CORE-DECISION-BOUNDARY` · Release: `v0.1` · Roadmap: `E14.1, E14.2, E14.3`  
> Stato: **SPECIFIED** · Gate: `1/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-13** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CORE-DECISION-TIME-BANK` · Release: `v0.1` · Roadmap: `E14.8`  
> Stato: **SPECIFIED** · Gate: `1/10`  
> Scenario: `Spec.TimeBank.GraceDoesNotDrain (pianificato)`  
> Le **regole** sono decise (2026-08-09); i **valori** restano baseline di playtest. La Wiki non deve pubblicarli come definitivi finché §3.2 non li promuove.  
> Verificato il `2026-08-13` su `0cff74e`



> ⛔ **Fotografia ferma al 2026-08-10** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-PREDICTIVE` · Release: `v0.1` · Roadmap: `E18.1, E18.2`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Spec.Predictive.WhiffOnEmptyCell`  
> Verificato il `2026-08-10` su `800b83a`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-PREPARED` · Release: `v0.1` · Roadmap: `E5.1, E5.2, E5.3, E5.4, E5.5`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Combat.CounterStrikesBack`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-15** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-OPPORTUNITY` · Release: `v0.1` · Roadmap: `E14.3`  
> Stato: **IMPLEMENTING** · Gate: `5/10`  
> Scenario: `—`  
> Verificato il `2026-08-15` su `53ec531f`



> ⛔ **Fotografia ferma al 2026-08-15** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-FAST` · Release: `v0.1` · Roadmap: `E14.5, E14.6`  
> Stato: **TESTABLE** · Gate: `6/10`  
> Scenario: `—`  
> Verificato il `2026-08-15` su `53ec531f`



> ⛔ **Fotografia ferma al 2026-08-16** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-OVERWATCH` · Release: `v0.1` · Roadmap: `E14.4`  
> Stato: **TESTABLE** · Gate: `6/10`  
> Scenario: `Spec.Overwatch.HoldThenFire`  
> Le reazioni **preparate** esistono e funzionano in partita; l'**Overwatch interattivo** apre la finestra e la registra nel TurnLog dal 2026-08-14, ma nessun giocatore puo' ancora rispondere: la UI e' CP 14.6.  
> Verificato il `2026-08-16` su `0ecde11b`



> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-PROFILE` · Release: `v0.1` · Roadmap: `E14.7`  
> Stato: **IMPLEMENTING** · Gate: `1/9`  
> Scenario: `Visual.Combat.BraceReducesEveryHit`  
> `Hold Ground` — la risposta base — funziona gia' in partita; i profili d'eroe che ne dichiarano altre no.  
> Verificato il `2026-08-09` su `ea26c0f`



> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-CLASH` · Release: `v0.1` · Roadmap: `E14.7`  
> Stato: **SPECIFIED** · Gate: `1/10`  
> Scenario: `Spec.Clash.ReadBeatsStand`  
> Decisa nella forma (D-048), **non implementata** e con la grammatica ancora in playtest.  
> Verificato il `2026-08-09` su `ea26c0f`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-FAST-ACTION` · Release: `v0.1` · Roadmap: `E14.6`  
> Stato: **DESIGNED** · Gate: `0/10`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/decisions/adr-0004-finestre-di-reazione.md`
- `docs/decisions/adr-0003-modello-azioni-v01.md`
- `docs/gameplay/spec-reaction-clash-e14.md`
- `docs/gameplay/spec-decision-time-bank.md`
- `docs/gameplay/brief-azioni-generiche-overwatch.md`
- `docs/OPEN_DECISIONS.md`
