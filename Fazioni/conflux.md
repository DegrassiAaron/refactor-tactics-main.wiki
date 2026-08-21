# Conflux

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

![Conflux faction icon](images/factions/conflux.png)

> **FactionId:** `Faction.Conflux`  
> **Prima apparizione:** `v0.1`  
> **Membri iniziali:** [[Gadget|gadget]] · [[Phase|phase]]  
> **Stato Wiki:** identità filosofica/tattica e visual language definiti; lore storica dettagliata `TBD`

## Sintesi

Conflux legge il campo come un sistema dinamico di relazioni fra energia, ambiente e combattenti. Non cerca una configurazione immobile: costruisce connessioni e sfrutta le conseguenze che emergono.

> **Principio:** Tutto è collegato.

### Domanda tattica

> Come posso collegare e trasformare ciò che esiste sulla mappa?

## Motto

**Nothing stands alone.**  
*Nulla esiste isolato.*

> Il motto è ancora **provvisorio**.

## Identità e filosofia

Le fazioni di RefactorTactics non sono classi e non impongono una composizione di squadra. Descrivono una filosofia, un linguaggio visivo e modi naturali di cooperare. Un team può mescolare liberamente fazioni diverse e **non esistono bonus automatici per una composizione mono-fazione**.

## Valori

- interdipendenza;
- adattabilità;
- feedback;
- creatività sistemica;
- trasformazione;

## Affinità sistemica

**Wet → Electric / ambiente → conduzione**

Questa è un'affinità fra **sistemi**, non un'abilità della fazione. Ogni abilità resta nel kit del proprio personaggio.

## Dottrina tattica

- combo ambientali;
- propagazione di effetti;
- mobilità reattiva;
- controllo morbido;
- connessioni fra unità e terreno;

Un esempio di sinergia coerente con la fazione è:

> **Phase modifica il terreno e prepara Wet Territory; Gadget trasforma quella preparazione in rete conduttiva e payoff elettrico.**

Questa sinergia deve emergere dalle normali regole di movimento, terreno, targeting, reaction e simulazione; non da `FactionSetBonus` o modificatori nascosti.
> **Ownership:** questo esempio non definisce abilità condivise. Ogni abilità resta nel kit del proprio personaggio; la sinergia emerge dalle regole sistemiche. Lo ScenarioId è una fixture dimostrativa, non una fonte di gameplay.

## Linguaggio visivo

- curve;
- connessioni;
- nodi;
- flussi;
- circuiti organici;
- geometria aperta;
- transizioni;

### Simbolo

Tre nodi connessi da linee curve che convergono senza chiudere completamente la forma.

L'icona Wiki segue questo simbolo concettuale e usa la palette della fazione.

## Palette

| Token | HEX |
| --- | --- |
| Primary | `#16C7B7` |
| Secondary | `#39BDF2` |
| Dark | `#10272D` |
| Light | `#DDF7F3` |

### Palette dei membri

| Personaggio | Primary | Secondary | Accent | Faction Mark |
| --- | --- | --- | --- | --- |
| Gadget | `#12CDE3` | `#25313B` | `#8C6CFF` | `#16C7B7` |
| Phase | `#36BFC5` | `#174B64` | `#DDF7F3` | `#16C7B7` |

**Faction Mark** è un accento identitario secondario. Non sostituisce la palette personale del personaggio e non coincide con il colore runtime di squadra.

## Membri

| Personaggio | Signature | Faction Mark |
| --- | --- | --- |
| [[Gadget\|gadget]] | Conductive Network | `#16C7B7` |
| [[Phase\|phase]] | Wet Territory | `#16C7B7` |

## Esempio di sinergia

### Conductive Flood

**ScenarioId:** `Team.Conflux.GadgetPhase.ConductiveFlood`  
**Status:** `GATED / non trovato nel registry corrente`

Phase modifica il terreno e prepara Wet Territory; Gadget trasforma quella preparazione in rete conduttiva e payoff elettrico.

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

**Che cosa studia:** reti, propagazioni, connessioni, adattamento, comportamenti emergenti.

**Come legge un Refactor:** una proprietà naturale dei sistemi abbastanza interconnessi. Il problema
non è impedire ogni cambiamento — è capire come indirizzarlo.

**Archivi riservati:** log di connessioni e percorsi emergenti che non risultavano presenti
nell'architettura originaria dei sistemi osservati.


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
- [[Gadget|gadget]] · [[Phase|phase]]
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

