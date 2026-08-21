# Resonance

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

![Resonance faction icon](images/factions/resonance.png)

> **FactionId:** `Faction.Resonance`  
> **Prima apparizione:** `v0.2`  
> **Membri iniziali:** [[Aurora|aurora]] · [[Kwang|kwang]]  
> **Stato Wiki:** identità filosofica/tattica e visual language definiti; lore storica dettagliata `TBD`

## Sintesi

Resonance tratta il combattimento come preparazione, allineamento e timing. Gli elementi non sono il fine: servono a costruire una geometria e un momento in cui posizione e potere entrano in risonanza.

> **Principio:** Potere e posizione hanno valore quando entrano in risonanza.

### Domanda tattica

> Come preparo il campo e il momento giusto per entrare in sintonia?

## Motto

**Find the moment.**  
*Trova il momento.*

> Il motto è ancora **provvisorio**.

## Identità e filosofia

Le fazioni di RefactorTactics non sono classi e non impongono una composizione di squadra. Descrivono una filosofia, un linguaggio visivo e modi naturali di cooperare. Un team può mescolare liberamente fazioni diverse e **non esistono bonus automatici per una composizione mono-fazione**.

## Valori

- preparazione;
- allineamento;
- timing;
- commitment;
- controllo della geometria;

## Affinità sistemica

**Terrain Shaping → Anchor Geometry**

Questa è un'affinità fra **sistemi**, non un'abilità della fazione. Ogni abilità resta nel kit del proprio personaggio.

## Dottrina tattica

- terrain shaping;
- controllo delle rotte;
- ancore posizionali;
- pressione su punti preparati;
- esecuzione nel momento favorevole;

Un esempio di sinergia coerente con la fazione è:

> **Aurora trasforma il valore delle rotte con Frozen Domain; Kwang piazza Electric Anchor nel punto che quella trasformazione rende strategico.**

Questa sinergia deve emergere dalle normali regole di movimento, terreno, targeting, reaction e simulazione; non da `FactionSetBonus` o modificatori nascosti.
> **Ownership:** questo esempio non definisce abilità condivise. Ogni abilità resta nel kit del proprio personaggio; la sinergia emerge dalle regole sistemiche. Lo ScenarioId è una fixture dimostrativa, non una fonte di gameplay.

## Linguaggio visivo

- cerchi concentrici;
- onde;
- geometria radiale;
- ancore;
- nuclei;
- pattern ritmici;
- strutture concentriche;

### Simbolo

Due anelli interrotti attorno a un nucleo centrale.

L'icona Wiki segue questo simbolo concettuale e usa la palette della fazione.

## Palette

| Token | HEX |
| --- | --- |
| Primary | `#725CF4` |
| Secondary | `#B8A9F7` |
| Dark | `#292638` |
| Light | `#DDDDEC` |

### Palette dei membri

| Personaggio | Primary | Secondary | Accent | Faction Mark |
| --- | --- | --- | --- | --- |
| Aurora | `#9CE5F5` | `#EEF8FA` | `#A38BEF` | `#725CF4` |
| Kwang | `#6547D8` | `#292736` | `#E5B84B` | `#725CF4` |

**Faction Mark** è un accento identitario secondario. Non sostituisce la palette personale del personaggio e non coincide con il colore runtime di squadra.

## Membri

| Personaggio | Signature | Faction Mark |
| --- | --- | --- |
| [[Aurora\|aurora]] | Frozen Domain | `#725CF4` |
| [[Kwang\|kwang]] | Electric Anchor | `#725CF4` |

## Esempio di sinergia

### Frozen Anchor

**ScenarioId:** `Team.Resonance.AuroraKwang.FrozenAnchor`  
**Status:** `GATED / non trovato nel registry corrente`

Aurora trasforma il valore delle rotte con Frozen Domain; Kwang piazza Electric Anchor nel punto che quella trasformazione rende strategico.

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

**Che cosa studia:** stati armonici, timing, allineamento, attrattori, configurazioni ricorrenti.

**Come legge un Refactor:** il risultato visibile di una configurazione armonica più profonda.

**Archivi riservati:** gli **Harmonic Attractors** — stati finali che ricorrono in sistemi molto
diversi. Il punto controverso non è che si somiglino: alcuni sembrano *identici*.

> La distinzione che la sorgente chiede di preservare parola per parola:
> **Conflux studia la rete. Resonance studia lo stato della rete.**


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
- [[Aurora|aurora]] · [[Kwang|kwang]]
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

