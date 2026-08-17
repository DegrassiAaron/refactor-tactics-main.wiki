# Sinergie e combinazioni

> **Tipo:** guida giocatore, non normativa  
> **Owner normativo:** `docs/gameplay/spec-ownership-abilita-interazioni-sinergie.md`

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

Le **abilità appartengono ai singoli personaggi**. RefactorTactics non raggruppa le abilità in "combo di coppia", "kit di fazione" o pacchetti legati a una specifica composizione.

La sinergia nasce quando **due o più definizioni indipendenti** interagiscono attraverso le normali regole del gioco: stati, superfici, geometria, movimento, cover, targeting, informazione e reaction.

## Regola fondamentale

```text
Personaggio
└── abilità proprie

Sistema di gioco
└── stati / superfici / tag / eventi / geometria

Sinergia
└── esempio derivato dall'interazione dei due livelli sopra
```

Quindi:

- `Phase` può applicare `Wet` perché è una proprietà del suo kit;
- `Hero.Gadget.LinearDischarge` legge `Wet` perché è una proprietà della sua abilità;
- **Phase + Gadget** è un esempio di sinergia, non una nuova abilità e non un legame hard-coded fra i due eroi.

## Tre livelli distinti

### 1. Kit del personaggio

È la fonte delle sue abilità, reaction, risorsa firma, varianti ed equipaggiamento specifico. Una pagina personaggio non possiede regole di un altro personaggio.

Ogni abilità ha il proprio `AbilityId`/Action ID, owner, targeting, fase, costo, cooldown ed effetti: la pagina di un personaggio documenta **solo il suo kit**.

### 2. Interazione sistemica

È una regola che esiste indipendentemente da chi la produce. Esempi:

| Interazione | Lettura |
| --- | --- |
| `Wet → Electric` | una sorgente applica Wet; un effetto elettrico può leggerlo |
| `Push → Hazard` | uno spostamento forzato porta una unità in una cella pericolosa |
| `Cover/Door → LOS` | una modifica topologica cambia tiro e visibilità |
| `Route Control → Prediction` | restringere le rotte rende una Predictive Action più leggibile |
| `Noise → Reaction` | un evento sonoro autorizzato può generare informazione/opportunity |

La regola deve vivere nel sistema proprietario: terreno, status, movement, cover, perception, reaction, ecc.

### 3. Sinergia tattica

È un **esempio** di come personaggi indipendenti possono sfruttare una stessa interazione. Non crea automaticamente bonus di squadra, abilità condivise o nuove regole.

## Esempi del roster

![Quattro esempi di combinazione ambientale fra i personaggi del roster v0.1](images/wiki/core/06_combo-ambientali-v0.1.png)

> **Come leggere la figura.** Le frecce non sono abilità di coppia: ogni riga è una **interazione sistemica**
> (Wet, spinta, terreno pericoloso, copertura) che due kit indipendenti riescono a sfruttare. La stessa riga
> funzionerebbe con qualunque altra sorgente valida dello stesso stato.
>
> Un nome è storico: la scarica elettrica di Gadget si chiama `Hero.Gadget.LinearDischarge` — *Scarica lineare* — non
> «Arc Lance». Gli altri corrispondono al catalogo: `Hero.Phase.PressureJet`, `Hero.Phase.CircularTide`, `Hero.Riktor.Ram`,
> `Hero.Gadget.ConductiveNode`, `Hero.Riktor.KineticPanel`, `Hero.Wraith.InterceptShot`.

### Gadget + Phase — Wet → Electric

Phase può creare `Wet`; Gadget può sfruttarlo con `LinearDischarge`. La dipendenza è **dallo stato Wet**, non da `Hero.Phase`.

### Riktor + Wraith — Route Control → Prediction

Riktor può modificare linee e percorsi; Wraith beneficia quando il movimento avversario diventa più prevedibile. Wraith non riceve un'abilità speciale perché Riktor è in squadra.

### Steel + Murdock — Protection → Fire Sector

Steel protegge e stabilizza una zona; Murdock può investire tempo/risorse per controllare un settore di tiro. La cooperazione usa difesa, posizione e targeting ordinari.

### Aurora + Kwang — Terrain Shaping → Anchor Geometry

Aurora modifica il valore delle rotte; Kwang sceglie dove piazzare il proprio Anchor. Nessuna delle due abilità appartiene alla combinazione Aurora+Kwang.

## Fazioni

Le fazioni descrivono identità, filosofia, linguaggio visivo e affinità tattiche. **Non definiscono kit condivisi e non concedono `FactionSetBonus` impliciti.**

Le pagine fazione mostrano quindi **esempi di sinergia**, non "abilità della fazione".

## Scenari

Uno scenario può dimostrare una combinazione specifica, per esempio `Team.Conflux.GadgetPhase.ConductiveFlood`, ma lo scenario è soltanto una **fixture dimostrativa**:

```text
Scenario
→ seleziona personaggi e intenti
→ usa abilità già definite nei rispettivi kit
→ attraversa le regole sistemiche normali
→ produce TurnLog / esito
```

Il percorso è quello normale — `Planning → Commit → Snapshot → Resolver → TurnLog` — senza scorciatoie
riservate allo scenario.

Lo scenario non deve contenere una seconda implementazione dell'abilità o una regola speciale `if Gadget && Phase`.

## Regola per la Wiki

Quando una pagina cita una combinazione:

1. nomina prima la **regola sistemica**;
2. presenta i personaggi come **esempio**;
3. collega alle singole pagine personaggio per i kit;
4. non attribuisce un'abilità a una coppia o a una fazione;
5. non inventa bonus di composizione.

## Stato

Questa pagina è una guida player-facing derivata dal modello dati e dalle decisioni di progetto. I valori competitivi restano nei cataloghi/versioni canoniche della repository.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ENV-SYSTEMIC-COMBOS -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ENV-SYSTEMIC-COMBOS` · Release: `v0.1` · Roadmap: `E8.5`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Visual.Combat.WaterElectric`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ENV-SYSTEMIC-COMBOS -->
