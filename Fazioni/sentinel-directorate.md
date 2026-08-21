# Sentinel Directorate

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

![Sentinel Directorate faction icon](images/factions/sentinel-directorate.png)

> **FactionId:** `Faction.Sentinel`  
> **Prima apparizione:** `v0.2`  
> **Membri iniziali:** [[Steel|steel]] · [[Murdock|murdock]]  
> **Stato Wiki:** identità filosofica/tattica e visual language definiti; lore storica dettagliata `TBD`

## Sintesi

Sentinel Directorate costruisce sicurezza locale: protegge ciò che conta, sorveglia settori e prepara risposte prima che la minaccia attraversi la linea.

> **Principio:** Una posizione controllata diventa una certezza.

### Domanda tattica

> Quale zona dobbiamo rendere imprendibile?

## Motto

**Hold what matters.**  
*Mantieni ciò che conta.*

> Il motto è ancora **provvisorio**.

## Identità e filosofia

Le fazioni di RefactorTactics non sono classi e non impongono una composizione di squadra. Descrivono una filosofia, un linguaggio visivo e modi naturali di cooperare. Un team può mescolare liberamente fazioni diverse e **non esistono bonus automatici per una composizione mono-fazione**.

## Valori

- protezione;
- sicurezza;
- controllo territoriale;
- superiorità locale;
- sorveglianza;
- risposta preparata;

## Affinità sistemica

**Protection → Fire Sector**

Questa è un'affinità fra **sistemi**, non un'abilità della fazione. Ogni abilità resta nel kit del proprio personaggio.

## Dottrina tattica

- protezione ravvicinata;
- interposizione;
- settori di tiro;
- Overwatch;
- difesa di obiettivi;
- controllo area;

Un esempio di sinergia coerente con la fazione è:

> **Steel controlla e protegge lo spazio vicino; Murdock domina lo spazio lontano con Focus e Fire Sector.**

Questa sinergia deve emergere dalle normali regole di movimento, terreno, targeting, reaction e simulazione; non da `FactionSetBonus` o modificatori nascosti.
> **Ownership:** questo esempio non definisce abilità condivise. Ogni abilità resta nel kit del proprio personaggio; la sinergia emerge dalle regole sistemiche. Lo ScenarioId è una fixture dimostrativa, non una fonte di gameplay.

## Linguaggio visivo

- piastre;
- scudi;
- settori;
- reticoli radar;
- indicatori di sorveglianza;
- geometria robusta;
- layering protettivo;

### Simbolo

Scudo stilizzato attraversato da un settore di tiro o radar.

L'icona Wiki segue questo simbolo concettuale e usa la palette della fazione.

## Palette

| Token | HEX |
| --- | --- |
| Primary | `#356FF6` |
| Secondary | `#8794A4` |
| Dark | `#172538` |
| Light | `#E3EBF4` |

### Palette dei membri

| Personaggio | Primary | Secondary | Accent | Faction Mark |
| --- | --- | --- | --- | --- |
| Steel | `#547693` | `#343C45` | `#D9E5F0` | `#356FF6` |
| Murdock | `#192B45` | `#59697D` | `#497FF5` | `#356FF6` |

**Faction Mark** è un accento identitario secondario. Non sostituisce la palette personale del personaggio e non coincide con il colore runtime di squadra.

## Membri

| Personaggio | Signature | Faction Mark |
| --- | --- | --- |
| [[Steel\|steel]] | Guard Meter | `#356FF6` |
| [[Murdock\|murdock]] | Focus + Fire Sector | `#356FF6` |

## Esempio di sinergia

### Hold the Line

**ScenarioId:** `Team.Sentinel.SteelMurdock.HoldTheLine`  
**Status:** `GATED / non trovato nel registry corrente`

Steel controlla e protegge lo spazio vicino; Murdock domina lo spazio lontano con Focus e Fire Sector.

La specifica di design richiede che lo scenario usi la normale pipeline:

`Planning → Commit → Snapshot → Resolver → TurnLog`

e che non introduca logica speciale per la fazione.

## Scenario dimostrativo

Al momento lo Stable Scenario ID è definito nella specifica delle fazioni, ma **non è stato trovato nel registry/codice corrente della repository**. Per questo la Wiki lo presenta come **Gated**, non come scenario già lanciabile.

Quando diventa `Active`, questa sezione dovrà indicare anche:

- path reale dello scenario;
- MapId;
- modalità Visual/Fast/Headless;
- requisiti;
- expected result;
- StateHash / LogHash quando usati come golden.

## Lore

### Canon attuale

Sono canoniche l'identità filosofica, la dottrina tattica, il roster iniziale e il linguaggio visivo descritti in questa pagina.

### Rapporto con Harmonic e Refactor

> 🟡 **Proposta, non canone.** Questa sezione viene dagli handoff *Harmonic Factor System* e
> *Ridefinizione di Arcano / ARC* del corpus vault (16 agosto 2026). Nessun owner doc del repository
> la ratifica. Il sistema che descrive sta in [[Harmonic e ARC|harmonic-e-arc]].

**Che cosa studia:** come stabilizzare zone, proteggere infrastrutture, contenere hazard, mantenere
condizioni operative sicure e rispondere agli incidenti.

**Come legge un Refactor:** fuori controllo, è prima di tutto un **evento di sicurezza**. Va
contenuto, stabilizzato o evacuato.

**Archivi riservati:** Active Refactor Zones, fallimenti di contenimento, incidenti armonici
persistenti, e siti che continuano a modificarsi dopo il termine apparente dell'evento iniziale.


### TBD

Non sono ancora definiti in modo canonico:

- origine geopolitica;
- fondatori;
- leadership;
- territorio/pianeta;
- cronologia storica;
- guerre e alleanze.

Questi elementi non vengono inventati nella Wiki.

## Colore di fazione != colore squadra

La fazione è identità narrativa e visiva. Il colore squadra dipende invece dal match. La baseline proposta per la leggibilità runtime resta separata (`Friendly` / `Enemy`) e non deve recolorare completamente il personaggio.

## Collegamenti

- [[Fazioni|Fazioni]]
- [[Steel|steel]] · [[Murdock|murdock]]
- [[Meccaniche|Meccaniche]]
- [[Sinergie e combinazioni|sinergie-e-combinazioni]]
- [[Come si gioca|come-si-gioca]]

## Fonte

Questa pagina deriva dalla specifica **RefactorTactics — Consolidamento fazioni, identità visiva, roster e scenari di cooperazione** del 2026-08-08.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-FACTION-SYSTEM` · Release: `v0.2` · Roadmap: `E35`  
> Stato: **DESIGNED** · Gate: `0/7`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

