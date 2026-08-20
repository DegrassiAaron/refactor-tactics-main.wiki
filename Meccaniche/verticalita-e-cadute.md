# Verticalità, layer e cadute

> **Tipo:** guida giocatore, non normativa

> 🟡 **Questa pagina descrive per metà una cosa che esiste e per metà una che non esiste**, e la
> distinzione è l'informazione più importante che contiene. Il **grafo multilivello** è consegnato e
> testato. La **verticalità spaziale** — vedere attraverso un buco nel pavimento, cadere, il fumo che
> sale da un piano all'altro — è la feature `RT-FEAT-MAP-VERTICALITY`, che nel registry ha stato
> **`IDEA`** e nessuna release assegnata.
>
> Ogni sezione dichiara da che parte sta. Le parti future vengono dai consolidamenti vault del
> 2026-08-20, archiviati in `refactor-tactics-main.vault/docs/_consumati/`.

## In breve

La mappa ha più piani, e ci si muove fra loro. Ma il gioco **non** deduce niente dalla sovrapposizione:
due celle che stanno una sopra l'altra non sono vicine, non si vedono, non si toccano. Sono collegate
solo se qualcuno ha disegnato un collegamento.

È una scelta, non una limitazione temporanea. Sotto c'è un grafo, non un volume: il gioco sa che una
scala porta da qui a lì, e non sa che «lì è più in alto di tre metri».

## Quello che il gioco fa già

### Le celle hanno un piano, e i piani non si toccano da soli

L'identità di una cella è `{X, Y, Layer}`. Le sei vicine sul piano si calcolano; **verso l'alto o il
basso non si calcola niente.**

```text
stesso Layer      →  6 vicine, calcolate
Layer diverso     →  nessuna adiacenza implicita
                     serve un arco esplicito
```

Gli archi hanno un verso e un tipo: **scala**, **rampa**, **ponte**, **tunnel**, **ascensore** e
**salto** — quest'ultimo dichiarato nel codice come predisposizione, non come meccanica pronta.

Ci sono due conseguenze pratiche, e la seconda sorprende:

- una scala può essere **a senso unico**, perché l'arco è direzionale;
- un pavimento non è mai una scorciatoia. Non puoi «scendere» perché sotto c'è una cella.

### Il piano non è l'altezza

Sono due concetti distinti, e confonderli è l'errore più costoso di questa area:

| | Che cos'è |
|---|---|
| **Piano** (`Layer`) | identifica posizioni che si **sovrappongono logicamente**: terra, ponte, tetto, tunnel, piattaforma |
| **Quota** | è l'altezza **tattica**: tocca vista, coperture, portata verticale, distanza di caduta, esposizione |

> **La quota tattica non si calcola come `Layer` di uno meno `Layer` dell'altro.** Un ponte e un tetto
> possono essere due piani diversi alla stessa altezza, o lo stesso piano ad altezze diverse. E i
> centimetri della mesh non sono mai autorità competitiva.

### La quota non ti dà bonus

Nessun `+visione` e nessun `+danno` perché sei più in alto. È deciso e va tenuto fermo (`D-018`,
`D-024`).

L'altura vale attraverso la **geometria** — che cosa vedi, che cosa ti copre, dove puoi arrivare — non
attraverso un moltiplicatore. Un eroe, un'abilità o un equipaggiamento possono dichiarare un vantaggio
specifico legato all'altura; nessuno lo riceve per il fatto di stare in alto.

Vale anche il rovescio, ed è la stessa idea: **un eroe non è più difficile da colpire perché il suo
modello è basso.** L'aspetto visivo non tocca le regole competitive — cover, linea di vista,
bersagliabilità, intercettazione. Sostituire una mesh con una più alta deve produrre esattamente lo
stesso esito, lo stesso `StateHash`, lo stesso TurnLog.

### Vedere, mirare, colpire e far passare il colpo sono quattro cose

Il progetto le tiene separate già oggi, e la separazione è la ragione per cui la verticalità futura
non richiederà un secondo sistema:

| Domanda | Contratto |
|---|---|
| Posso **vedere**? | linea di vista |
| Posso **selezionare**? | targeting |
| Il colpo **può attraversare**? | traiettoria / linea di fuoco |
| Che cosa viene **davvero colpito**? | risoluzione del colpo |

> Un muro, una grata o un'apertura non possono avere tre interpretazioni geometriche diverse fra
> visione, proiettile e area. È il vincolo che tiene onesta l'intera famiglia.

### Oggi la linea di vista è piatta

La regola consegnata è precisa e limitata: **un ostacolo blocca solo se sta sul piano di chi guarda.**
Fuori scope, dichiarato: la vista fra piani diversi, l'occlusione parziale, le forme verticali.

Non è una svista da correggere in silenzio. Una linea di vista volumetrica sarebbe un **cambio di
feature** — con owner, release, decisione, test di regressione e verifica di replay e privacy.

### Le cadute non esistono, ed è scritto

La issue che ha chiuso le azioni di controllo lo dichiara: nella v0.1 non c'è danno da collisione, e
**le cadute da spostamento su mappa multilivello sono fuori scope**.

```text
Push / Pull  →  destinazione occupata o non valida
             →  lo spostamento viene annullato
             →  nessun impatto, nessun domino, nessun danno da caduta
```

Un'unità non finisce mai dentro un'altra.

## Quello che è progettato e non c'è

> 🟡 Da qui in avanti: **proposta**. Niente di questa parte è giocabile, e i nomi sono provvisori.

### Non si vuole riempire l'aria di celle

La direzione è esplicita: **niente voxel.** Non nasce una griglia `X,Y,Z` di celle invisibili. Il
mondo resta un grafo discreto, e la verticalità arriva come **metadato compatto** su ciò che esiste.

La grammatica proposta ha cinque parole:

```text
CELLA / VOLUME     la posizione logica nel grafo
TRANSIZIONE        il collegamento esplicito fra due celle
CONTENUTO          cosa occupa o attraversa il volume
APERTURA           una frontiera che lascia passare alcune cose
STRUTTURA          ciò che blocca, attenua o modifica il passaggio
```

### Un'apertura non è un passaggio

È l'invariante che regge tutto il resto:

> **`APERTURA ≠ ARCO DI MOVIMENTO`**

Una grata lascia passare la vista, il rumore, l'acqua, il fumo e i proiettili — e **non** lascia
passare un'unità. Una scala resta un arco esplicito del grafo. Le due cose non si implicano.

Ed è perfettamente compatibile con la regola di oggi: *celle su piani diversi non sono adiacenti*.

### Le cose che passano non sono tutte uguali

Un'apertura può comportarsi diversamente per sistemi diversi: vista, proiettile diretto, proiettile ad
arco, esplosione, suono, gas, liquido, calore, elettricità, passaggio di un'unità, caduta.

Il materiale di design attraversa una decina di archetipi — atrio aperto, buco nel pavimento, grata,
tromba delle scale, rampa, pozzo di scala a pioli, vano ascensore, condotto, crepa, bordo di caduta —
e per ciascuno dichiara che cosa lascia passare. Due righe bastano a dare l'idea:

| Apertura | Vista | Colpo diretto | Esplosione | Suono | Liquido | Unità | Caduta |
|---|---|---|---|---|---|---|---|
| **Grata** | sì | definito caso per caso | attenua | sì | sì | **no** | **no** |
| **Condotto** | limitata | no o limitato | attenua | sì | limitato | no | no |

Sono **profili semantici**, non venti booleani da aggiungere a una struttura — e prima di inventarne
di nuovi si cercano quelli che terreno, coperture e status già dichiarano.

### L'ascensore senza cabina

L'esempio che chiarisce la differenza fra apertura e transizione meglio di una definizione: quando la
piattaforma **non è lì**, il vano resta.

```text
la vista passa
il rumore passa
l'unità NON può attraversare
la caduta, invece, è possibile
```

Nessuna cella intermedia, nessun «piano 0,5». Una scala a pioli è cella di partenza, transizione,
cella di arrivo.

### Il fumo sale, l'acqua scende, l'elettricità no

La propagazione verticale resta discreta e deterministica — mai una simulazione fisica:

- il **fumo** può salire attraverso un'apertura permeabile;
- l'**acqua** può drenare verso il basso, **ma non attraversa un pavimento chiuso** solo perché la
  cella sotto condivide le stesse coordinate;
- **fuoco e calore non sono la stessa cosa**, e non nasce un sistema termico finché non serve;
- l'**elettricità non scende per sovrapposizione**: segue mezzi conduttivi dichiarati — acqua, metallo,
  strutture, connessioni esplicite;
- il **rumore** riusa il sistema di percezione esistente, non una sovrapposizione geometrica.

### Un raggio non è una sfera

> **`Raggio 3` non implica una sfera.** Ogni effetto dichiara il proprio comportamento verticale.

È la decisione che impedisce l'assurdo più immediato: una pozza a terra sotto un ponte **non deve**
bagnare chi cammina sul ponte.

```text
pozza a terra    →  la superficie su cui sta
mina             →  la superficie su cui sta
esplosione       →  un volume
colpo dall'alto  →  una colonna
onda d'urto      →  ciò che è connesso per superficie
campo elettrico  →  ciò che è connesso per conduzione
granata          →  la traiettoria, poi l'area d'impatto
```

E per la stessa ragione **non esiste un unico «blocca le aree»**: proiettile, esplosione, liquido,
gas, fuoco, elettricità, suono e luce hanno connettività diverse. Una porta, un muro o una grata
possono fermarne uno e lasciarne passare un altro — è precisamente il motivo per cui le aperture
dichiarano un comportamento per canale invece di un sì o un no.

### Cadere: cinque cause diverse

```text
CADUTA VOLONTARIA   scelta esplicita in pianificazione
CADUTA FORZATA      spinta oltre un bordo
CROLLO              il supporto cede
SCIVOLATA           terreno o stato ambientale
RIPOSIZIONAMENTO    esito di un recupero — non una caduta fisica
```

La caduta volontaria deve essere dichiarata nel piano, mostrata in anteprima, validata e legata a una
transizione legale. **Mai scoperta dal pathfinder** perché accorcia il tragitto.

**Il danno non è la parte interessante.** La direzione è *prima gli status, poi gli HP*: atterraggio
pulito, atterraggio duro, barcollamento, abbattimento — nomi provvisori. Un profilo per personaggio
può cambiare la risposta alla caduta, ma senza mai una diramazione sul nome dell'eroe nel resolver.

### Il Void ha due politiche, non due superfici

`Void` esiste già come superficie. Che cosa succede a chi ci finisce è **ortogonale** alla superficie:

| Politica | Esito |
|---|---|
| **Letale** | sconfitta, con causa tracciabile |
| **Recupero** | ricollocazione deterministica, con una penalità dichiarata |

Il recupero **non sceglie una cella a caso**: legge una lista di candidati ordinata dall'autore e
prende il primo legale, con un ripiego dichiarato se non ce n'è nessuno.

> ⚠️ **Che cosa succede se atterri dove c'è già qualcuno non è deciso.** La vecchia idea *«A cade su B
> e lo sposta»* contraddice la baseline attuale — destinazione occupata, spostamento annullato — e
> resta una domanda aperta con cinque risposte possibili, non una proposta accettata.

### Le cadute non avranno un sistema di prompt tutto loro

Se un atterraggio dovesse aprire una scelta, passerebbe dalla stessa macchina di tutte le altre:
opportunity, e finestra solo se ci sono almeno due risposte legali.

E una cosa in particolare **non è decisa**: che l'Overwatch colpisca sempre chi sta cadendo. Sarebbe
una proprietà del trigger, non una clausola scritta dentro il risolutore delle cadute.

## Un conflitto vivo: che cosa significa `Height`

> 🔴 **Due fonti del progetto dicono cose diverse, e la contraddizione è aperta.**

| Fonte | Dice che `Height` è |
|---|---|
| `Source/RefactorTactics/Map/RTHexCellData.h` | quota **per il rendering** — la logica usa `Layer` e gli archi |
| `docs/technical/architecture/spec-mappa-multilivello.md` | quota che **vale per la geometria** — vista, occlusione, accessibilità |

La misura fatta sul codice trova consumatori in rendering, calcolo dei bounds, hash di stato e
strumenti — e **nessun** consumatore in linea di vista, pathfinding o combattimento.

La conseguenza è concreta: **una severità di caduta calcolata come differenza di `Height` poggerebbe
su un campo che oggi non ha significato di gioco.** Va risolto prima, correggendo la fonte falsa — non
facendo la media fra le due.

## Cosa deve ricordare il giocatore

- **Sopra e sotto non si toccano.** Due celle sovrapposte sono collegate solo se esiste una
  transizione, e quella transizione può essere a senso unico.
- **Stare in alto non è un bonus.** Vale per la geometria che ti dà, non per un numero.
- **Oggi non si cade.** Uno spostamento che finirebbe fuori o su una cella occupata viene annullato,
  non trasformato in una caduta.

## Stato di sviluppo

| | |
|---|---|
| Grafo multilivello, transizioni, selezione per piano, hash, validator | **consegnato** |
| Linea di vista fra piani | **fuori scope**, dichiarato |
| `RT-FEAT-MAP-VERTICALITY` | **`IDEA`**, nessuna release |
| Fall System | non esiste; nessuna feature, nessun owner |

> ⚙️ La roadmap corrente lascia la verticalità su `future`, e il contratto del Graybox Kit ha deciso
> **di non inventarle una release**. Questa pagina non la promuove: la rende leggibile.

## Decisioni aperte

Il consolidamento sulle cadute ne elenca dieci, e sono aperte davvero — nessuna ha una risposta
provvisoria da adottare nel frattempo:

che cos'è l'altezza logica · quando una transizione diventa una caduta · come si misura la severità ·
che succede se l'atterraggio è occupato · come funziona il recupero dal Void · quali reazioni può
aprire una caduta · se esistono cadute a catena · quanto costa una caduta volontaria nell'economia del
turno · che cosa sa il giocatore prima di saltare · se finire fuori mappa sia un KO o un'altra cosa.

## Fonti normative

- `docs/technical/architecture/spec-mappa-multilivello.md` — owner del multilivello
- `docs/technical/systems/h6-4-hex-vision-spec.md` — la linea di vista as-built
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-018`, `D-024`, `D-045`, `D-129`
- `docs/technical/architecture/spec-graybox-placement-contract.md` — la mesh non è autorità

La parte proposta consolida due handoff del corpus vault, archiviati in
`refactor-tactics-main.vault/docs/_consumati/`:

- `RefactorTactics_Claude_Consolidamento_Verticalita_Layer_LOS_v1_0_2026-08-20.md`
- `RefactorTactics_Cadute_Altezze_Void_Claude_Consolidato_2026-08-20.md`

## Pagine collegate

[[Griglia esagonale e geometria del mondo|griglia-e-geometria]] ·
[[Topologia dinamica|topologia-dinamica]] · [[Ponti|ponti]] · [[Coperture|coperture]] ·
[[Collisioni|collisioni]] · [[Graybox Toolkit|graybox-toolkit]]
