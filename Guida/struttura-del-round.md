# Struttura del round

> 🛠️ **Pagina Developer Zone.** Descrive la sequenza del round con i suoi confini interni —
> segmenti, decision boundary, differenza fra phase boundary e finestra di decisione.
>
> **Se stai imparando a giocare, la pagina è un'altra**: [[Il turno simultaneo|il-turno-simultaneo]]
> spiega le stesse fasi dal lato di chi deve deciderci sopra, senza i confini interni.
>
> Questa resta perché il dettaglio serve, ed è raggiunta da
> [[Planning e coordinazione|planning-e-coordinazione]] e
> [[TurnLog e determinismo|turnlog-e-determinismo]].

> **Tipo:** pagina tecnica, non normativa. È la **gemella** di
> [[Il turno simultaneo|il-turno-simultaneo]]: quella risponde a «cosa decido in partita», questa a
> «dov'è esattamente il confine». Vale la stessa convenzione delle schede dati, sotto un nome più
> vecchio — vedi le coppie `*-scheda-dati`.

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## Sequenza completa

```text
PLANNING
   ↓
READY / COMMIT
   ↓
PREP
   ↓
DASH
   ↓
BLAST
   ↓
MOVE
   ↓
CLEANUP
```

![Anatomia di un turno: Pianificazione 30 s, Prep, Dash, Blast, Move, Cleanup con il contenuto di ogni fase](images/wiki/core/02_anatomia-turno.png)

## Planning

È la fase delle decisioni. Il giocatore prepara intenzioni e fallback senza conoscere il planning nemico.

## Ready / Commit

`Ready` segnala che il piano è completo. Il **Commit** lo rende definitivo per il round.

## Prep

Qui risolvono gli effetti che devono essere preparati prima della parte offensiva: stance, setup e altre azioni definite come preparazione.

## Dash

Qui risolvono gli spostamenti speciali che devono avvenire prima degli attacchi: Dash, Charge, Leap, Blink e Reposition quando previsti dal kit.

La conseguenza è enorme: un'unità può cambiare posizione **prima** di un attacco del Blast.

## Blast

È la fase principale di attacchi, abilità offensive, controllo e molte interazioni.

## Move

Il normale movimento di percorso risolve qui, **dopo** il Blast. È una delle regole più importanti del gioco.

## Cleanup

Chiude il round e prepara il successivo: durata degli status, danni o effetti di Cleanup, KO, cooldown e stato degli obiettivi vengono aggiornati secondo le rispettive regole.

## Segmenti e decision boundary

Una macro-fase può essere divisa in più **segmenti** quando una regola apre un `decision boundary`, per esempio una Fast Reaction.

Il modello è:

```text
snapshot → risoluzione del segmento → eventuale decision boundary
snapshot → segmento successivo → ...
```

Il boundary non è una nuova fase e non trasforma la Resolution in un secondo Planning.

## Phase boundary vs decision boundary

- **Phase boundary:** passaggio automatico fra macro-fasi; nessun input.
- **Decision boundary:** punto previsto dalle regole in cui può essere richiesta una scelta limitata.

## La grammatica dei boundary interni

> 🟡 **Proposta, non ratificata.** Questa sezione consolida il handoff *Resolution Timing Grammar,
> Predictive Fire e Anti-Dash* del corpus vault, archiviato in
> `refactor-tactics-main.vault/docs/_consumati/`. Non ha un owner doc nel repository, e i nomi qui
> sotto **non** sono obbligati a esistere come Gameplay Tag o enum pubblici alla prima
> implementazione: descrivono la grammatica logica.

Il problema che la grammatica risolve non è il targeting — è **quando** un'azione si risolve. Chi
vuole sparare a un nemico *prima che scatti*, oppure nella cella dove *finirà*, sta chiedendo un
momento diverso, non una mira diversa.

La risposta di design è una sola frase, ed evita di costruire un sistema separato per l'anti-Dash, uno
per il tiro predittivo, uno per l'intercettazione e uno per l'Overwatch:

> **La timeline è stabile; le azioni dichiarano quando possono risolversi e quale evento le attiva.**

`Blast` resta il timing **standard** dell'attacco. Smette di essere l'unico momento offensivo possibile.

```text
PREP     Prep.Start   · Prep.Resolve  · Prep.End
DASH     Dash.Start   · Dash.Step[N]  · Dash.End
BLAST    Blast.Start  · Blast.Impact  · Blast.End
MOVE     Move.Start   · Move.Step[N]  · Move.End
CLEANUP  Cleanup.Start· Cleanup.Resolve · Cleanup.End
```

### `Dash.Start`, e perché ha una definizione tutta sua

È il confine che rende esprimibile *«ti sparo prima che scatti»*, quindi va definito con precisione:

> Il Dash **è arrivato** alla propria fase, **è stato rivalidato** ed è pronto a produrre il primo
> spostamento — ma **nessun** `Dash.Step` è ancora avvenuto.

```text
intent di Dash presente → fase DASH → rivalidazione → Dash.Start
  → azioni condizionali e reazioni valide → applicazione effetti
  → rivalidazione del Dash → Dash.Step[0]
```

### Intenzione ≠ evento

È la regola che tiene insieme privacy e determinismo, e va letta due volte:

```text
PLANNED INTENT   ≠   RESOLUTION EVENT
```

Un'azione condizionale **non** può chiedere *«il nemico ha pianificato un Dash?»*. Reagisce a
`Dash.Start(bersaglio)`, cioè a un fatto avvenuto nella simulazione.

La differenza si vede in un caso solo, e basta: un nemico aveva pianificato un Dash, ma prima della
fase perde la possibilità di eseguirlo. Il Dash viene invalidato, `Dash.Start` **non viene emesso**,
e l'attacco anti-Dash non parte — con un reason code proprio, non con un silenzio.

Leggere l'intenzione avrebbe prodotto il risultato opposto e avrebbe fatto trapelare il piano
avversario nello stesso gesto.

### Le quattro famiglie di esecuzione

Non sono quattro sistemi: sono quattro risposte alla domanda *quando decide il giocatore*.

| Famiglia | Quando si decide | Esempio | Se il trigger non arriva |
|---|---|---|---|
| **Standard Action** | tutto in Planning, timing fisso | tiro base a `Blast.Impact` | non si pone |
| **Conditional Planned Action** | tutto in Planning, timing legato a un evento | intercettazione a `Dash.Start` | l'azione è **persa** |
| **Prepared Reaction** | preparazione in Planning, **scelta dal vivo** | Overwatch, `FIRE`/`HOLD` | l'occasione non nasce |
| **Fast Action** | scelta rapida come **continuazione di una propria azione** | l'abilità risolve → `DASH SINISTRA` / `DASH DESTRA` | — |

> **`Conditional` e `Reaction` non sono la stessa cosa**, anche quando ascoltano lo stesso evento. Nel
> primo caso hai deciso **prima**; nel secondo decidi **dopo** che l'evento è accaduto. Due personaggi
> possono agganciarsi entrambi a `Dash.Start` e vivere due giochi diversi.
>
> **`Fast Action` non è una reazione**: non risponde a un evento avversario. Può condividere
> l'infrastruttura della finestra di decisione, e deve restare distinta nella semantica.

### Il timing non decide l'effetto

Separazione rigida, e l'errore che previene è concreto:

```text
Intercept Shot        timing Dash.Start   effetto: danno 20              → il Dash continua
Suppressive Intercept timing Dash.Start   effetto: danno 10 + interruzione → il Dash è annullato
Crippling Shot        timing Dash.Start   effetto: danno 15 + riduzione budget
```

**L'interruzione non si deduce mai dal fatto di essere stati colpiti.** Se un'azione deve fermare uno
scatto, lo dichiara come effetto.

### Tirare dove il bersaglio *finirà*

Non serve una macro-fase nuova: serve un impatto agganciato a `Move.End`.

```text
Predictive Shot   bersaglio: cella H6   boundary: Move.End

nemico G5 → H6   →  la cella è occupata   →  colpito
nemico G5 → G6   →  la cella è vuota      →  PredictionWhiffed
```

Il colpo a vuoto nasce da una lettura tattica sbagliata, non da un tiro di dado.

### Il rischio della previsione deve restare reale

Baseline consigliata: **se la condizione non si verifica, l'azione offensiva è persa** e lo slot
principale è stato speso comunque.

Serve a impedire che l'anti-Dash diventi un attacco base con un bonus: se sbagliare non costasse
niente, dichiararlo sarebbe sempre la scelta giusta e smetterebbe di essere una lettura
dell'avversario. Rimborsi parziali, conversione in tiro debole o compensazioni dopo più previsioni
fallite sono varianti possibili — **dopo** il playtest, non nel comportamento di base.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CORE-TURN` · Release: `v0.1` · Roadmap: `E2.2, E2.1`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Core.PhaseOrder`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/gameplay/spec-sequenza-turno.md`
- `docs/decisions/adr-0004-finestre-di-reazione.md`
