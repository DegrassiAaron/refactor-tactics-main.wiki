# RefactorTactics — Personaggi

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

La Wiki distingue il roster operativo dalle basi asset Paragon.

Per confrontare due eroi senza confrontare numeri che parlano lingue diverse, vedi
[[Profilo tattico|Profilo-tattico]]: le sei dimensioni con cui si legge un personaggio.

## Roster v0.1 — RefactorTactics

![Roster v0.1: Gadget, Phase, Riktor e Wraith con ruolo e stile di gioco](images/wiki/core/09_roster-v0.1.png)

- [[Gadget|flux]] — base visuale: `Paragon.Gadget`
- [[Phase|riva]] — base visuale: `Paragon.Phase`
- [[Riktor|bastion]] — base visuale: `Paragon.Riktor`
- [[Wraith|vektor]] — base visuale: `Paragon.Wraith`

### I quattro profili, a confronto

Quattro forme diverse, non quattro livelli di forza: ogni eroe fa una cosa meglio degli altri e
paga altrove. Un profilo ampio e regolare qui sarebbe un difetto di design, non un obiettivo.

| | |
|:--:|:--:|
| ![Gadget — Controller — Profile Radar: Offesa 5, Durabilità 7, Mobilità 7, Controllo 2, Supporto 1, Informazione 7](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/flux-profile.svg) | ![Phase — Support — Profile Radar: Offesa 1, Durabilità 7, Mobilità 8, Controllo 7, Supporto 8, Informazione 5](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/riva-profile.svg) |
| **[[Gadget\|flux]]** — Controller | **[[Phase\|riva]]** — Support |
| ![Riktor — Guardian — Profile Radar: Offesa 3, Durabilità 8, Mobilità 6, Controllo 9, Supporto 2, Informazione 5](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/bastion-profile.svg) | ![Wraith — Striker — Profile Radar: Offesa 4, Durabilità 7, Mobilità 9, Controllo 4, Supporto 1, Informazione 6](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/vektor-profile.svg) |
| **[[Riktor\|bastion]]** — Guardian | **[[Wraith\|vektor]]** — Striker |

Le sei dimensioni, cosa misurano e cosa **non** misurano ancora: [[Profilo tattico|Profilo-tattico]].

## Roster v0.2 — asset base Paragon

- [[Steel|steel]]
- [[Aurora|aurora]]
- [[Murdock|murdock]]
- [[Kwang|kwang]]

## Tutti gli asset Paragon

➡️ **[[Indice completo dei 38 personaggi/asset hero Paragon|paragon]]**

Gli altri 34 slot sono conservati in `candidates/`: hanno Signature e dipendenze tecniche definite, ma non una release, un kit o statistiche competitive approvate.

## Regola di lettura

- `IMPLEMENTED` / v0.1: valori runtime/canonici dove presenti.
- `DATA_SPEC` / v0.2: design numerico pianificato, non runtime v0.1.
- `SIGNATURE_DEFINED` / Candidate: solo identità meccanica e framework; kit e numeri restano TBD.

## Regola sui kit

Le abilità sono organizzate per **personaggio**, non per combinazione di eroi. Le sinergie sono documentate separatamente in [[Sinergie e combinazioni|sinergie-e-combinazioni]].

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-CHAR-V01-ROSTER -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-CHAR-V01-ROSTER` · Release: `v0.1` · Roadmap: `E6.1, E6.2, E6.3, E6.4, E6.5, E6.6, E6.7`  
> Stato: **INTEGRATED** · Gate: `6/8`  
> Scenario: `Combat.BasicAttack`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-CHAR-V01-ROSTER -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-CHAR-PRESENTATION -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-CHAR-PRESENTATION` · Release: `v0.1` · Roadmap: `E21.1, E21.2, E21.3 · M8`  
> Stato: **IMPLEMENTING** · Gate: `1/7`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-CHAR-PRESENTATION -->
