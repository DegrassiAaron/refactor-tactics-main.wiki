# Griglia esagonale e geometria del mondo

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

> **La griglia esagonale dice dove una unità può stare e come può spostarsi. Non dice che forma devono avere muri, stanze, edifici e porte.**

È la domanda che quasi tutti fanno guardando una mappa per la prima volta: *se il pavimento è fatto di esagoni, i muri devono seguire i lati degli esagoni?*

**No.** Un edificio ha angoli a 90°, stanze rettangolari e porte messe dove serve. La griglia viene **sovrapposta** a quella geometria, non il contrario. Un muro può tagliare un esagono a metà, di sbieco, o sfiorarlo appena.

```text
   ⬡ ⬡ ⬡ ⬡ ⬡          ⬡ ⬡ ⬡ ⬡ ⬡
   ⬡ ⬡ ⬡ ⬡ ⬡    NON    ⬡ ⬡ ⬡ ⬡ ⬡
   ⬡ ⬡ ⬡ ⬡ ⬡           ⬡╱⬡╲⬡╱⬡╲⬡
   ┌─────────┐          ⬡ ⬡ ⬡ ⬡ ⬡
   │  stanza │          muri costretti a
   └─────────┘          zigzagare sui lati
   muro dritto,
   angoli a 90°
```

Il secondo disegno è quello che il gioco **non** fa: produrrebbe mappe che sembrano fatte di alveari.

## Perché allora ci sono gli esagoni?

Perché servono a rispondere a due domande diverse, e solo a quelle:

| Domanda | Risposta |
|---|---|
| **Dove posso stare?** | Su una cella *calpestabile* |
| **Posso andare da qui a lì?** | Se la *transizione* fra le due celle è aperta |

Tutto il resto — che aspetto ha il muro, quanto è spesso, dov'è la maniglia della porta — è geometria del mondo, e non deve incastrarsi in un esagono.

## Quando una cella è calpestabile

Non conta *quanta parte* dell'esagono resta libera. Non esistono regole tipo «l'hex è occupato al 30%».

Conta una cosa sola: **l'unità ci sta?**

L'ingombro di un'unità è il **cerchio più grande che sta dentro l'esagono** — tocca i sei lati a metà, e lascia fuori i sei angoli.

```text
Metti l'ingombro dell'unità sul centro della cella
   └── tocca il muro?
         SÌ  → cella non calpestabile
         NO  → cella calpestabile

      ╱‾‾‾‾‾╲          l'ingombro ( ) lascia liberi
     │  ( )  │         gli angoli dell'esagono
      ╲_____╱
```

Ed è la stessa larghezza che conta per **passare**: il corridoio che l'unità percorre da una cella all'altra è quello stesso cerchio, trascinato lungo il tragitto.

### Esempio 1 — il muro attraversa la cella, la cella resta buona

Il muro taglia un **angolo** dell'esagono, cioè la parte che l'ingombro non usa. L'unità ci sta comodamente.

**Cella valida.** Il fatto che l'esagono sia visivamente «tagliato» non conta.

### Esempio 2 — il muro passa dal centro, la cella salta

Qui il muro entra nel **nucleo** della cella: tocca il cerchio, non solo un angolo.

**Cella non valida.** Nessuna mezza cella, nessun «ci sto di sguincio».

## Libera, ingombrata o piena

Un muro dice **da che parte non si passa**. Ma dentro una cella ci può essere anche *roba*: una cassa, una
colonna, un macchinario, detriti. Quella non chiude un lato — **toglie spazio**.

Per questo una cella ha tre stati, e non due:

| | Cosa vuol dire | In partita |
|---|---|---|
| **Libera** | c'è posto | ci si passa senza pagare nulla |
| **Ingombrata** | c'è posto, ma stretto | ci si passa, e **costa di più** |
| **Piena** | non c'è posto | non ci si passa |

```text
      ╱‾‾‾‾‾╲          ╱‾‾‾‾‾╲          ╱‾‾‾‾‾╲
     │       │        │  ▨    │        │ ▨▨▨▨▨ │
      ╲_____╱          ╲_____╱          ╲_____╱
       libera          ingombrata         piena
```

**I muri non contano in questo conto.** Un muro sta *fra* due celle, non dentro: è spesso quanto una linea
disegnata, e non è lui a toglierti spazio. Sono le cose con un volume — quelle che il gioco chiama *entità* —
a riempire una cella: unità, materiali, oggetti interattivi, arredo.

### Come si misura «quanto»

Immagina di tagliare l'esagono come una torta, in **dodici fette** da 30 gradi. Si conta in quante fette c'è
qualcosa dentro: poche fette e la cella è libera, molte e diventa piena.

> **Perché contare le fette invece di misurare l'area?** Perché il conto deve dare lo **stesso** risultato su
> ogni computer, sempre. Dodici fette si contano con dodici sì/no — non con una percentuale che due macchine
> potrebbero arrotondare in modo diverso, e che renderebbe un replay diverso dalla partita che rappresenta.

⚠️ **Le fette non sono direzioni.** Un personaggio si muove, guarda e si copre in **sei** direzioni — i sei
lati dell'esagono — e non diventano mai dodici. Le fette sono un righello, e servono solo a misurare.

## Due celle buone, passaggio chiuso

Questo è il caso che sorprende, ed è il motivo per cui *stare* e *passare* sono due domande separate.

### Esempio 3 — muro fra due celle valide

```text
   [ A ]  ║  [ B ]
    ok    ║   ok
          ║
      il muro sta in mezzo
```

`A` è calpestabile. `B` è calpestabile. **Ma da `A` non si arriva a `B`**: il muro sta in mezzo, e per passare bisognerebbe attraversarlo.

Non basta controllare partenza e arrivo: si controlla **il corridoio** che l'unità percorre.

### Esempio 4 — la porta apre il passaggio

```text
   [ A ]  ║ ▯ ║  [ B ]        porta APERTA   → si passa
   [ A ]  ║ ▮ ║  [ B ]        porta CHIUSA   → non si passa
```

Stessa coppia di celle, esito diverso a seconda dello stato della porta. E la porta **non deve stare su un lato dell'esagono**: sta dove l'architettura la mette, e il gioco ne ricava quali passaggi apre.

Quando una porta cambia stato, i percorsi già calcolati vengono ricalcolati — vedi [[Topologia dinamica|topologia-dinamica]].

## Il facing non segue i muri

Un personaggio guarda in una delle **sei direzioni tattiche**, sempre. Anche se è appoggiato a un muro storto, anche se l'angolo dell'edificio è a 90°.

Il facing descrive **dove sta guardando il personaggio**, non come è orientata la parete che ha accanto. I due non devono coincidere.

Dettagli: [[Facing e direzionalità|facing-e-direzionalita]].

## Copertura, vista e passaggio sono cose diverse

Un errore facile è pensare che siano la stessa cosa. Non lo sono:

| | Domanda |
|---|---|
| **Passaggio** | posso attraversare? |
| **Vista (LOS)** | posso vedere? |
| **Copertura** | quanto mi protegge? |
| **Traiettoria** | il colpo arriva? |

Si può passare da un punto e non vederci attraverso. Si può vedere un bersaglio e non avere traiettoria libera. Una copertura bassa lascia passare la vista e riduce il danno; una alta chiude il bordo del tutto.

Vedi [[Coperture|coperture]] e [[Collisioni|collisioni]].

## Perché tutto sembra fatto di scatole grigie

Perché lo è, per adesso — e non è pigrizia: è un **contratto**.

Gli oggetti che vedi sulla mappa — coperture, muri, porte, macchinari — sono forme semplici in grigio.
Servono a tre cose insieme: farti capire cosa hai davanti senza spiegazioni, dare a chi costruisce le mappe
un ingombro di riferimento, e **dire all'arte finale quanto spazio potrà occupare** quando arriverà a
sostituirle. Un oggetto definitivo potrà essere bellissimo e completamente diverso, ma dovrà stare nello
stesso spazio e comportarsi allo stesso modo: altrimenti cambierebbe il gioco, non l'aspetto.

### La forma dice cosa è, il colore dice come sta

```text
FORMA      che cos'è          una copertura bassa è bassa, una alta è alta
COLORE     in che stato è     integro, danneggiato, in crisi
MOVIMENTO  cosa è successo    una porta aperta è aperta perché il pannello si è spostato
```

La regola che tiene insieme le tre righe è una sola: **niente si distingue solo dal colore.** Se l'unica
differenza fra due cose fosse la tinta, chi non distingue quei due colori — o chi guarda uno screenshot in
bianco e nero, o un video ricompresso — non perderebbe un dettaglio: perderebbe **l'informazione**.

Per questo una copertura distrutta non diventa «la stessa copertura, rossa». **Cambia forma**: quello che
era in piedi non c'è più, e al suo posto restano macerie basse. Lo vedi anche senza guardare i colori, ed è
il punto.

### Quello che vedi non è quello che decide

Vale la pena dirlo perché è controintuitivo: **la forma di un oggetto non stabilisce le regole.**

Se una copertura ti protegge, non è perché la scatola grigia è fisicamente fra te e chi spara. È perché la
mappa dichiara che su quel bordo c'è una copertura, e il gioco legge quella dichiarazione. La scatola è il
modo di **mostrartelo**.

Sembra un cavillo, e invece è la ragione per cui il gioco resta uguale a sé stesso: il giorno in cui la
scatola grigia diventerà un muro di cemento con le crepe, la protezione sarà **identica**. Se le regole
dipendessero dalla forma dell'oggetto, cambiare l'aspetto cambierebbe il bilanciamento — e nessuno saprebbe
dire quando è successo.

> ⚠️ **Una cosa che oggi non si distingue ancora, e lo diciamo invece di nasconderlo**: una porta *chiusa* e
> una *bloccata* impediscono entrambe il passaggio, e hanno la stessa forma. La differenza è che la seconda
> non si apre. Come mostrarla senza affidarsi al solo colore è una domanda ancora aperta.

## Cosa deve ricordare il giocatore

- **Il muro non segue i lati dell'esagono.** Una cella attraversata da un muro può restare buona, e
  due celle buone possono avere il passaggio chiuso: guarda il passaggio, non la casella.
- **La forma non decide niente.** Se una copertura ti protegge non è perché la scatola grigia è in
  mezzo, ma perché la mappa lo dichiara su quel bordo. Il giorno in cui la scatola diventerà cemento,
  la protezione sarà identica.
- **Niente si distingue solo dal colore.** Una copertura distrutta cambia **forma**: se ti stai
  affidando alla tinta per capire com'è messo qualcosa, stai leggendo la cosa sbagliata.

## Pagine collegate

- [[Coperture|coperture]]
- [[Porte|porte]]
- [[Collisioni|collisioni]]
- [[Topologia dinamica|topologia-dinamica]]
- [[Facing e direzionalità|facing-e-direzionalita]]
- [[Ponti|ponti]]
- [[Verticalità, layer e cadute|verticalita-e-cadute]]

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-17** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-GRAYBOX-KIT` · Release: `v0.1` · Roadmap: `E21`  
> Stato: **DESIGNED** · Gate: `0/5`  
> Scenario: `—`  
> La pagina spiega che la griglia non vincola i muri — cioe' il principio da cui discende `EdgeBound`. L'ingombro degli asset che stanno sulla griglia non e' spiegato da nessuna parte.  
> Verificato il `2026-08-17` su `9677bbd4`



> ⛔ **Fotografia ferma al 2026-08-13** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-TOOL-MAP-GEOMETRY` · Release: `v0.1` · Roadmap: `M9`  
> Stato: **IMPLEMENTING** · Gate: `4/7`  
> Scenario: `Spec.Map.ConstrainedCellCostsMore`  
> Verificato il `2026-08-13` su `5f11a88f`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-STANDABILITY` · Release: `v0.1` · Roadmap: `E23.6`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Map.WallCrossesCellStillStandable (pianificato)`  
> La pagina Wiki spiega il **principio** (la griglia non vincola i muri); il dato cotto e la pipeline di cottura non esistono ancora.  
> Verificato il `—` su `—`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-TRANSITION-CLEARANCE` · Release: `v0.1` · Roadmap: `E23.7`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Map.ValidCellsBlockedTransition (pianificato)`  
> Il caso «due celle valide, passaggio chiuso» è già spiegabile; il dato che lo esprime senza passare da una copertura non esiste ancora.  
> Verificato il `—` su `—`


## Fonti normative

- `docs/technical/systems/spec-graybox-placement-contract.md` — contratto di ingombro, pivot e presentazione
- `docs/technical/tooling/asset-map.md`
- `docs/roadmap/plans/handoff-geometry-reazioni-conflict-report-2026-08-10.md` — calpestabilità e passaggi

---

## Per sviluppatori

Il contratto di ingombro (`Safe Placement Volume` ≠ clearance), perché le misure sono relative e mai
in centimetri, come si autorano oggi le mappe e cosa manca alla cottura automatica: la scheda tecnica
è [[Griglia e geometria (scheda dati)|griglia-e-geometria-scheda-dati]], ed è un documento **separato
per scelta**. Questa pagina risponde a «cosa decido in partita»; quella risponde a «qual è il modello,
e chi ne è owner».
