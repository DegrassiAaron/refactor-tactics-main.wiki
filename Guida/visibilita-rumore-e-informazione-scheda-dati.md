# Visibilità, rumore e informazione — scheda dati

> **Tipo:** scheda tecnica, non normativa. Gemella di [[Visibilità, rumore e informazione|visibilita-rumore-e-informazione]].
> Quella pagina risponde a «cosa decido in partita»; questa risponde a «qual è il modello, e chi ne è owner».

> **Già giocabile?** Lo stato di sviluppo delle feature citate qui è [in fondo alla pagina](#stato-di-sviluppo).

> ⚠️ **Questa pagina non decide niente.** Ogni riga ha un owner nel repository del gioco. Se una frase
> qui contraddice l'owner, ha ragione l'owner e la contraddizione va in `docs/DOC_CONFLICT_MATRIX.md`.

## Chi possiede cosa

| Domanda | Owner |
|---|---|
| Conoscenza parziale, stati, rumore, perimetro della v0.1 | `docs/gameplay/brief-conoscenza-parziale.md` |
| Precisione del contatto acustico | `D-113` (2026-08-12) |
| Tre stati invece di cinque, il rumore non localizza | `D13` |
| L'ultimo contatto è memoria, non stato derivato | `D3` |
| Orientamento e arco frontale | `docs/decisions/adr-0005-orientamento.md` |
| Terreni, fumo, opacità | `docs/gameplay/spec-terreni-e8.md` |

## Il flusso, dall'evento al consumatore

![Team Knowledge e percezione — UML: perceiver e visione frontale, conoscenza di squadra, memoria dell'ultimo contatto, classificazione del bersaglio e confine di privacy](images/wiki/technical/58_team-knowledge-perception-uml.png)

> 📌 **Sostituisce la figura del 16 agosto**, che questa pagina teneva con due difetti di contenuto
> dichiarati: usava «Fog of War», un nome che il progetto ha deciso di non adottare, ed elencava sei
> livelli di conoscenza dove il brief ne adotta tre più una memoria. `VIS-16` · v1.0 · 23 agosto 2026
> · UE 5.8.1, `CURRENT RUNTIME`. **Entrambi i difetti sono chiusi**, e non per accordo con la pagina
> ma perché la figura legge il codice: `ERTAwareness` ha esattamente tre valori — `Hidden`,
> `Uncertain`, `Detected` — e `FogOfWar` non compare, né nella figura né in `Source/`.
>
> **Verificata riquadro per riquadro, e coincide anche sui numeri**: `CloseAwarenessRange = 2`,
> `ContactLifetimeTurns = 1` — cioè la persistenza a un turno che questa pagina dichiara qui sotto —
> visione frontale a 120° con LOS richiesta, consapevolezza ravvicinata a 360° entro due celle.
> Tutti i tipi nominati esistono: `FRTPerceiver` 9 file, `URTPerceptionLibrary` 5, `FRTTeamKnowledge`
> 8, `FRTLastKnownContact` 6, `URTTeamKnowledgeLibrary` 6, `URTAcousticPropagationLibrary` 5.

La catena della figura è quella vera, ed è la ragione per cui vale la pena averla:

```text
eventi di simulazione → percezione → conoscenza di squadra → view model sanitizzato → consumatori
```

I consumatori sono quattro — UI, targeting, bot, avvisi — e leggono **tutti la stessa fonte**. È la
proprietà che rende la privacy verificabile invece che promessa.

La figura aggiunge il passaggio che la vecchia lasciava implicito: l'incertezza **cambia il tipo di
bersaglio legale**, e lo fa con un enum suo, `ERTTargetKnowledge` — `Allowed` per un nemico rilevato,
`CellOnly` per un contatto incerto, `Rejected` per uno nascosto. Un'unità che non sai dov'è non è un
bersaglio con una penalità: non è un bersaglio, e l'azione usa il proprio fallback dichiarato.

> 🎯 **`Uncertain` non è «rilevato male».** Su un contatto incerto puoi bersagliare la **cella**
> dell'ultimo contatto, se l'azione lo consente, e non puoi agganciare l'unità. La distinzione è
> quella fra informazione storica e visione a raggi X, e la figura la scrive per esteso.

## Tre stati, più una memoria — e perché la distinzione conta

`Nascosto` · `ContattoIncerto` · `Rilevato` sono **derivati**: funzione pura dello stato corrente. Il
brief adotta tre stati invece dei cinque del documento sorgente.

`UltimoContatto` **no**, ed è l'eccezione dichiarata: è l'**unica cosa non deducibile dallo stato
corrente**. Per questo `D3` la fissa in un **campo per squadra nello snapshot**, con versione di formato
incrementata, esplicito e nel TurnLog — invece che in un componente a lato che potrebbe divergere dal
replay. Persistenza: **1 turno**.

Il confine fra i due è la cosa che si sfuma con l'uso, e ha un test che lo tiene fermo:
`Vision.PermutationInvariant`. Tutto ciò che non è quel campo resta funzione pura.

## Rumore

La propagazione usa il **grafo della mappa e costi interi**, non una sfera 3D attorno al personaggio. Un
muro non ferma il suono: lo attenua, e attenuandolo allarga l'incertezza invece di cancellarla.

> **`D13`** — il rumore produce `ContattoIncerto`, **mai** una cella esatta. La ragione è dichiarata: un
> rumore che localizza con precisione non è un canale informativo diverso, è solo un **secondo raggio di
> rilevamento**.

**Due ampiezze** — [D-113](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md),
2026-08-12, che porta il contatto acustico da una ampiezza a due:

| Ampiezza | Raggio | Scelta da |
|---|---|---|
| larga | `4` | margine sopra soglia **basso** |
| stretta | `2` | margine sopra soglia **alto** |

⚠️ A scegliere l'ampiezza è il **margine sopra la soglia d'udito**, **mai il tipo di evento**.
Riconoscere il tipo di un rumore è il *Livello 5* del documento sorgente e richiede un personaggio
specializzato: è fuori dalla v0.1, e confondere le due cose reintrodurrebbe dalla finestra i cinque
livelli che `D13` ha tolto dalla porta.

Il raggio si misura in **costo di propagazione**, non in linea d'aria. L'attacco è l'unica eccezione:
rivela almeno la **direzione**. Area e direzione sono **due assi separati**: due eventi con la stessa
ampiezza di incertezza possono avere direzioni diverse.

### Il rumore nasce da fatti risolti, mai da intenzioni

> 🟡 Da un consolidamento vault del 2026-08-20, archiviato in
> `refactor-tactics-main.vault/docs/_consumati/`.

Chi produce l'evento sonoro deve leggere ciò che la simulazione ha **davvero prodotto** — non il piano
dichiarato, non i waypoint, non la destinazione futura, non l'anteprima.

La conseguenza si vede nel caso in cui il percorso si interrompe:

```text
pianificato   A → B → C → D
risolto       A → B → C, poi fermata

rumore in B   sì
rumore in C   sì
rumore in D   NO
```

Una cella mai raggiunta non fa rumore. Vale già oggi che il gioco è offline, e serve a preparare la
privacy della rete invece di doverla aggiungere dopo.

> Per un futuro **trasferimento** la grammatica cambia di conseguenza: un rumore alla partenza e uno
> all'arrivo, **mai** un percorso fittizio nel mezzo.

### Il contatto acustico non è l'ultimo contatto noto

Sono due tipi diversi, e vanno tenuti separati:

| | Che cos'è | Che cosa porta |
|---|---|---|
| **ultimo contatto noto** | memoria **visiva**, basata sull'identità | id stabile dell'unità, cella, turno |
| **contatto acustico** | memoria **sonora**, senza identità | consapevolezza incerta, area plausibile, direzione facoltativa |

Il rumore di base non identifica nessuno, quindi non può usare una struttura costruita attorno a un
identificativo. Nel record avversario non entrano mai l'unità sorgente, la cella esatta d'origine,
l'abilità o il bersaglio.

**La memoria acustica non insegue.** Dopo il suono la sorgente può spostarsi, e il contatto **resta
dov'era**: registra che qualcosa è successo lì, non chi lo ha fatto né dove sia adesso.

> ⚠️ La memoria visiva dura **1 turno**. Non è detto che quella acustica debba durare altrettanto: se
> serve un valore diverso è un dato di bilanciamento nuovo, con un proprietario e una decisione — non
> un'eredità automatica.

### Un record vuoto è già informazione

Se una squadra non ha sentito niente, non riceve un record **redatto o vuoto**: non riceve nulla.
L'esistenza stessa del record direbbe *è successo qualcosa che non puoi sapere*.

Il filtro va applicato **quando il dato viene costruito**, non dopo aver già spedito i campi vietati.

E il registro del turno resta **uno solo**: canonico e indipendente dall'osservatore. Non esiste un
registro per squadra; la privacy vive nella **vista**. La proprietà che lo verifica è precisa — stesso
hash canonico, e intanto una squadra vede un contatto e l'altra zero.

## Il perimetro della v0.1, dichiarato

**Dentro:** soglia d'udito per eroe · contatto incerto ad area con due ampiezze (`4` / `2`, scelte dal
margine sopra soglia) · l'attacco rivela almeno la direzione · **TurnLog filtrato**.

**Fuori:** tunnel · i cinque livelli di precisione · identificazione della sorgente · abilità sonore
(`Sonar Pulse`, `Resonance …`).

Il brief è **vincolante** — lo è diventato quando i suoi CP sono entrati in `roadmap-v0.1.md`, e
`CP 13.1–13.5` ci sono. Allargare il perimetro senza toccarlo lascerebbe il documento a dire una cosa e
il codice a farne un'altra.

## Privacy, bot e HUD leggono la stessa conoscenza

La privacy è quella dell'**invariante #6**: il TurnLog è filtrato, e l'informazione non nota a una
squadra non le arriva. Non è una regola di UI — è la stessa fonte che alimenta tre consumatori:

| Consumatore | Vincolo | Verifica |
|---|---|---|
| Bot | `URTHexBotLibrary` pianifica sulla conoscenza della **propria** squadra; nessuna mossa che presupponga informazioni non note | `Bot.PlansOnPartialKnowledge` · `Bot.DoesNotTargetUnknown` |
| HUD | mostra il marker d'ultimo contatto, e i tre livelli **confermato / previsto / incerto** | `PIE-V01-VISION` |
| Targeting | usa la conoscenza di squadra, non quella dell'unità che spara | `Spec.Perception.CannotShootWhatYouCannotSee` |

Un bot che pianificasse sulla conoscenza globale non sarebbe «più forte»: sarebbe un bot che gioca a un
gioco diverso, e i suoi risultati non varrebbero come evidenza di balance.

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
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-113`, `D3`, `D13`
- `docs/decisions/adr-0005-orientamento.md`
- `docs/gameplay/spec-terreni-e8.md`
