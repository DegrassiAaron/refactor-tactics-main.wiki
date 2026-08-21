# Profilo tattico

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

Ogni personaggio di RefactorTactics si legge lungo **sei dimensioni**. Non sono statistiche del gioco:
sono il vocabolario con cui confrontare due eroi senza mettere a confronto numeri che parlano lingue
diverse.

Dire «Riktor ha 120 punti vita e Wraith ne ha 100» è vero e dice poco. Dire «Riktor è forte in
Durabilità e debole in Mobilità, Wraith il contrario» descrive due modi di giocare.

## Le sei dimensioni

| Dimensione | Risponde a |
|---|---|
| **Offesa** | Quanta pressione mette? Riesce a chiudere un bersaglio ferito? |
| **Durabilità** | Quanto regge quando il focus è su di lui? |
| **Mobilità** | Quanto è libero di scegliere dove stare? Sa entrare e uscire da uno scontro? |
| **Controllo** | Quanto condiziona *dove* gli altri possono stare e passare? |
| **Supporto** | Quanto migliora la squadra invece di sé stesso? |
| **Informazione** | Quanto vede, quanto si fa vedere, quanto sa nascondersi? |

L'ordine è sempre questo. Cambiare l'ordine dei raggi cambia la forma del grafico a parità di valori,
e due profili disegnati con ordini diversi non si possono confrontare.

## Come si legge una forma

Un profilo si valuta a colpo d'occhio: **la forma conta più dei singoli numeri**.

- Una figura molto sbilanciata verso un lato è un personaggio **specializzato**: fa una cosa meglio
  di chiunque e paga altrove.
- Una figura ampia e regolare non è «un personaggio forte»: è un personaggio senza identità, e in
  RefactorTactics è un difetto di design, non un obiettivo.
- Un picco isolato è di solito la **meccanica firma** dell'eroe, quella che dà il senso a tutto il
  resto del kit.

I punteggi vanno da 1 a 10, dove 5–6 è la media del roster e un 10 segnala un tratto che *definisce*
il personaggio, non un semplice «molto forte».

## Dove finiscono le altre meccaniche

Le sei dimensioni assorbono i sistemi del gioco invece di moltiplicarsi:

- **Overwatch e reazioni** → Controllo, Informazione, Supporto o Offesa, secondo cosa fa la reazione;
- **Rumore e percezione** → Informazione;
- **Stealth** → Informazione, e Mobilità quando serve a spostarsi non visti;
- **Coperture e ambiente** → Controllo, Durabilità o Supporto, secondo l'effetto.

Non esiste un raggio per ogni sistema. Sei dimensioni si leggono, dodici no.

## ⚠️ I valori non sono ancora pubblicati

Questa pagina descrive **come** si legge un profilo. I punteggi dei personaggi del roster
([[Gadget|gadget]], [[Phase|phase]], [[Riktor|riktor]], [[Wraith|wraith]]) **non sono ancora definiti**, e
finché non lo saranno non compariranno qui.

È una scelta: un grafico con dei buchi non si distingue da un grafico che dichiara delle debolezze, e
pubblicare quattro profili inventati per riempire la pagina insegnerebbe cose false su come si gioca.

Quando i valori arriveranno, arriveranno con il ragionamento che li ha prodotti.

## Profilo e build

Un giorno lo stesso personaggio avrà più profili: uno **base** e uno per ogni variante o build
scelta. L'obiettivo è mostrare che una build **cambia la forma** — sposta il personaggio verso uno
stile diverso — invece di renderlo semplicemente più forte su tutta la linea.

Vedi anche: [[Personaggi|Personaggi]] · [[Sinergie e combinazioni|sinergie-e-combinazioni]]

## I quattro profili della v0.1

| | |
|:--:|:--:|
| ![Gadget — Controller — Profile Radar: Offesa 5, Durabilità 7, Mobilità 7, Controllo 2, Supporto 1, Informazione 7](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/gadget-profile.svg) | ![Phase — Support — Profile Radar: Offesa 1, Durabilità 7, Mobilità 8, Controllo 7, Supporto 8, Informazione 5](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/phase-profile.svg) |
| **Gadget** — Controller | **Phase** — Support |
| ![Riktor — Guardian — Profile Radar: Offesa 3, Durabilità 8, Mobilità 6, Controllo 9, Supporto 2, Informazione 5](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/riktor-profile.svg) | ![Wraith — Striker — Profile Radar: Offesa 4, Durabilità 7, Mobilità 9, Controllo 4, Supporto 1, Informazione 6](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/wraith-profile.svg) |
| **Riktor** — Guardian | **Wraith** — Striker |

| Eroe | Offesa | Durabilità | Mobilità | Controllo | Supporto | Informazione |
|---|---:|---:|---:|---:|---:|---:|
| Gadget | 5 | 7 | 7 | 2 | 1 | **7** |
| Wraith | 4 | 7 | **9** | 4 | 1 | 6 |
| Riktor | 3 | **8** | 6 | **9** | 2 | 5 |
| Phase | 1 | 7 | 8 | 7 | **8** | 5 |

### Da dove vengono questi numeri

**Non sono scritti da nessuna parte: si calcolano.** Una rubrica legge il catalogo eroi e quello delle
azioni, applica formule identiche per tutti e produce i rating a ogni generazione. Cambiare la salute di
un eroe cambia il suo radar da solo, e un gate impedisce che i due si separino.

Ne segue che **questi valori non si correggono a mano**: si corregge il catalogo, o la formula.

> ⚠️ **Informazione misura solo quanto lontano vede.** Stealth, rilevamento e rumore non entrano ancora:
> l'unico ingrediente per eroe è la Vista. Si arricchirà derivando il rumore dal kit — quali azioni un
> eroe possiede e quanto rumore fanno — non ripescando fogli di calcolo.

> ⚠️ **I profili descrivono il kit base**, senza varianti né equipaggiamento: il radar racconta il
> **personaggio**, non una build. È ciò che rende due eroi confrontabili.

## La vista di bilanciamento

Cinque assi invece di sei, rivolti al tuning e non alla lettura: `offense` si scompone in **Precisione**
e **Potenza**, e mobilità e informazione non compaiono.

| | |
|:--:|:--:|
| ![Gadget — Controller — Balance Radar: Precisione 7, Potenza 6, Controllo 2, Supporto 1, Durabilità 7](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/gadget-balance.svg) | ![Phase — Support — Balance Radar: Precisione 4, Potenza 2, Controllo 7, Supporto 8, Durabilità 7](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/phase-balance.svg) |
| **Gadget** | **Phase** |
| ![Riktor — Guardian — Balance Radar: Precisione 10, Potenza 3, Controllo 9, Supporto 2, Durabilità 8](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/riktor-balance.svg) | ![Wraith — Striker — Balance Radar: Precisione 8, Potenza 4, Controllo 4, Supporto 1, Durabilità 7](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/wraith-balance.svg) |
| **Riktor** | **Wraith** |

I tre assi che le due viste condividono — Controllo, Supporto, Durabilità — sono **lo stesso calcolo**,
non due derivazioni parallele: sarebbe il modo per farle divergere sullo stesso eroe.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-12** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CHAR-RADAR-RATINGS-V01` · Release: `v0.4` · Roadmap: `E37`  
> Stato: **DONE** · Gate: `4/4`  
> Scenario: `—`  
> Verificato il `2026-08-12` su `78453953`



> ⛔ **Fotografia ferma al 2026-08-12** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-WIKI-CHART-GENERATOR` · Release: `v0.4` · Roadmap: `E37`  
> Stato: **DONE** · Gate: `4/4`  
> Scenario: `—`  
> Verificato il `2026-08-12` su `78453953`



> ⛔ **Fotografia ferma al 2026-08-12** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CHAR-RADAR-MODEL` · Release: `v0.4` · Roadmap: `E37`  
> Stato: **DONE** · Gate: `4/4`  
> Scenario: `—`  
> Verificato il `2026-08-12` su `78453953`

