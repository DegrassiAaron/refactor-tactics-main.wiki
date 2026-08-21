# Porte

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).


> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-STRUCTURE-READABILITY` · Release: `v0.1` · Roadmap: `E23.5`  
> Stato: **DESIGNED** · Gate: `0/7`  
> Scenario: `—`  
> La pagina descrive che cosa fa una porta; le etichette tattiche e il legame con chi la comanda non esistono ancora.  
> Verificato il `—` su `—`


## In breve

Una porta è una barriera su un **bordo tra due celle adiacenti**. Non è una cella e non è un ponte.

Questa distinzione è importante: una porta **toglie** un passaggio planare che normalmente esisterebbe.

## Stati

| Stato | Effetto |
|---|---|
| **Open** | si passa e si vede attraverso |
| **Closed** | blocca passaggio e vista; può essere riaperta |
| **Locked** | come Closed, ma non si apre con una normale mutazione |
| **Destroyed** | aperta definitivamente; stato terminale |

## Porta singola e portone largo

Un portone largo può essere composto da più bordi con lo stesso `DoorId`. Tutti i bordi del gruppo cambiano stato come **un singolo evento**.

Questo permette porte larghe o anche varchi non perfettamente rettilinei senza introdurre una regola speciale.

## Una porta chiusa durante il round

Le modifiche topologiche raccolte nel Blast vengono applicate prima del Move. Quindi una porta può essere aperta quando pianifichi il percorso e risultare chiusa quando il Move prova davvero ad attraversarla.

In quel caso il personaggio **non attraversa un path fantasma**: il percorso viene troncato e l'unità si ferma nell'ultima cella ancora valida.

Il reason code previsto è `BlockedByTopology`.

## Porta e muro sullo stesso bordo

La regola è restrittiva: se sul bordo esistono sia una porta aperta sia una High Cover/muro, il bordo resta bloccato. Aprire una porta non crea un buco dentro un muro pieno.

## Stato reale per il giocatore

Il sistema runtime è presente e testato. La normale azione giocatore che attiva porte adiacenti appartiene però a **E10.1**: finché quella parte non è completata, non bisogna presentare tutte le porte come interattive in una build giocabile.

## Cosa deve ricordare il giocatore

> Una porta cambia **il grafo**, non soltanto la grafica della mappa.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-INTERACTIVE-EDGES` · Release: `v0.1` · Roadmap: `E9.3`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Visual.Map.ClosedDoor`  
> Dato, regole di blocco e mutazione del bordo sono implementati e testati; l'**interazione del giocatore** (`Action.Interact`) arriva con E10.  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/gameplay/spec-porte-cp93.md`
- `docs/roadmap/roadmap-v0.1.md` §E10
