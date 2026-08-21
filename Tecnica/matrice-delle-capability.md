# Matrice delle capability

> **Tipo:** vista di navigazione, non normativa

> 🟡 **Questa pagina si dichiarava «pagina wiki» e non lo era mai stata.** Il documento sorgente —
> `Skill-Gameplay-Capability-Matrix_v0.1_CONSOLIDATED.md` del corpus vault, archiviato in
> `refactor-tactics-main.vault/docs/_consumati/` — porta in cima l'intestazione *Main Wiki Page*.
> Qui viene pubblicata per la prima volta, tradotta e collegata.

## A che cosa serve

Risponde a una domanda sola, e non a quella che si aspetterebbe chi legge il nome:

> **Quale contenuto dimostra quale capacità del gioco?**

Non è un catalogo di abilità — quelli sono le [[schede personaggio|Personaggi]] — e **non possiede lo
stato**. Serve a sapere che se una capacità si rompe, esiste **un** posto dove te ne accorgi.

Il termine di lavoro è *proprietario aureo*: il contenuto scelto per **dimostrare** quella capacità.
Non è l'unico che la usa; è quello su cui si misura se funziona.

## v0.1 — la baseline

Roster: [[Gadget|gadget]] · [[Phase|phase]] · [[Riktor|riktor]] · [[Wraith|wraith]].

| Capacità | Proprietario aureo | Nota |
|---|---|---|
| attacco base standard | Wraith — `Pulse Shot` | arma primaria |
| attacco base di controllo | Phase — `Pressure Jet` | applica bagnato e spinge |
| attacco base di utilità | Riktor — `Impact Shot` | cinetico |
| attacco base elettrico | Gadget — `Arc Pulse` | |
| bersaglio a linea | Gadget — `Linear Discharge` | linea più guadagno condizionale |
| **applicare** bagnato | Phase — `Pressure Jet` | l'**unica** capacità acquatica innata di Phase |
| **consumare** bagnato | Gadget — `Linear Discharge` | |
| propagazione conduttiva | Gadget — `Conductive Node` | |
| area elettrica | Gadget — `Overload` | ordinamento deterministico dei bersagli |
| area di supporto | Phase — `Circular Tide` | filtro sugli alleati |
| scatto puro | Phase — `Fluid Trail` | tre celle, **niente acqua** |
| scatto con danno sul percorso | Wraith — `Passing Blade` | colpisce chi attraversa |
| fumo e visibilità | Phase — `Mist Veil` | il fumo **non è** un elemento |
| copertura dinamica | Riktor — `Kinetic Panel` | |
| mutazione di una copertura | Riktor — `Reconfigure` | |
| carica, collisione e spinta | Riktor — `Ram` | primitive composte |
| contrattacco preparato | Gadget — `Reactive Capacitor` | |
| intercettazione preparata | Riktor — `Interposition` | protezione di un alleato |
| deviazione preparata | Wraith — `Deflection` | |
| azione predittiva | Wraith — `Intercept Shot` | **nessun** input dal vivo |
| previsione più riposizionamento | Wraith — `Feint` | |
| superficie d'acqua | mappa, o `Gadget.Sprinkler` | **accesso esterno** |
| reazione dal vivo universale | `Action.Overwatch` | `FIRE` / `HOLD` |
| differenziazione di `Brace` | `Profile.Grounding` · `Sidestep` · `Glance` | Riktor resta alla risposta base |

## Tre famiglie che si confondono di continuo

| Famiglia | Esempio | Scegli dal vivo? |
|---|---|---|
| reazione preparata | Riktor — `Interposition` | no, o automatica secondo la reazione |
| azione predittiva | Wraith — `Intercept Shot` | **no** |
| reazione rapida interattiva | `Overwatch` universale | **sì** — `FIRE` o `HOLD` |

> **`Intercept Shot` non è Overwatch.** È deciso interamente in pianificazione e si risolve da solo:
> nessuna finestra si apre.

E la distinzione fra profilo e scontro:

- un **profilo** più ricco può aprire una finestra **con un solo interlocutore** — quello che decidi
  sei tu, e basta;
- uno **scontro** esiste solo quando **entrambi** i partecipanti hanno almeno due risposte legali.

`STAND / READ / SHIFT` resta una fixture di playtest, non una legge del combattimento.

## Dove si risolve un trigger di movimento

Vale per le predittive come per l'Overwatch, e non ci sono scorciatoie geometriche:

```text
cella di partenza  →  ENTRA nella cella di destinazione  →  trigger  →  boundary
```

> **La posizione autorevole del bersaglio è la cella in cui è *entrato***, non quella da cui viene.

Da lì le regole normali si rivalutano tutte: linea di vista, traiettoria, copertura, orientamento, e
le politiche dichiarate dall'arma o dall'abilità.

## Competenza elementale

> ⚠️ **È una classificazione di design, non un sistema di runtime.** Nella v0.1 non esiste un
> «sistema di competenze» nel codice: serve a progettare e a documentare.

| Eroe | Competenza |
|---|---|
| Gadget | elettricità — **specialista** |
| Phase | acqua — **accesso** |
| Riktor | nessuna |
| Wraith | nessuna |

I verbi che contano sono cinque: **generare**, **applicare**, **propagare**, **trasformare**,
**consumare**. Che cosa conta per attribuire una competenza:

- un'azione fondamentale ospitata nel kit nativo di un eroe **conta**;
- l'equipaggiamento generico **no**: è accesso esterno, e chiunque potrebbe averlo.

### Phase ha *accesso* all'acqua, non la padroneggia

È la riga che spiega la correzione più visibile del roster:

| Contenuto | Ruolo rispetto all'acqua |
|---|---|
| `Pressure Jet` | **applica bagnato** |
| `Circular Tide` | **nessuno** — è un'area di supporto |
| `Fluid Trail` | **nessuno** — è uno scatto puro |
| `Mist Veil` | **nessuno** — fumo e visibilità |
| `Gadget.Sprinkler` | **genera** acqua — accesso esterno |
| acqua sulla mappa | sorgente ambientale |

Il dettaglio di che cosa è cambiato, e quando, sta in [[Phase|phase]].

> **Il fumo non è un elemento.** È un fenomeno ambientale che modifica la visibilità. Affinità e
> debolezza sono un asse ancora diverso.

## Quando una riga è davvero completa

Non quando qualcuno la spunta. Serve una catena di prove:

```text
owner o spec  →  feature  →  implementazione  →  TurnLog e reason code
              →  scenario o test  →  UI e anteprima, dove servono
              →  gate su build, dove serve
```

> **La wiki non possiede lo stato.** Lo stato reale è
> ⛔ *Stato delle feature* (ritirata il 2026-08-21; oggi [`roadmap-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-v0.1.md)); i numeri competitivi stanno nei cataloghi.

## Stato di sviluppo

Questa pagina non ha una feature propria, ed è corretto: è una **vista**. Ogni riga della matrice
rimanda a una feature che ha il proprio stato, e copiarlo qui creerebbe un secondo numero da tenere
allineato.

## Fonti normative

Nessuna. La sorgente è `Skill-Gameplay-Capability-Matrix_v0.1_CONSOLIDATED.md` del corpus vault,
archiviata in `refactor-tactics-main.vault/docs/_consumati/`, insieme ai due consolidamenti che l'hanno
prodotta (`CLAUDE_Consolidate_v0.1_Skill_Capability_Matrix_2026-08-16.md` e
`RefactorTactics_v0.1_Skill_Capability_Consolidation_2026-08-16.md`).

## Pagine collegate

[[Indice personaggi|Personaggi]] · [[Profilo tattico|Profilo-tattico]] ·
[[Azioni e movimento|azioni-e-movimento]] ·
[[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]] ·
[[Acqua ed elettricità|acqua-e-elettricita]]
