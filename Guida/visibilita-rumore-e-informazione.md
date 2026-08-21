# Visibilità, rumore e informazione

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## Perché l'informazione conta

RefactorTactics non vuole che il giocatore conosca automaticamente tutto ciò che l'avversario sta facendo. La posizione, il facing, la linea di vista e il rumore devono creare **informazione parziale**, non caos casuale.

![Facing, line of sight, cover e percezione: i quattro sistemi che definiscono l'informazione disponibile](images/wiki/core/07_facing-los-cover-percezione.png)

## In breve

Non sai tutto di ciò che fa l'avversario, e non è casualità: posizione, facing, linea di vista e
rumore producono **informazione parziale**. Quello che sa la tua squadra vale per tutti — un alleato
che vede un bersaglio lo rende bersagliabile anche per te, anche se tu non lo vedi.

Il rumore è il secondo canale, e non sostituisce la vista: ti dà un'**area**, mai una cella. Per
sapere dove qualcuno è esattamente, devi vederlo.

## Tre livelli di conoscenza

Il modello ridotto della v0.1 usa tre stati:

- **Nascosto:** la squadra non ha contatto utile;
- **Contatto Incerto:** sa che qualcosa è presente, ma non ha un bersaglio pienamente affidabile;
- **Rilevato:** il bersaglio è noto alla squadra.

A questi si aggiunge l'**Ultimo Contatto**, che non è un quarto stato ma la **memoria** dell'ultima
posizione conosciuta, e dura **un turno**. È l'unica cosa che il gioco ricorda per te: tutto il resto
si ricava dalla situazione presente.

L'identificazione completa e sistemi di stealth più profondi restano fuori dallo slice iniziale.

## Vista

La LOS geometrica e il raggio di vista sono concetti separati. La direzione consolidata aggiunge anche il **facing**:

- piena percezione nell'arco frontale fino al valore di Vista;
- consapevolezza a 360° entro **2 celle**.

## Conoscenza di squadra

Il targeting usa la conoscenza **della squadra**, non soltanto quella dell'unità che spara. Un alleato può quindi fare da osservatore per un altro personaggio.

## Rumore

Il rumore è il secondo canale di percezione. Non rivela la posizione esatta: produce un **Contatto Incerto**, cioè un'**area** da cui il suono *può* essere venuto.

La propagazione usa il grafo della mappa e costi interi, non una sfera 3D attorno al personaggio. Un muro non ferma il suono: lo **attenua**, e attenuandolo allarga la tua incertezza invece di cancellarla.

### Quanto è precisa l'informazione

Dipende da **quanto forte l'hai sentito**, e da nient'altro:

| Quello che senti | Quello che ottieni |
|---|---|
| Un rumore appena sopra la tua soglia d'udito | Un'area **larga** — raggio 4 |
| Un rumore che la supera nettamente | Un'area **stretta** — raggio 2 |
| Un rumore sotto la soglia | Niente: per te non è successo |

Il raggio si misura in **costo di propagazione**, non in linea d'aria: dietro un muro la stessa area copre meno terreno reale, perché il suono ha pagato per arrivarti.

### Quello che il rumore *non* ti dice

- **Non sai di che tipo è.** Passi, un colpo, una porta forzata: al livello base suonano uguali. Distinguerli è un grado di percezione superiore, che nella v0.1 nessun personaggio possiede.
- **Non sai chi è stato.** Un contatto acustico non porta un'identità: resta *qualcuno*, non *Wraith*.
- **Non ti dà una cella.** Nemmeno con l'area stretta: se vuoi la posizione esatta devi **vederlo**.

Un attacco fa eccezione su un punto solo: rivela almeno la **direzione** da cui è arrivato.

## Fumo

Il fumo limita il contatto/targeting a corto raggio: la regola attuale usa un cap di **2 celle** attraverso il fumo.

## Esempio

Lo scenario `Spec.Perception.CannotShootWhatYouCannotSee` mette alla prova la regola più importante
della pagina: **il bersaglio lo decide la squadra, non l'unità che spara.**

Il tuo tiratore è dietro un angolo e non vede niente. Un compagno, dall'altro lato della piazza, ha il
nemico nell'arco frontale: il bersaglio è `Rilevato` per la squadra, e il tiratore può prenderlo di
mira senza essersi mai esposto. Toglietelo di mezzo — o fategli girare la testa — e il bersaglio torna
a essere non ingaggiabile, anche se non si è spostato di una cella.

È la ragione per cui conviene avere qualcuno che guarda invece di due che sparano.

## Cosa deve ricordare il giocatore

- **Chi vede non deve essere chi spara.** Un alleato in posizione vale come mirino: spostare gli occhi
  è spesso più utile che spostare il fuoco.
- **Il rumore non ti dà una cella.** Ti dà un'area, e quanto è stretta dipende da **quanto forte** l'hai
  sentito — non da cosa era. Se ti serve la posizione, ti serve la vista.
- **Ti ricordi una cosa sola, e per un turno.** Passato quello, l'ultimo contatto svanisce: se stai
  pianificando su una posizione vecchia, stai pianificando su niente.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-PERCEPTION-TEAM-KNOWLEDGE` · Release: `v0.1` · Roadmap: `E13.1`  
> Stato: **TESTABLE** · Gate: `5/9`  
> Scenario: `Spec.Perception.CannotShootWhatYouCannotSee`  
> Modello deciso per la v0.1 e **implementato** con CP 13.2: la conoscenza di squadra decide chi si puo' bersagliare. La coppia di scenari e' la specifica eseguibile del gate.  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-PERCEPTION-VISION` · Release: `v0.1` · Roadmap: `E13.1, E13.2`  
> Stato: **IMPLEMENTING** · Gate: `3/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-12** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-PERCEPTION-NOISE` · Release: `v0.1` · Roadmap: `E13.3, E13.4`  
> Stato: **SPECIFIED** · Gate: `3/9`  
> Scenario: `Spec.Perception.HeardNotSeen`  
> Verificato il `2026-08-12` su `9a92375`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-PERCEPTION-MEMORY` · Release: `v0.1` · Roadmap: `E13.2`  
> Stato: **TESTABLE** · Gate: `4/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/gameplay/brief-conoscenza-parziale.md`
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-113` (precisione del contatto acustico)
- `docs/decisions/adr-0005-orientamento.md`
- `docs/gameplay/spec-terreni-e8.md`

---

## Per sviluppatori

Dove vive la conoscenza nello snapshot, come si propaga il rumore sul grafo, cosa il TurnLog filtra e
che cosa resta esplicitamente fuori dalla v0.1: la scheda tecnica è
[[Visibilità e rumore (scheda dati)|visibilita-rumore-e-informazione-scheda-dati]], ed è un documento
**separato per scelta**. Questa pagina risponde a «cosa decido in partita»; quella risponde a «qual è
il modello, e chi ne è owner».
