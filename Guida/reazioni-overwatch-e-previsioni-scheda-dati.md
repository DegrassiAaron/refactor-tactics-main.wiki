# Reazioni, Overwatch e predizione — scheda dati

> **Tipo:** scheda tecnica, non normativa. Gemella di [[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]].
> Quella pagina risponde a «cosa decido in partita»; questa risponde a «qual è il modello, e chi ne è owner».

> **Già giocabile?** Lo stato di sviluppo delle feature citate qui è [in fondo alla pagina](#stato-di-sviluppo).

> ⚠️ **Questa pagina non decide niente.** Ogni riga ha un owner nel repository del gioco. Se una frase
> qui contraddice l'owner, ha ragione l'owner e la contraddizione va in `docs/DOC_CONFLICT_MATRIX.md`.

## Le due viste d'insieme

![Reaction Tactic System: modello unificato, action economy, Overwatch, finestra e prompt, Brace e Reaction Profile](../images/wiki/technical/26_reaction-tactic-system-infografica.png)

> ⚠️ **La figura ha difetti di resa, non di contenuto.** In quattro riquadri il testo si sovrappone e
> alcune righe sono illeggibili: *Modello unificato*, la riga `Reaction Slot` di *Action Economy*, le
> voci `Trigger` e `Direzione` di *Overwatch*, e la chiusa di *Round / Decision Boundary*. Il testo
> valido è quello di questa pagina; l'immagine serve come colpo d'occhio, non come fonte.
>
> Il contenuto è stato verificato riga per riga contro gli owner doc e **coincide**: cardinalità
> `≤1 / ≥2`, Overwatch su Main con profilo `Withdraw` e 2 MP, `3.0 s`, timeout `HOLD`,
> `MaxPrompts = 3`, macro-fasi invariate, privacy temporale.

![Reaction Tactic System — UML: opportunity, boundary, decision provider, commit, TurnLog e replay](../images/wiki/technical/27_reaction-tactic-system-uml.png)

**Che cosa di questa UML esiste davvero.** La figura si autodichiara — *«i nomi dei servizi sono
concettuali dove non confermati da main»* — e la verifica su `Source/` la conferma:

| Nel diagramma | In `Source/` |
|---|---|
| `FRTReactionOpportunity` | **esiste** — 15 file |
| `FRTReactionOpportunityKey` | **esiste** — 7 file |
| `DecisionProvider` | **esiste** — 4 file |
| `Opportunity Builder` · `Decision Boundary Orchestrator` · `Response Validator` · `Response Committer` | **concettuali**, nessun simbolo corrispondente |

Le prime tre righe sono architettura; le altre sono **una proposta di scomposizione**, e vanno lette
come tali finché il codice non le nomina.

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
| `MaxPromptsPerReaction` | **3** | limita le opportunity di **una** reaction; data-driven |
| `Charges` (Overwatch v0.1) | **1** | |
| Cap aggregato di finestre per turno | **nessuno** | decisione `D20`: si misura al playtest, non si stima |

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
| `BAS-2` | Geometrie dei profili Overwatch per i quattro eroi: meccanismo deciso, contenuto no |

## Cosa resta scartato — ADR-0004 §9

Stack di reazioni LIFO interattivo · interrupt annidati (una finestra non può aprirne un'altra) ·
reveal progressivo · cinque categorie di velocità · probabilità di qualunque tipo.

Le macro-fasi `Prep → Dash → Blast → Move → Cleanup` sono **invariate**, `Move` dopo `Blast`
(ADR-0003 §1).

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-CORE-DECISION-BOUNDARY -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-CORE-DECISION-BOUNDARY` · Release: `v0.1` · Roadmap: `E14.1, E14.2, E14.3`  
> Stato: **SPECIFIED** · Gate: `1/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-CORE-DECISION-BOUNDARY -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-CORE-DECISION-TIME-BANK -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-CORE-DECISION-TIME-BANK` · Release: `v0.1` · Roadmap: `E14.8`  
> Stato: **SPECIFIED** · Gate: `1/10`  
> Scenario: `Spec.TimeBank.GraceDoesNotDrain (pianificato)`  
> Le **regole** sono decise (2026-08-09); i **valori** restano baseline di playtest. La Wiki non deve pubblicarli come definitivi finché §3.2 non li promuove.  
> Verificato il `2026-08-13` su `0cff74e`

<!-- RT_FEATURE_STATUS:END RT-FEAT-CORE-DECISION-TIME-BANK -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-PREDICTIVE -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-PREDICTIVE` · Release: `v0.1` · Roadmap: `E18.1, E18.2`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Spec.Predictive.WhiffOnEmptyCell`  
> Verificato il `2026-08-10` su `800b83a`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-PREDICTIVE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-PREPARED -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-PREPARED` · Release: `v0.1` · Roadmap: `E5.1, E5.2, E5.3, E5.4, E5.5`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Combat.CounterStrikesBack`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-PREPARED -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-OPPORTUNITY -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-OPPORTUNITY` · Release: `v0.1` · Roadmap: `E14.3`  
> Stato: **IMPLEMENTING** · Gate: `5/10`  
> Scenario: `—`  
> Verificato il `2026-08-15` su `53ec531f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-OPPORTUNITY -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-FAST -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-FAST` · Release: `v0.1` · Roadmap: `E14.5, E14.6`  
> Stato: **TESTABLE** · Gate: `6/10`  
> Scenario: `—`  
> Verificato il `2026-08-15` su `53ec531f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-FAST -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-OVERWATCH -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-OVERWATCH` · Release: `v0.1` · Roadmap: `E14.4`  
> Stato: **TESTABLE** · Gate: `6/10`  
> Scenario: `Spec.Overwatch.HoldThenFire`  
> Le reazioni **preparate** esistono e funzionano in partita; l'**Overwatch interattivo** apre la finestra e la registra nel TurnLog dal 2026-08-14, ma nessun giocatore puo' ancora rispondere: la UI e' CP 14.6.  
> Verificato il `2026-08-16` su `0ecde11b`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-OVERWATCH -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-PROFILE -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-PROFILE` · Release: `v0.1` · Roadmap: `E14.7`  
> Stato: **IMPLEMENTING** · Gate: `1/9`  
> Scenario: `Visual.Combat.BraceReducesEveryHit`  
> `Hold Ground` — la risposta base — funziona gia' in partita; i profili d'eroe che ne dichiarano altre no.  
> Verificato il `2026-08-09` su `ea26c0f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-PROFILE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-CLASH -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-CLASH` · Release: `v0.1` · Roadmap: `E14.7`  
> Stato: **SPECIFIED** · Gate: `1/10`  
> Scenario: `Spec.Clash.ReadBeatsStand`  
> Decisa nella forma (D-048), **non implementata** e con la grammatica ancora in playtest.  
> Verificato il `2026-08-09` su `ea26c0f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-CLASH -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-FAST-ACTION -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-FAST-ACTION` · Release: `v0.1` · Roadmap: `E14.6`  
> Stato: **DESIGNED** · Gate: `0/10`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-FAST-ACTION -->

## Fonti normative

- `docs/decisions/adr-0004-finestre-di-reazione.md`
- `docs/decisions/adr-0003-modello-azioni-v01.md`
- `docs/gameplay/spec-reaction-clash-e14.md`
- `docs/gameplay/spec-decision-time-bank.md`
- `docs/gameplay/brief-azioni-generiche-overwatch.md`
- `docs/OPEN_DECISIONS.md`
