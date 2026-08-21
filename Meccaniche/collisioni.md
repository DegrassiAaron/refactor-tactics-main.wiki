# Collisioni e movimento simultaneo

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

Il Move viene risolto a **micro-step simultanei**. Non esiste una regola nascosta del tipo «vince chi viene processato prima».

La regola base è **massimo una unità viva per cella**.

## Destinazione contesa

Se due o più unità cercano di entrare nella **stessa cella nello stesso micro-step**, nessuna delle contendenti ottiene la cella.

```text
A → X ← B

Risultato: A e B restano prima di X
Outcome: BlockedContested
```

## Unità ferma

Se una unità prova a entrare nella cella occupata da un'unità che non la sta liberando, viene bloccata.

```text
A → [B fermo]

A si ferma
Outcome: BlockedByUnit
```

## Scambio diretto — non si può pianificare

> 🔴 **Corretto il 2026-08-20. Questa sezione diceva «lo scambio diretto è consentito», e per il
> giocatore è falso.**

La contraddizione è reale e il repository la documenta: il **resolver** accetterebbe lo scambio
(`HexSim.ResolveSwapAllowed` → esito `Moved`), ma la **pianificazione lo rifiuta prima che esista**.

```text
clicchi la cella di un'unità adiacente
  → FindPathForUnit: destinazione occupata
  → NoPath
  → non c'è niente da confermare
```

Il percorso non si forma, quindi lo scambio non arriva mai al resolver che lo consentirebbe. Il
comportamento è fissato da `Movement.SwapRejectedByPlanning`, e il conflitto fra i due livelli è
descritto in `Scenarios/Movement/SwapRejectedByPlanning.json`.

> **Per il giocatore la regola è una sola: non puoi scambiarti di posto con nessuno.** Un giorno una
> regola o un'abilità esplicita potrà consentirlo — oggi non c'è, e la voce del test manuale che
> prometteva il contrario è stata rimossa perché era falsa da due giorni.

## Movimento a catena

La risoluzione usa un punto fisso monotono: se una unità viene fermata e quindi non libera più la propria cella, questo può bloccare chi tentava di entrarci nello stesso micro-step. Il risultato viene calcolato fino a stabilizzarsi.

Vale la pena vedere i quattro casi, perché il primo sorprende quanto gli altri tre:

**Il convoglio passa, se la coda è libera.**

```text
[A][B][C][ ]        A→B  ·  B→C  ·  C→libera        [ ][A][B][C]
```

> Una cella occupata **non** blocca automaticamente: se il suo occupante riesce a lasciarla nello
> stesso micro-step, chi entra passa.

**Il blocco si propaga all'indietro.**

```text
A → B → C → muro

C bloccata          non ha dove andare
B bloccata          perché C non ha liberato
A bloccata          perché B non ha liberato
```

**Un ciclo chiuso non gira.**

```text
A → B  ·  B → C  ·  C → A          nessuna delle tre si muove
```

Non c'è nessun «primo» da cui far partire il giro: bloccarle tutte è l'unico esito che non dipende
dall'ordine in cui il gioco le ha guardate.

**Una contesa in fondo ferma tutta la fila.**

```text
A → B → C → X ← D
```

Se `C` e `D` si contendono `X`, si bloccano entrambe — e con loro `B` e `A`, per la propagazione
all'indietro. Una singola contesa in testa può fermare una catena intera.

Il registro del turno spiega la catena passo per passo, e la differenza fra i motivi conta: *cella
contesa* e *l'occupante non ha liberato* non sono lo stesso blocco.

## Lasciare il posto a un alleato

> 🟡 **Progettato, non in partita, e con domande aperte.** Da un consolidamento vault del 2026-08-20,
> archiviato in `refactor-tactics-main.vault/docs/_consumati/`.

Il problema che risolve: due alleati che si contendono una cella si bloccano a vicenda, e il gioco non
può fermarsi a chiederti chi ha la precedenza — sarebbe un popup dentro la risoluzione.

La coordinazione si prepara quindi **in pianificazione**, dichiarando come ci si comporta in caso di
conflitto:

| | |
|---|---|
| **Tieni** | non rinunci alla contesa |
| **Cedi** | se il conflitto è con un alleato, gli lasci il passaggio |

```text
A = Tieni   ·   B = Cedi        A → X ← B        A entra, B resta
```

Sarebbe parte dell'intento — quindi validato dal server, condiviso **solo** con la tua squadra,
registrato nel turno e leggibile dal bot.

> ⚠️ Restano aperte le domande che decidono quanto è utile: cedere ferma **solo quel passo** o
> l'intero percorso? Si può riprendere? Il gioco ricalcola una strada alternativa?

## Pianificazione e occupazione

Durante il pathfinding una cella occupata da un'altra unità viene normalmente trattata come ostacolo. La Resolution, però, deve anche gestire i casi in cui più movimenti simultanei cambiano l'occupazione nello stesso istante: da qui le regole sopra.

## Indipendenza dall'ordine

Permutare l'ordine con cui gli intenti arrivano al resolver non deve cambiare il risultato finale per unità.

## Cosa deve ricordare il giocatore

- Una cella contesa non viene assegnata “al più veloce” per caso.
- Una unità ferma è un ostacolo solido.
- **Non puoi scambiarti di posto con un altro.** Il percorso verso una cella occupata non si forma nemmeno.
- Il gioco risolve **tutti** i movimenti dello stesso micro-step insieme.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-ENGINE` · Release: `v0.1` · Roadmap: `E4.1, E4.3, E4.8`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Movement.Collision`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-DASH-DISPLACEMENT` · Release: `v0.1` · Roadmap: `E2.5, E2.5`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Combat.PushResistance`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/technical/systems/h6-hex-sim-spec.md`
- `Source/RefactorTactics/Tests/RTHexSimTests.cpp`
