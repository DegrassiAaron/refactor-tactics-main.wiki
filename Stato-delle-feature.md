# Stato delle feature

> `GENERATO` · Vista del **Feature Registry** (`docs/roadmap/feature-registry.yaml` nel repository del gioco).
> Non modificare a mano: si rigenera con `python scripts/feature_registry.py wiki`.
> Feature tracciate: **120** · Ultimo audit completo: **2026-08-08** su `2094b86`.

Questa pagina dice **cosa esiste davvero**. Una meccanica descritta altrove nella Wiki e
marcata qui come `SPECIFIED` o `DESIGNED` e' progettata, non giocabile: la Wiki racconta
il gioco che sara', questa tabella dice a che punto e'.

## Cosa significano gli stati

| Stato | Significato |
|---|---|
| `IDEA` | Nominata, nessun documento che la definisca |
| `DESIGNED` | Un brief la descrive, le regole non sono chiuse |
| `SPECIFIED` | Regole decise e documentate, nessun codice |
| `IMPLEMENTING` | Codice presente ma incompleto o non coperto da test |
| `TESTABLE` | Implementata e coperta da test automatici |
| `INTEGRATED` | Testata **e** dimostrata da uno scenario giocabile |
| `RELEASE_READY` | Anche UI e documentazione allineate |
| `DONE` | Verificata anche su build packaged |

«Gate» conta i controlli superati sui controlli applicabili: `6/8` si verifica,
«73%» no.

## Release v0.1

### Actions

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-ACTION-BASIC-ATTACK-PROFILES` | Profili di attacco base per eroe | E4 | **RELEASE_READY** | 7/9 | `Combat.BasicAttack` · `Combat.RiktorImpactShotSlows` |
| `RT-FEAT-ACTION-COOLDOWNS` | Cooldown ed economia delle risorse | E4.4 | **TESTABLE** | 6/9 | `Spec.ActionEconomy.CooldownBlocksWithSlotFree` |
| `RT-FEAT-ACTION-DASH-DISPLACEMENT` | Dash e spostamento forzato | E2.5, E2.5 | **RELEASE_READY** | 8/9 | `Visual.Combat.PushResistance` · `Spec.Movement.DashDiscardsPlannedMove` |
| `RT-FEAT-ACTION-ENGINE` | Motore delle azioni a priorità intera | E4.1, E4.3, E4.8 | **RELEASE_READY** | 8/9 | `Movement.Collision` · `Movement.SwapRejectedByPlanning` |
| `RT-FEAT-ACTION-EQUIPMENT` | Equipaggiamento e loadout | E7.1, E7.2, E7.3, E7.4, E7.5 | **IMPLEMENTING** | 1/8 | `Spec.Reaction.AnchorCancelsPush` |
| `RT-FEAT-ACTION-GENERIC` | Azioni generiche del catalogo | E4.4, E4.6, E4.7 | **IMPLEMENTING** | 3/9 | `Combat.BasicAttack` · `Movement.Basic` |
| `RT-FEAT-ACTION-MOVE-PROFILES` | Profili di movimento (Move, Sprint, Charge) | E4.2, E4.5 | **RELEASE_READY** | 8/9 | `Visual.Movement.Charge` · `Visual.Movement.RoughRefusesCharge` |
| `RT-FEAT-ACTION-PREDICTIVE` | Predictive Action, thin slice | E18.1, E18.2 | **INTEGRATED** | 7/9 | `Spec.Predictive.WhiffOnEmptyCell` |

### Characters

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-CHAR-PRESENTATION` | Presentazione dei personaggi (mesh, animazioni, anelli) | E21.1, E21.2, E21.3 · M8 | **IMPLEMENTING** | 1/7 | — |
| `RT-FEAT-CHAR-V01-ROSTER` | Roster v0.1 — Gadget, Phase, Riktor, Wraith | E6.1, E6.2, E6.3, E6.4, E6.5, E6.6, E6.7 | **INTEGRATED** | 6/8 | `Combat.BasicAttack` · `Visual.Reaction.Interposition` |

### Core

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-CORE-DECISION-BOUNDARY` | Risoluzione segmentata con Decision Boundary | E14.1, E14.2, E14.3 | **SPECIFIED** | 1/9 | — |
| `RT-FEAT-CORE-DECISION-TIME-BANK` | Decision Time Bank (budget di decisione per giocatore) | E14.8 | **SPECIFIED** | 1/10 | _pianificato_ |
| `RT-FEAT-CORE-DETERMINISM` | Snapshot e resolver deterministico | E12.1, E12.6 | **INTEGRATED** | 6/8 | `RT_Showcase_Relay_v01` |
| `RT-FEAT-CORE-PLAYBACK` | Playback della risoluzione | E11.1 | **INTEGRATED** | 5/7 | `Visual.Core.PhaseOrder` · `Visual.Combat.Defeat` |
| `RT-FEAT-CORE-TURN` | Pipeline del turno simultaneo | E2.2, E2.1 | **RELEASE_READY** | 8/9 | `Visual.Core.PhaseOrder` |
| `RT-FEAT-CORE-TURNLOG` | TurnLog, reason code, hash e replay | E12.1, E12.6 | **RELEASE_READY** | 7/8 | `Visual.Core.PhaseOrder` |

### Data

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-DATA-ASSET-PIPELINE` | Primary Data Asset e cataloghi | E1.2, E1.3 | **RELEASE_READY** | 5/6 | — |
| `RT-FEAT-DATA-HASH` | Hash di regole e contenuti | E12.1 | **RELEASE_READY** | 5/7 | — |
| `RT-FEAT-DATA-STABLE-IDS` | ID stabili e versioni dei contenuti | E1.3 | **RELEASE_READY** | 5/6 | — |

### Environment

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-ENV-ELECTRIC` | Propagazione elettrica sul grafo dell'acqua | E8.3 | **INTEGRATED** | 6/9 | `Visual.Combat.WaterElectric` · `Visual.Combat.WaterElectricCoordinated` |
| `RT-FEAT-ENV-FIRE` | Fuoco e terreno dinamico | E8.1, E8.4 | **INTEGRATED** | 7/9 | `Visual.Environment.FireOnEnter` · `Visual.Environment.WetExtinguishesFire` |
| `RT-FEAT-ENV-ICE` | Ghiaccio e scivolamento | E8.1 | **INTEGRATED** | 6/9 | `Visual.Environment.IceSlide` |
| `RT-FEAT-ENV-STATUS` | Stati temporanei legati alla cella | E8.2 | **INTEGRATED** | 6/9 | `Visual.Environment.FireOnEnter` |
| `RT-FEAT-ENV-STEAM` | Fumo e copertura visiva | E8.1 | **INTEGRATED** | 6/9 | `Visual.Combat.SmokeCapsTargeting` |
| `RT-FEAT-ENV-SYSTEMIC-COMBOS` | Interazioni sistemiche producer/consumer | E8.5 | **INTEGRATED** | 7/9 | `Visual.Combat.WaterElectric` · `Visual.Environment.WetExtinguishesFire` |
| `RT-FEAT-ENV-TERRAIN` | Otto terreni con costi e proprietà | E8.1 | **INTEGRATED** | 6/9 | `Visual.Movement.RoughRefusesCharge` |
| `RT-FEAT-ENV-WATER` | Acqua e stato Wet | E8.1, E8.4 | **INTEGRATED** | 6/9 | `Visual.Environment.WetExtinguishesFire` |

### Map

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-MAP-COVER` | Copertura direzionale per bordo | E9.1, E9.2 | **INTEGRATED** | 6/8 | `Visual.Map.LowCoverEdge` · `Visual.Map.HighCoverBlocks` |
| `RT-FEAT-MAP-DYNAMIC-COVER` | Copertura modificabile e pannello cinetico | E9.5 | **INTEGRATED** | 7/9 | `Spec.Cover.TemporaryCoverExpires` |
| `RT-FEAT-MAP-FACING` | Facing come stato di gioco autorevole | E16.1, E16.2 | **IMPLEMENTING** | 6/10 | `Spec.Facing.RearHitOnCoverIsTraced` · `Spec.Facing.FrontHitOnCoverIsSilent` |
| `RT-FEAT-MAP-HEXGRAPH` | FRTCellId e grafo esagonale multilivello | E2.1 | **RELEASE_READY** | 8/9 | `Visual.Map.MultiLevel` |
| `RT-FEAT-MAP-HIGH-GROUND` | Altura senza bonus numerico alla vista | E9.1 | **INTEGRATED** | 6/8 | `Visual.Map.HighGroundNoBonus` |
| `RT-FEAT-MAP-INTERACTIVE-EDGES` | Porte e bordi commutabili | E9.3 | **INTEGRATED** | 7/9 | `Visual.Map.ClosedDoor` |
| `RT-FEAT-MAP-LOS` | LOS, targeting e traiettoria separati | E2.4 | **RELEASE_READY** | 6/7 | `Combat.BlockedByWall` · `Combat.LineHitsThrough` |
| `RT-FEAT-MAP-PATHFINDING` | A* esagonale autorevole | E2.2 | **RELEASE_READY** | 6/7 | `Movement.Basic` · `Movement.Blocked` |
| `RT-FEAT-MAP-SPECIAL-TRANSITIONS` | Ponti, archi e transizioni multilivello | E9.4 | **INTEGRATED** | 7/9 | `Visual.Map.MultiLevel` · `Spec.Map.BridgeBreaksThePath` |

### Networking

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-NET-PRIVATE-PLANNING` | Intenti privati per squadra | E5.4 | **TESTABLE** | 5/8 | — |

### Objectives

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-MATCH-AUTOBATTLE` | Partita non presidiata — bot contro bot, dall'avvio al vincitore | E47.1, E47.5, E47.6 | **IMPLEMENTING** | 3/8 | _pianificato_ |
| `RT-FEAT-MATCH-END-CONDITIONS` | Fine partita a tre vie | E10.3 | **RELEASE_READY** | 7/9 | `Visual.Combat.Defeat` · `RT_Showcase_Relay_v01` |
| `RT-FEAT-MATCH-FORMAT` | Formato di partita e classe di mappa | E19.1, E19.2, E19.3 | **TESTABLE** | 5/8 | — |
| `RT-FEAT-MATCH-PACING` | Pacing del turno e del match | E12.4 | **TESTABLE** | 5/8 | — |
| `RT-FEAT-OBJECTIVE-SYSTEM` | Obiettivi dinamici in mappa | E10.1, E10.2 | **IMPLEMENTING** | 2/9 | `Spec.Objective.PointSurvivesKO` |
| `RT-FEAT-STRESS-4V4` | Validazione di stress 4v4 | E17.1, E17.2, E17.3 | **IMPLEMENTING** | 1/7 | _pianificato_ |

### Perception

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-PERCEPTION-MEMORY` | Memoria del contatto e ultima posizione nota | E13.2 | **TESTABLE** | 4/9 | — |
| `RT-FEAT-PERCEPTION-NOISE` | Rumore e percezione acustica | E13.3, E13.4 | **SPECIFIED** | 3/9 | `Spec.Perception.HeardNotSeen` |
| `RT-FEAT-PERCEPTION-TEAM-KNOWLEDGE` | TeamKnowledge e informazione parziale | E13.1 | **TESTABLE** | 5/9 | `Spec.Perception.CannotShootWhatYouCannotSee` · `Spec.Perception.AllySpottingLetsYouShoot` |
| `RT-FEAT-PERCEPTION-VISION` | Vista, facing e livelli di consapevolezza | E13.1, E13.2 | **IMPLEMENTING** | 3/9 | — |

### Production

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-PROD-PACKAGED` | Verifica su build packaged | E12.5 | **IMPLEMENTING** | 2/6 | — |
| `RT-FEAT-PROD-PERFORMANCE` | Budget di performance misurati | E12.4 | **IMPLEMENTING** | 3/6 | — |

### Reactions

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-REACTION-CLASH` | Reaction Clash (opportunity contested) | E14.7 | **SPECIFIED** | 1/10 | `Spec.Clash.ReadBeatsStand` · `Spec.Clash.StandBeatsShift` |
| `RT-FEAT-REACTION-FAST` | Fast Reaction con finestra limitata | E14.5, E14.6 | **TESTABLE** | 5/10 | — |
| `RT-FEAT-REACTION-FAST-ACTION` | Fast Action come continuazione della propria azione | E14.6 | **DESIGNED** | 0/10 | — |
| `RT-FEAT-REACTION-OPPORTUNITY` | Modello Opportunity → Commit | E14.3 | **IMPLEMENTING** | 4/10 | — |
| `RT-FEAT-REACTION-OVERWATCH` | Overwatch universale profilabile | E14.4 | **TESTABLE** | 5/10 | `Spec.Overwatch.HoldThenFire` · `Spec.Overwatch.ConditionCollapsesToHold` |
| `RT-FEAT-REACTION-PREPARED` | Reazioni preparate in planning | E5.1, E5.2, E5.3, E5.4, E5.5 | **INTEGRATED** | 7/9 | `Combat.CounterStrikesBack` · `Combat.NoCounterWhenUnarmed` |
| `RT-FEAT-REACTION-PROFILE` | Reaction Profile armato da Brace | E14.7 | **IMPLEMENTING** | 1/9 | `Visual.Combat.BraceReducesEveryHit` · `Spec.Facing.BraceHoldsFromBehind` |

### Tools

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-BOT-BASE` | Bot a utility scoring deterministico | E2.6 | **RELEASE_READY** | 7/8 | `RT_Showcase_Relay_v01` |
| `RT-FEAT-BOT-FAIRNESS` | Il bot pianifica sulla conoscenza della sua squadra | E13.5 | **TESTABLE** | 3/7 | `Spec.Bot.HiddenEnemyFairness` · `Spec.Bot.PlansOnPartialKnowledge` |
| `RT-FEAT-TEST-GOLDEN` | Golden replay e showcase «Il Relè» | E15.1, E15.2, E15.4, E15.5 | **IMPLEMENTING** | 3/8 | `RT_Showcase_Relay_v01` |
| `RT-FEAT-TEST-SCENARIO-HARNESS` | Scenario Test Harness automatizzato | E15.3 | **INTEGRATED** | 6/8 | `Movement.Basic` · `Movement.BasicFailsOnPurpose` |
| `RT-FEAT-TOOL-BALANCE-GROUND` | Banco di prova del bilanciamento | E1.2 | **IMPLEMENTING** | 3/6 | — |
| `RT-FEAT-TOOL-DEBUG-CONSOLE` | Comandi console rt.Debug e rt.Test | E11.4 | **IMPLEMENTING** | 3/6 | — |
| `RT-FEAT-TOOL-MAP-EDITOR` | Editor mode della mappa esagonale | M9 | **INTEGRATED** | 5/6 | — |
| `RT-FEAT-TOOL-MAP-GEOMETRY` | Geometria architettonica quantizzata e cottura in dati di cella | M9 | **IMPLEMENTING** | 4/7 | `Spec.Map.ConstrainedCellCostsMore` |
| `RT-FEAT-TOOL-VALIDATION` | Validator di dati, mappe e documenti | E1.4 | **DONE** | 5/5 | — |

### UI

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-UI-ACTION-GHOSTS` | Action Ghosts e Ghost Timeline | E11.5, E11.6 | **SPECIFIED** | 1/8 | — |
| `RT-FEAT-UI-BOARD-GRAMMAR` | Grammatica visiva della board — colore e forma, mai solo il colore | E47.3 | **IMPLEMENTING** | 0/7 | — |
| `RT-FEAT-UI-CERTAINTY` | Livelli di certezza degli intenti alleati | E11.2 | **IMPLEMENTING** | 3/8 | — |
| `RT-FEAT-UI-COMBAT-LOG` | Combat log e spiegabilità | E11.3 | **RELEASE_READY** | 6/7 | `Visual.Core.PhaseOrder` |
| `RT-FEAT-UI-FRONTEND-MAIN-MENU` | Main Menu, e l'avvio del pacchetto | E46.3 | **SPECIFIED** | 1/5 | — |
| `RT-FEAT-UI-FRONTEND-MATCH-FLOW` | Play, Result e il ritorno al menu | E46.4, E46.5 | **SPECIFIED** | 1/6 | — |
| `RT-FEAT-UI-FRONTEND-PAUSE` | Pause, e lo smontaggio della partita | E46.6 | **SPECIFIED** | 1/5 | — |
| `RT-FEAT-UI-FRONTEND-SHELL` | Frontend root, navigation controller e stati comuni | E46.1, E46.2 | **IMPLEMENTING** | 1/6 | — |
| `RT-FEAT-UI-GRAYBOX-KIT` | Graybox Kit — contratto di ingombro, pivot e presentazione degli oggetti di mappa | E21 | **DESIGNED** | 0/5 | — |
| `RT-FEAT-UI-ICON-LANGUAGE` | HUD Icon Language | E20.1, E20.2, E20.3 | **IMPLEMENTING** | 1/7 | — |
| `RT-FEAT-UI-PLANNING` | HUD di planning, selezione e preview | E11.1 | **RELEASE_READY** | 6/7 | `Movement.SwapRejectedByPlanning` · `Visual.Core.PhaseOrder` |
| `RT-FEAT-UI-POINTER-INTERACTION` | Contratto del puntatore — Hover, LMB, RMB | E11.8 | **IMPLEMENTING** | 1/8 | _pianificato_ |
| `RT-FEAT-UI-REPLAY-VIEWER` | Replay viewer — la lista delle partite e una riproduzione che dice dove si e' | E46 | **IMPLEMENTING** | 1/5 | — |
| `RT-FEAT-UI-SCENARIO-BROWSER` | Selettore e indice degli scenari | fuori scope | **INTEGRATED** | 6/8 | `Movement.Basic` |
| `RT-FEAT-UI-SCREEN-HUD` | Screen HUD in UMG (layer §4.1) | E11.7 | **IMPLEMENTING** | 1/7 | — |
| `RT-FEAT-UI-TACTICAL-CAMERA` | Camera tattica | E11.1 | **IMPLEMENTING** | 2/6 | — |
| `RT-FEAT-UI-WARNINGS` | Avvisi di collisione, fuoco amico e risorse | E11.1, E11.2 | **IMPLEMENTING** | 3/7 | `Combat.FriendlyFire` · `Combat.SplashHitsAlliesNotSelf` |

## Release v0.2

### Actions

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-ACTION-BUDGET` | Capacita' d'azione del turno: slot o budget numerico | E38 | **DEFERRED** | 0/9 | — |
| `RT-FEAT-ACTION-MOVEMENT-COMPAT` | Compatibilita' abilita' <-> movimento: normale, ridotta, potenziata, bloccata | E38 | **SPECIFIED** | 1/9 | _pianificato_ |
| `RT-FEAT-ACTION-PLAN-VALIDATION` | Validazione del piano in Planning, con reason code deterministico | E38 | **DESIGNED** | 0/10 | _pianificato_ |
| `RT-FEAT-ACTION-SPATIAL-TRANSFER` | Spatial Transfer — cambiare posizione senza percorrere lo spazio | E39 | **SPECIFIED** | 1/10 | `Spec.Movement.TeleportSkipsIntermediateCells` |
| `RT-FEAT-ACTION-SUPERS` | Ultimate e azioni ad alto impegno | — | **IMPLEMENTING** | 0/9 | — |
| `RT-FEAT-STATUS-FRAMEWORK` | Framework degli status — categorie, severity e primitive | E36 | **DESIGNED** | 0/9 | — |

### Characters

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-CHAR-AUXILIARY-UNITS` | Unità ausiliarie (pet, evocazioni, gadget) | — | **DESIGNED** | 0/9 | — |
| `RT-FEAT-CHAR-TRANSFORMATION` | Stati di personaggio, stance e trasformazioni | — | **DESIGNED** | 0/9 | — |
| `RT-FEAT-CHAR-V02-ROSTER` | Roster v0.2 — Steel, Aurora, Murdock, Kwang | E35 | **DESIGNED** | 0/8 | — |

### Core

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-REPLAY-ARCHIVE` | Replay Archive — recorder, Player e indice delle partite | E12 | **INTEGRATED** | 4/6 | — |

### Environment

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-ENV-ICE-ENGINE` | Motore del ghiaccio (momentum, rottura, prone) | — | **DESIGNED** | 0/9 | — |

### Factions

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-FACTION-SCENARIOS` | Scenari di cooperazione per fazione | — | **DESIGNED** | 0/7 | _pianificato_ |
| `RT-FEAT-FACTION-SYSTEM` | Fazioni, identità e iconografia | E35 | **DESIGNED** | 0/7 | — |

### Map

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-MAP-INTERACTION-GRAPH` | Interaction graph: la relazione sorgente -> bersaglio e' un dato | E23.4 | **DESIGNED** | 0/10 | _pianificato_ |
| `RT-FEAT-MAP-STANDABILITY` | Standability derivata da anchor, footprint e clearance | E23.6 | **DESIGNED** | 0/8 | _pianificato_ |
| `RT-FEAT-MAP-STRUCTURE-IDENTITY` | Identita' stabile di una struttura attraverso cook, scenari e replay | E23.3 | **DESIGNED** | 0/8 | — |
| `RT-FEAT-MAP-TRANSITION-CLEARANCE` | Validità della transizione distinta da quella della cella | E23.7 | **DESIGNED** | 0/8 | _pianificato_ |

### Tools

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-BOT-TACTICAL` | Team Planner — piano di squadra, ruoli dinamici e sinergie | E26 | **DESIGNED** | 0/8 | _pianificato_ |

### UI

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-UI-STRUCTURE-READABILITY` | Leggibilita' delle strutture: etichette tattiche e relazioni sorgente/bersaglio | E23.5 | **DESIGNED** | 0/7 | — |

## Release v0.3

### Actions

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-ACTION-DELAYED` | Delayed Action ai boundary di fase | — | **DESIGNED** | 0/9 | `Spec.Movement.AntiDashTriggerIgnoresMove` · `Spec.Movement.TripwireOnCrossEdge` |
| `RT-FEAT-ACTION-TRAPS` | Trappole e gambit tattici | — | **IDEA** | 0/9 | — |

### Gameplay

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-INTENT-CONDITIONAL` | Conditional Intent — un intento con una biforcazione | E33 | **SPECIFIED** | 1/10 | — |

### Tools

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-BOT-BELIEF` | Belief — celle plausibili, decadimento e minaccia proiettata | E27 | **DESIGNED** | 0/8 | _pianificato_ |
| `RT-FEAT-BOT-PREDICTIVE` | Scenari nemici plausibili e piano robusto | E28 | **DESIGNED** | 0/8 | _pianificato_ |

## Release v0.4

### Characters

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-CHAR-RADAR-MODEL` | Modello dei radar di profilo — Profile e Balance | E37 | **DONE** | 4/4 | — |
| `RT-FEAT-CHAR-RADAR-RATINGS-V01` | Rubrica — i rating derivati dal catalogo eroi | E37 | **DONE** | 4/4 | — |

### Gameplay

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-CHARACTER-STATE` | Character State / Configuration System | E34 | **SPECIFIED** | 1/10 | _pianificato_ |

### Tools

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-WIKI-CHART-GENERATOR` | Generatore SVG deterministico dei radar | E37 | **DONE** | 4/4 | — |

## Release v0.5

### Networking

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-NET-AUTHORITY` | Multiplayer con autorità server | E40 · M10 | **SPECIFIED** | 1/8 | — |

## Release v0.6

### Actions

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-ABILITY-RUNTIME` | Runtime delle abilita' — GAS come esecutore, non come autorita' | E41 | **IDEA** | 0/10 | — |

## Release v0.7

### Networking

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-NET-DEDICATED` | Dedicated server | E42 | **IDEA** | 0/8 | — |

## Release v0.8

### Tools

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-BOT-COMPETENCE` | Schema di competenza del bot — cosa il bot sa davvero usare | E43 | **IDEA** | 0/6 | — |

## Oltre la v1.0

### Map

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-MAP-STRUCTURAL` | Strutture: integrita', crolli a catena e macerie | — | **IDEA** | 0/9 | — |
| `RT-FEAT-MAP-VERTICALITY` | Verticalita': vault, drop, salita e cadute | — | **IDEA** | 0/9 | — |
| `RT-FEAT-MAP-WATER-DYNAMICS` | Acqua tattica: profondita', flooding e corrente | — | **IDEA** | 0/9 | — |

### Tools

| Feature | Titolo | Roadmap | Stato | Gate | Scenario |
|---|---|---|---|---:|---|
| `RT-FEAT-TOOL-CONTROL-CENTER` | Project Control Center — la UI web del registry | — | **IMPLEMENTING** | 2/6 | — |
| `RT-FEAT-TOOL-SCENARIO-COMPOSER` | Scenario Composer — authoring visuale sopra il formato scenario canonico | M9 | **DESIGNED** | 0/7 | — |
| `RT-FEAT-TOOL-SKILL-WORKBENCH` | Skill Workbench — varianti di abilita' separate dal dato di produzione | M9 | **DESIGNED** | 0/7 | — |
