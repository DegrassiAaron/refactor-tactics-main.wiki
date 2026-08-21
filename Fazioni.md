# Fazioni

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

![RefactorTactics factions](images/factions/factions-overview.png)

Le fazioni definiscono **identità narrativa, filosofia, dottrina tattica, linguaggio visivo e legami fra personaggi**. Non sono classi e non concedono bonus automatici.

> Il mondo in cui si muovono — l'Harmonic Coupling, The Refactor, che cosa sono gli eventi ARC — sta
> in [[Lore|Lore]]. È worldbuilding **non ancora ratificato**, e la pagina lo dichiara.

Il roster iniziale di otto personaggi è distribuito su quattro fazioni:

### [[Conflux|conflux]]

![Conflux](images/factions/conflux.png)

**`Faction.Conflux`** · prima apparizione **v0.1**  
**Membri:** Gadget + Phase  
**Principio:** Tutto è collegato.  
**Palette primaria:** `#16C7B7`
### [[Constrine|constrine]]

![Constrine](images/factions/constrine.png)

**`Faction.Constrine`** · prima apparizione **v0.1**  
**Membri:** Riktor + Wraith  
**Principio:** Ciò che è delimitato può essere controllato.  
**Palette primaria:** `#D7A83E`
### [[Sentinel Directorate|sentinel-directorate]]

![Sentinel Directorate](images/factions/sentinel-directorate.png)

**`Faction.Sentinel`** · prima apparizione **v0.2**  
**Membri:** Steel + Murdock  
**Principio:** Una posizione controllata diventa una certezza.  
**Palette primaria:** `#356FF6`
### [[Resonance|resonance]]

![Resonance](images/factions/resonance.png)

**`Faction.Resonance`** · prima apparizione **v0.2**  
**Membri:** Aurora + Kwang  
**Principio:** Potere e posizione hanno valore quando entrano in risonanza.  
**Palette primaria:** `#725CF4`

## Mappa del roster

| Fazione | FactionId | Release iniziale | Membri | Affinità sistemica |
| --- | --- | --- | --- | --- |
| [[Conflux\|conflux]] | `Faction.Conflux` | v0.1 | [[Gadget\|gadget]], [[Phase\|phase]] | Wet → Electric / ambiente → conduzione |
| [[Constrine\|constrine]] | `Faction.Constrine` | v0.1 | [[Riktor\|riktor]], [[Wraith\|wraith]] | Route Control → Prediction |
| [[Sentinel Directorate\|sentinel-directorate]] | `Faction.Sentinel` | v0.2 | [[Steel\|steel]], [[Murdock\|murdock]] | Protection → Fire Sector |
| [[Resonance\|resonance]] | `Faction.Resonance` | v0.2 | [[Aurora\|aurora]], [[Kwang\|kwang]] | Terrain Shaping → Anchor Geometry |

L'affinità è un legame fra **sistemi**, non un'abilità di fazione: ogni abilità resta nel kit del proprio personaggio.

## Abilità e fazioni

Le abilità **non** appartengono alle fazioni e non vengono raggruppate per coppia di personaggi. Ogni kit resta autonomo; le affinità di fazione aiutano a raccontare e scoprire sinergie che emergono dalle regole comuni. Vedi [[Sinergie e combinazioni|sinergie-e-combinazioni]].

## Regole importanti

- **Fazione != classe:** membri della stessa fazione possono avere ruoli molto diversi.
- **Fazione != squadra:** una composizione può mescolare liberamente fazioni.
- **Nessun faction bonus:** le sinergie emergono dalle normali regole del gioco.
- **Colore personaggio, colore fazione e colore squadra sono tre livelli distinti.**
- La Wiki non inventa lore storica ancora non definita.

## Scenari dimostrativi di sinergia

| Fazione | ScenarioId | Stato Wiki |
| --- | --- | --- |
| Conflux | `Team.Conflux.GadgetPhase.ConductiveFlood` | Gated |
| Constrine | `Team.Constrine.RiktorWraith.OnlyExit` | Gated |
| Sentinel Directorate | `Team.Sentinel.SteelMurdock.HoldTheLine` | Gated |
| Resonance | `Team.Resonance.AuroraKwang.FrozenAnchor` | Gated |

Gli ID sono definiti nella specifica di design, ma non risultano ancora presenti nel registry/codice corrente della repository; non vengono quindi presentati come scenari già giocabili.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-FACTION-SYSTEM` · Release: `v0.2` · Roadmap: `E35`  
> Stato: **DESIGNED** · Gate: `0/7`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-FACTION-SCENARIOS` · Release: `v0.2` · Roadmap: `—`  
> Stato: **DESIGNED** · Gate: `0/7`  
> Scenario: `Team.Conflux.GadgetPhase.ConductiveFlood (pianificato)`  
> Gli scenari di fazione sono **dichiarati ma non esistono** in `Scenarios/`: non si possono ancora giocare.  
> Verificato il `2026-08-08` su `2094b86`

