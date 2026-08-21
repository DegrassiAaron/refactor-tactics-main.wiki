# Topologia dinamica

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).


> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-STRUCTURE-IDENTITY` · Release: `v0.1` · Roadmap: `E23.3`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `—`  
> Il giocatore vede una porta e il suo stato; che quella porta abbia un nome stabile e' un fatto di formato, non di gioco.  
> Verificato il `—` su `—`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-INTERACTION-GRAPH` · Release: `v0.1` · Roadmap: `E23.4`  
> Stato: **DESIGNED** · Gate: `0/10`  
> Scenario: `Spec.Map.Interaction.SwitchOpensDoor (pianificato)`  
> La pagina spiega che una porta cambia la topologia; che qualcuno possa aprirla da lontano non esiste ancora.  
> Verificato il `—` su `—`


## Che cosa significa

In RefactorTactics la mappa non è necessariamente identica fra Planning e Move. Porte, barriere e ponti possono cambiare durante la Resolution.

La topologia del grafo è quindi **stato di gioco**.

## Tre oggetti, tre significati

### High Cover / muro

È una barriera sul bordo. Nega passaggio, vista e proiettili finché resta in piedi.

### Porta

È una barriera **reversibile** sul bordo. Chiusa toglie un passaggio planare; aperta lo restituisce.

### Ponte

È un arco **additivo**. Attivo crea una connessione; distrutto la elimina.

## Quando cambia la mappa

Le modifiche strutturali del Blast vengono raccolte e applicate a fase conclusa. Il Move che segue usa la topologia aggiornata.

```text
Planning: pianifico il percorso
        ↓
Blast: una porta si chiude / un muro cade / un ponte viene rimosso
        ↓
Move: il percorso viene validato contro la mappa nuova
```

## Niente path fantasma

Prima di eseguire il Move, ogni passo del percorso viene confrontato con il grafo corrente. Se una transizione non esiste più, il percorso viene troncato.

Il personaggio si ferma nell'ultima cella valida: il gioco **non** attraversa una porta chiusa e **non** cammina su un ponte distrutto soltanto perché il percorso era stato pianificato prima.

## Revisione della mappa

Ogni modifica topologica incrementa una revisione/hash usata dal simulatore per accorgersi che snapshot e cache non descrivono più la stessa mappa.

Per il giocatore la conseguenza è semplice: **quello che vedi cambiare sulla mappa deve cambiare anche nelle regole di percorso e tiro**.

## Gli elementi della mappa non sono oggetti con un bottone

> 🟡 **Progettato, non in partita.** Questa sezione consolida il catalogo *Elementi Interattivi della
> Mappa* (v0.2) del corpus vault, archiviato in `refactor-tactics-main.vault/docs/_consumati/`. La
> v0.1 ha porte, ponti e pannelli; il modello generale descritto qui non è costruito.

![Elementi interattivi della mappa: posizionamento, configurazione, interazione ed effetto; tipi di elemento, componenti principali e relazioni con gli altri sistemi](images/wiki/technical/42_interactive-map-elements.png)

> 📌 **La figura coincide con il testo qui sotto** ed è stata verificata riquadro per riquadro: gli
> elementi sono **dati logici, non decorazioni**, le definizioni stanno in Data Asset senza codice
> cablato, ogni interazione produce un evento con un motivo, e lo snapshot include lo stato degli
> elementi rilevanti.
>
> ⚠️ **Un neo di contenuto**: fra i permessi elenca *«Team, **Faction**»*. Nel canone la fazione è
> **identità narrativa** e non concede permessi né bonus — vedi [[Fazioni|Fazioni]]. Il controllo di un
> elemento passa da squadra e possesso, non dall'organizzazione di appartenenza.

Il modo sbagliato di modellare una mappa è questo:

```text
Porta       →  Interagisci
Generatore  →  Interagisci
Valvola     →  Interagisci
```

Un solo verbo per tutto, e la varietà affidata a che cosa quel verbo fa. Il modello scelto è un altro:
ogni elemento **espone un insieme di verbi**, e ciascuno ha i propri requisiti.

```text
Porta
 ├─ Apri        ├─ Forza       ├─ Sovraccarica    ├─ Sigilla
 ├─ Chiudi      ├─ Scavalca    ├─ Rinforza        └─ Distruggi
```

La stessa porta produce partite diverse a seconda di chi le sta davanti — e non perché il gioco
controlli **chi** sia.

### Il nome del personaggio non è mai la chiave

```text
✅  personaggio o build  →  concede capacità  →  sbloccano verbi
❌  interazione          →  controlla il nome del personaggio
```

Le capacità sono etichette — tecnica, ingegneria, forza, fluidi, elettricità, precisione, controllo
remoto, demolizione, sensori, sicurezza, meccanica — e un personaggio ne possiede diverse.

> ⚠️ **Non si assegnano capacità ambientali a un eroe per analogia.** Prima si guarda qual è la sua
> meccanica fondamentale, e ci si chiede se quella capacità la rafforza. Le interazioni davvero
> esclusive di un personaggio devono restare **eccezioni deliberate**: se un elemento importante
> risponde a uno solo dei quattro, quel personaggio diventa obbligatorio.

### Tre cose diverse decidono che cosa puoi fare

| Dimensione | Da che cosa dipende |
|---|---|
| **capacità dell'unità** | chi sei: un ingegnere ripara, chi ha forza sfonda |
| **squadra e possesso** | di chi è l'elemento: neutrale, tuo, avversario, conteso, bloccato |
| **stato del mondo** | com'è adesso: spento, acceso, sovraccarico, danneggiato, distrutto |

Vanno tenute separate. Un elemento controllato può offrire verbi diversi al proprietario, a un
alleato e a un nemico — e comunque **solo quelli che il suo stato attuale consente**.

### Ogni elemento è una macchina a stati

```text
Generatore

  SPENTO        ─ Avvia ─────────→ ACCESO
                ─ Sabota ────────→ DANNEGGIATO

  ACCESO        ─ Spegni ────────→ SPENTO
                ─ Sovraccarica ──→ SOVRACCARICO

  SOVRACCARICO  ─ Stabilizza ────→ ACCESO
                ─ Cede ──────────→ DISTRUTTO
```

Le transizioni sono deterministiche, registrate e riproducibili da uno snapshot: nessun elemento della
mappa cambia stato per una ragione che il replay non sa spiegare.

### Un elemento non risponde solo a chi lo tocca

È la parte che rende la mappa un sistema invece che un arredamento:

```text
generatore  + acqua        =  generatore bagnato
            + elettricità  =  corto circuito, arco, sovraccarico
            + fuoco        =  danno critico
            + forza        =  danno fisico
```

Una valvola si apre e si chiude per chiunque; chi ha competenza sui fluidi può regolarne il flusso,
invertirlo o aumentarne la pressione; chi ha forza può romperla — e una valvola rotta perde in modo
non controllato.

### La regola delle tre soluzioni

> Ogni ostacolo importante dovrebbe offrire **almeno tre modi sensati** di essere affrontato.

Una porta blindata: aprirla normalmente, scavalcarla con una competenza, sfondarla. Eventualmente una
combinazione di squadra.

Serve a evitare i personaggi obbligatori e i contenuti morti, e a far sì che la composizione della
squadra sia una scelta con dei compromessi. È una linea guida: le eccezioni sono ammesse, purché
deliberate.

### Aprire una porta non apre un prompt

Se un elemento genera una scelta reattiva — una trappola che rileva un passaggio, una torretta che
acquisisce un bersaglio — passa dal sistema di reazioni esistente, con le sue regole. **Non** diventa
una pausa perché è successo qualcosa di interessante: la reazione dev'essere prevista dalla
definizione dell'elemento e dai suoi trigger.

## Collegamenti

- [[Coperture|coperture]]
- [[Porte|porte]]
- [[Ponti|ponti]]
- [[Collisioni|collisioni]]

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



> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-SPECIAL-TRANSITIONS` · Release: `v0.1` · Roadmap: `E9.4`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Visual.Map.MultiLevel`  
> Verificato il `2026-08-09` su `4a3fd20`


## Fonti normative

- `docs/gameplay/spec-copertura-alta-cp92.md`
- `docs/gameplay/spec-porte-cp93.md`
- `docs/gameplay/spec-ponti-cp94.md`
