# Constrine

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

![Constrine faction icon](images/factions/constrine.png)

> **FactionId:** `Faction.Constrine`  
> **Prima apparizione:** `v0.1`  
> **Membri iniziali:** [[Riktor|riktor]] · [[Wraith|wraith]]  
> **Stato Wiki:** identità filosofica/tattica e visual language definiti; lore storica dettagliata `TBD`

## Sintesi

Constrine considera il caos un problema di possibilità e geometria. Riduce le opzioni disponibili finché le rotte e le decisioni dell'avversario diventano più leggibili e quindi punibili.

> **Principio:** Ciò che è delimitato può essere controllato.

### Domanda tattica

> Come restringo le possibilità finché il nemico diventa prevedibile?

## Motto

**Define the possible.**  
*Definisci ciò che è possibile.*

> Il motto è ancora **provvisorio**.

## Identità e filosofia

Le fazioni di RefactorTactics non sono classi e non impongono una composizione di squadra. Descrivono una filosofia, un linguaggio visivo e modi naturali di cooperare. Un team può mescolare liberamente fazioni diverse e **non esistono bonus automatici per una composizione mono-fazione**.

## Valori

- struttura;
- controllo;
- disciplina;
- affidabilità;
- previsione;

## Affinità sistemica

**Route Control → Prediction**

Questa è un'affinità fra **sistemi**, non un'abilità della fazione. Ogni abilità resta nel kit del proprio personaggio.

## Dottrina tattica

- coperture;
- interdizione;
- controllo geometrico;
- prediction;
- reaction;
- pressione sulle rotte;

Un esempio di sinergia coerente con la fazione è:

> **Riktor restringe o protegge le linee; Wraith usa la rotta rimasta più probabile per prediction e interception.**

Questa sinergia deve emergere dalle normali regole di movimento, terreno, targeting, reaction e simulazione; non da `FactionSetBonus` o modificatori nascosti.
> **Ownership:** questo esempio non definisce abilità condivise. Ogni abilità resta nel kit del proprio personaggio; la sinergia emerge dalle regole sistemiche. Lo ScenarioId è una fixture dimostrativa, non una fonte di gameplay.

## Linguaggio visivo

- angoli netti;
- segmenti;
- parentesi;
- strutture;
- reticoli;
- geometria chiusa;
- delimitazioni;

### Simbolo

Esagono incompleto delimitato da due strutture laterali.

L'icona Wiki segue questo simbolo concettuale e usa la palette della fazione.

## Palette

| Token | HEX |
| --- | --- |
| Primary | `#D7A83E` |
| Secondary | `#67717D` |
| Dark | `#20242A` |
| Light | `#E9E2D3` |

### Palette dei membri

| Personaggio | Primary | Secondary | Accent | Faction Mark |
| --- | --- | --- | --- | --- |
| Riktor | `#B97842` | `#343A42` | `#F0B94C` | `#D7A83E` |
| Wraith | `#8D3851` | `#303641` | `#D8B766` | `#D7A83E` |

**Faction Mark** è un accento identitario secondario. Non sostituisce la palette personale del personaggio e non coincide con il colore runtime di squadra.

## Membri

| Personaggio | Signature | Faction Mark |
| --- | --- | --- |
| [[Riktor\|riktor]] | Directional Structures | `#D7A83E` |
| [[Wraith\|wraith]] | Prediction / Interception | `#D7A83E` |

## Esempio di sinergia

### The Only Exit

**ScenarioId:** `Team.Constrine.RiktorWraith.OnlyExit`  
**Status:** `GATED / non trovato nel registry corrente`

Riktor restringe o protegge le linee; Wraith usa la rotta rimasta più probabile per prediction e interception.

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

**Che cosa studia:** vincoli, geometria, contenimento, stabilità, prevedibilità.

**Come legge un Refactor:** utile soltanto quando i suoi confini sono conosciuti, controllabili e
ripetibili.

**Archivi riservati:** configurazioni geometriche che sembrano aumentare la probabilità di anomalie e
di Refactor non standard. In alcuni archivi compaiono come **Forbidden Configurations**.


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
- [[Riktor|riktor]] · [[Wraith|wraith]]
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

