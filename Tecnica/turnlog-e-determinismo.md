# TurnLog e determinismo

> **Stato nel gioco:** implementato e verificato — hash, serializzazione versionata e confronto fra tracce
> **Tipo:** pagina tecnica orientata al giocatore curioso, non normativa

![TurnLog e determinismo: intenti accettati, eventi risolti, stato finale e gli usi del log](images/wiki/core/10_turnlog-determinismo.png)

## Il TurnLog è la verità del turno

Ogni turno produce un registro di ciò che è successo. Non è un log di debug scritto a lato: è **la fonte** da
cui il gioco ricostruisce il turno.

Contiene tre cose:

- **intenti accettati** — cosa ha pianificato ciascuna unità;
- **eventi risolti** — movimenti, attacchi, danni, stati, reazioni, in ordine;
- **stato finale** — il risultato del turno.

Le voci hanno un ordine totale e un hash **indipendente dalle permutazioni**: due esecuzioni che producono gli
stessi eventi danno lo stesso hash anche se il container interno li ha visitati in ordine diverso. È il modo
per accorgersi di una divergenza vera senza inseguire falsi allarmi.

## Che cosa significa deterministico

> Stesso snapshot + stesso seed + stesse regole = stesso log e stesso stato finale.

Da qui discende una regola che vale in tutto il progetto: **la presentazione non decide niente**. Animazioni,
VFX e rallentamenti raccontano un esito già calcolato; se cambiassero il risultato, il replay non
combacerebbe più.

Per questo il tempo reale non entra nella logica: una finestra di reazione ha un esito che dipende dalla
risposta, non da quanti millisecondi sono passati.

## Le tre modalità di esecuzione

![Modalità di test Visual, Fast e Headless, e il contenuto del log deterministico](images/wiki/technical/16_test-modes-log.png)

| Modo | Cosa fa |
|---|---|
| **Visual** | playback osservabile, con la presentazione completa |
| **Fast** | mondo reale senza attese di presentazione |
| **Headless** | nessun rendering, eseguibile da riga di comando |

I tre modi devono produrre **lo stesso esito logico**, e questa equivalenza è essa stessa un test: se un modo
divergesse, vorrebbe dire che la presentazione sta decidendo qualcosa.

> La figura ha la prima colonna tagliata nel ritaglio d'origine; la tabella qui sopra è la versione completa.

## A cosa serve

- **Replay** — rieseguire un turno o una partita e ottenere lo stesso risultato.
- **Test automatici** — uno scenario che fallisce dice *che* qualcosa non va; il log dice *dove*.
- **Debug** — ogni fallimento riporta turno, fase, micro-step, unità, cella e codice di motivo.
- **Audit** — capire perché un'azione ha prodotto un certo esito, senza congetture.

Il file serializzato porta con sé la versione del formato e la topologia della mappa, e il confronto fra due
tracce guarda **il contesto prima del contenuto**: un formato diverso non viene scambiato per una divergenza
di gioco.

## Cosa deve ricordare il giocatore

> **Se due partite partono uguali e ricevono gli stessi input, finiscono uguali.** Non c'è margine nascosto e
> non c'è nulla che dipenda dalla velocità del tuo computer.

## Collegamenti

- [[Struttura del round|struttura-del-round]]
- [[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]]

## Fonti normative

- `docs/technical/architettura-codice.md`
- `docs/technical/test-automatico-unreal.md`
- `docs/technical/h6-hex-sim-spec.md`
