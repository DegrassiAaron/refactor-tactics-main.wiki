# Fazioni

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-FACTION-SYSTEM -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-FACTION-SYSTEM` · Release: `v0.2` · Roadmap: `—`  
> Stato: **DESIGNED** · Gate: `0/7`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-FACTION-SYSTEM -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-FACTION-SCENARIOS -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-FACTION-SCENARIOS` · Release: `v0.2` · Roadmap: `—`  
> Stato: **DESIGNED** · Gate: `0/7`  
> Scenario: `Team.Conflux.FluxRiva.ConductiveFlood (pianificato)`  
> Gli scenari di fazione sono **dichiarati ma non esistono** in `Scenarios/`: non si possono ancora giocare.  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-FACTION-SCENARIOS -->

![RefactorTactics factions](images/factions/factions-overview.png)

Le fazioni definiscono **identità narrativa, filosofia, dottrina tattica, linguaggio visivo e legami fra personaggi**. Non sono classi e non concedono bonus automatici.

Il roster iniziale di otto personaggi è distribuito su quattro fazioni:

### [[Conflux|Fazione-Conflux]]

![Conflux](images/factions/conflux.png)

**`Faction.Conflux`** · prima apparizione **v0.1**  
**Membri:** Flux + Riva  
**Principio:** Tutto è collegato.  
**Palette primaria:** `#16C7B7`
### [[Constrine|Fazione-Constrine]]

![Constrine](images/factions/constrine.png)

**`Faction.Constrine`** · prima apparizione **v0.1**  
**Membri:** Bastion + Vektor  
**Principio:** Ciò che è delimitato può essere controllato.  
**Palette primaria:** `#D7A83E`
### [[Sentinel Directorate|Fazione-Sentinel-Directorate]]

![Sentinel Directorate](images/factions/sentinel-directorate.png)

**`Faction.Sentinel`** · prima apparizione **v0.2**  
**Membri:** Steel + Murdock  
**Principio:** Una posizione controllata diventa una certezza.  
**Palette primaria:** `#356FF6`
### [[Resonance|Fazione-Resonance]]

![Resonance](images/factions/resonance.png)

**`Faction.Resonance`** · prima apparizione **v0.2**  
**Membri:** Aurora + Kwang  
**Principio:** Potere e posizione hanno valore quando entrano in risonanza.  
**Palette primaria:** `#725CF4`

## Mappa del roster

| Fazione | FactionId | Release iniziale | Membri |
| --- | --- | --- | --- |
| [[Conflux|Fazione-Conflux]] | `Faction.Conflux` | v0.1 | [[Flux|Personaggio-flux]], [[Riva|Personaggio-riva]] |
| [[Constrine|Fazione-Constrine]] | `Faction.Constrine` | v0.1 | [[Bastion|Personaggio-bastion]], [[Vektor|Personaggio-vektor]] |
| [[Sentinel Directorate|Fazione-Sentinel-Directorate]] | `Faction.Sentinel` | v0.2 | [[Steel|Personaggio-steel]], [[Murdock|Personaggio-murdock]] |
| [[Resonance|Fazione-Resonance]] | `Faction.Resonance` | v0.2 | [[Aurora|Personaggio-aurora]], [[Kwang|Personaggio-kwang]] |

## Abilità e fazioni

Le abilità **non** appartengono alle fazioni e non vengono raggruppate per coppia di personaggi. Ogni kit resta autonomo; le affinità di fazione aiutano a raccontare e scoprire sinergie che emergono dalle regole comuni. Vedi [[Sinergie e combinazioni|Sinergie-e-Combinazioni]].

## Regole importanti

- **Fazione != classe:** membri della stessa fazione possono avere ruoli molto diversi.
- **Fazione != squadra:** una composizione può mescolare liberamente fazioni.
- **Nessun faction bonus:** le sinergie emergono dalle normali regole del gioco.
- **Colore personaggio, colore fazione e colore squadra sono tre livelli distinti.**
- La Wiki non inventa lore storica ancora non definita.

## Scenari dimostrativi di sinergia

| Fazione | ScenarioId | Stato Wiki |
| --- | --- | --- |
| Conflux | `Team.Conflux.FluxRiva.ConductiveFlood` | Gated |
| Constrine | `Team.Constrine.BastionVektor.OnlyExit` | Gated |
| Sentinel Directorate | `Team.Sentinel.SteelMurdock.HoldTheLine` | Gated |
| Resonance | `Team.Resonance.AuroraKwang.FrozenAnchor` | Gated |

Gli ID sono definiti nella specifica di design, ma non risultano ancora presenti nel registry/codice corrente della repository; non vengono quindi presentati come scenari già giocabili.
