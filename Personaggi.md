# Personaggi

## Scegliere un personaggio

Il roster della v0.1 ha quattro personaggi, e sono **quattro modi diversi di giocare la stessa
partita** — non quattro livelli di forza. Ognuno fa una cosa meglio degli altri e paga altrove: un
personaggio bravo in tutto sarebbe un difetto di design, non un obiettivo.

Il modo più rapido per scegliere è leggere cosa ciascuno **vuole** fare e cosa **teme**.

| Personaggio | Vuole | Teme |
|---|---|---|
| **[[Gadget\|gadget]]** · Controller | preparare il campo e convertire il setup nel momento giusto | di essere raggiunto — è il più fragile dei quattro |
| **[[Phase\|phase]]** · Support | preparare il terreno perché siano gli altri a sfruttarlo | di restare sola in un duello — ha l'offesa più bassa |
| **[[Riktor\|riktor]]** · Guardian | chiudere uno spazio e incassare al posto del compagno | di essere aggirato, o separato dagli alleati |
| **[[Wraith\|wraith]]** · Striker | indovinare dove passerai e trovarsi già lì | di sbagliare quella previsione e restare esposto |

### Da dove cominciare

- **Se è la tua prima partita**, prendi Riktor: ha i punti vita più alti e le scelte più leggibili.
- **Se ti piace pianificare**, Gadget e Phase premiano chi guarda la mappa prima dei nemici.
- **Se vuoi decidere tu quando comincia lo scontro**, Wraith si muove più di tutti.

### I quattro profili, a confronto

Quattro forme diverse. La forma dice **come si gioca** un personaggio, non quanto è forte.

| | |
|:--:|:--:|
| ![Gadget — Controller — Profile Radar: Offesa 5, Durabilità 7, Mobilità 7, Controllo 2, Supporto 1, Informazione 7](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/gadget-profile.svg) | ![Phase — Support — Profile Radar: Offesa 1, Durabilità 7, Mobilità 8, Controllo 7, Supporto 8, Informazione 5](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/phase-profile.svg) |
| **[[Gadget\|gadget]]** — Controller | **[[Phase\|phase]]** — Support |
| ![Riktor — Guardian — Profile Radar: Offesa 3, Durabilità 8, Mobilità 6, Controllo 9, Supporto 2, Informazione 5](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/riktor-profile.svg) | ![Wraith — Striker — Profile Radar: Offesa 4, Durabilità 7, Mobilità 9, Controllo 4, Supporto 1, Informazione 6](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/wraith-profile.svg) |
| **[[Riktor\|riktor]]** — Guardian | **[[Wraith\|wraith]]** — Striker |

Cosa misurano le sei dimensioni, e cosa **non** misurano ancora: [[come si legge un profilo|Profilo-tattico]].

## Come si combinano

Le abilità appartengono a un personaggio solo: non esistono mosse di coppia. Quello che sembra una
combo fra due eroi è quasi sempre una regola dell'ambiente — l'acqua, la spinta, una linea chiusa —
che entrambi possono usare, e che l'avversario può usare contro di voi.

📖 [[Sinergie e combinazioni|sinergie-e-combinazioni]] · [[Le fazioni|Fazioni]]

## In arrivo

Altri quattro personaggi sono già progettati per la **v0.2**. **Non sono giocabili**: non hanno un
kit eseguibile né statistiche competitive approvate, e le loro pagine sono marcate come future.

🔮 **Futuro** — [[Steel|steel]] · [[Aurora|aurora]] · [[Murdock|murdock]] · [[Kwang|kwang]]

## Vedi anche

- [[La tua prima partita|la-tua-prima-partita]]
- [[Sinergie e combinazioni|sinergie-e-combinazioni]]
- [[Come si legge un profilo|Profilo-tattico]]

---

## Per sviluppatori

**Schede dati.** Identità dati, statistiche complete, tag e stato di implementazione per abilità
vivono nelle schede tecniche, richiamate in fondo a ogni scheda giocatore, finché la migrazione non
è completa ([#757](https://github.com/DegrassiAaron/refactor-tactics-main/issues/757)).

**Basi visuali** (D-037): gli asset provengono dagli slot Paragon `Paragon.Gadget`, `Paragon.Phase`,
`Paragon.Riktor` e `Paragon.Wraith`. L'asset è la base visuale del prototipo, non l'identità del
personaggio.

**Indice completo dei 38 asset hero Paragon**: [[tabella owner e mappatura|paragon]]. I 30 slot non
selezionati restano nel clone come materiale di selezione — hanno Signature e dipendenze tecniche
definite, ma non una release, un kit o statistiche competitive approvate. Non fanno parte del
percorso del giocatore.

**Come leggere gli stati**:

- `IMPLEMENTED` / v0.1 — valori runtime e canonici dove presenti.
- `DATA_SPEC` / v0.2 — design numerico pianificato, non runtime v0.1.
- `SIGNATURE_DEFINED` / Candidate — solo identità meccanica e framework; kit e numeri restano `TBD`.

**Ownership dei kit** (D-029): le abilità sono organizzate per personaggio, non per combinazione di
eroi. Niente ability di coppia né rami condizionati a due eroi insieme.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CHAR-V01-ROSTER` · Release: `v0.1` · Roadmap: `E6.1, E6.2, E6.3, E6.4, E6.5, E6.6, E6.7`  
> Stato: **INTEGRATED** · Gate: `6/8`  
> Scenario: `Combat.BasicAttack`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-16** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CHAR-PRESENTATION` · Release: `v0.1` · Roadmap: `E21.1, E21.2, E21.3 · M8`  
> Stato: **IMPLEMENTING** · Gate: `1/7`  
> Scenario: `—`  
> Verificato il `2026-08-16` su `ee2dcbb3`

