# Visibilità, rumore e informazione

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## Perché l'informazione conta

RefactorTactics non vuole che il giocatore conosca automaticamente tutto ciò che l'avversario sta facendo. La posizione, il facing, la linea di vista e il rumore devono creare **informazione parziale**, non caos casuale.

![Facing, line of sight, cover e percezione: i quattro sistemi che definiscono l'informazione disponibile](images/wiki/core/07_facing-los-cover-percezione.png)

## Tre livelli di conoscenza

Il modello ridotto della v0.1 usa:

- **Nascosto:** la squadra non ha contatto utile;
- **Contatto Incerto:** sa che qualcosa è presente, ma non ha un bersaglio pienamente affidabile;
- **Rilevato:** il bersaglio è noto alla squadra;
- **Ultimo Contatto:** memoria temporanea dell'ultima posizione conosciuta.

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
- **Non sai chi è stato.** Un contatto acustico non porta un'identità: resta *qualcuno*, non *Vektor*.
- **Non ti dà una cella.** Nemmeno con l'area stretta: se vuoi la posizione esatta devi **vederlo**.

Un attacco fa eccezione su un punto solo: rivela almeno la **direzione** da cui è arrivato.

## Fumo

Il fumo limita il contatto/targeting a corto raggio: la regola attuale usa un cap di **2 celle** attraverso il fumo.

## Stato reale nella v0.1

Questa pagina descrive il **modello deciso**, non un sistema già completamente giocabile. LOS esiste; conoscenza parziale, facing percettivo e rumore sono ancora nella catena di implementazione E16 → E13 → E14.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-PERCEPTION-TEAM-KNOWLEDGE -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-PERCEPTION-TEAM-KNOWLEDGE` · Release: `v0.1` · Roadmap: `E13.1`  
> Stato: **TESTABLE** · Gate: `5/9`  
> Scenario: `Spec.Perception.CannotShootWhatYouCannotSee`  
> Modello deciso per la v0.1 e **implementato** con CP 13.2: la conoscenza di squadra decide chi si puo' bersagliare. La coppia di scenari e' la specifica eseguibile del gate.  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-PERCEPTION-TEAM-KNOWLEDGE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-PERCEPTION-VISION -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-PERCEPTION-VISION` · Release: `v0.1` · Roadmap: `E13.1, E13.2`  
> Stato: **IMPLEMENTING** · Gate: `3/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-PERCEPTION-VISION -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-PERCEPTION-NOISE -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-PERCEPTION-NOISE` · Release: `v0.1` · Roadmap: `E13.3, E13.4`  
> Stato: **SPECIFIED** · Gate: `3/9`  
> Scenario: `Spec.Perception.HeardNotSeen`  
> Verificato il `2026-08-12` su `9a92375`

<!-- RT_FEATURE_STATUS:END RT-FEAT-PERCEPTION-NOISE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-PERCEPTION-MEMORY -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-PERCEPTION-MEMORY` · Release: `v0.1` · Roadmap: `E13.2`  
> Stato: **TESTABLE** · Gate: `4/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-PERCEPTION-MEMORY -->

## Fonti normative

- `docs/gameplay/brief-conoscenza-parziale.md`
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-113` (precisione del contatto acustico)
- `docs/decisions/adr-0005-orientamento.md`
- `docs/gameplay/spec-terreni-e8.md`
