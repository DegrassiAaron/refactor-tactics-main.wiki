# Coperture

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

Le coperture vivono sui **bordi degli esagoni**, non al centro della cella. Per questo sono direzionali: conta da quale lato arriva un colpo o un movimento.

RefactorTactics distingue due categorie principali:

| Tipo | Effetto |
|---|---|
| **Low Cover** | riduce di **10** il danno diretto che attraversa il bordo protetto |
| **High Cover** | blocca **vista, movimento e proiettili** attraverso quel bordo |

## Copertura bassa

La Low Cover protegge solo dal lato corretto. Se il colpo arriva da un altro bordo, non applica la riduzione.

```text
Attaccante → [ bordo con Low Cover ] → Bersaglio
                                   = -10 danni diretti
```

Un attacco ad area non viene trattato come un proiettile che attraversa il bordo: la Low Cover non riduce automaticamente il danno AoE.

### Integrità

La copertura bassa ha **integrità 30** e può essere distrutta dal sistema di danno alle strutture.

## Copertura alta

La High Cover è una barriera fisica:

- blocca il passaggio;
- blocca la linea di vista;
- blocca i proiettili;
- ha **integrità 50**;
- quando viene distrutta, il bordo torna utilizzabile dalla fase successiva.

Il danno alla struttura viene raccolto durante la fase e applicato insieme a fine fase: due colpi simultanei non producono un risultato diverso in base all'ordine interno con cui sono stati iterati.

## Coperture che nascono, si spostano e scadono

Le due sezioni qui sopra descrivono la copertura come **dato di mappa**: qualcosa che l'autore ha
messo lì. Non è più tutto: dal checkpoint 9.5 le coperture si **erigono in partita**, si **spostano** e
**scadono**.

L'azione generica è `CreateCover`, e risolve in `Prep` — cioè la barriera c'è già quando gli attacchi
del round vengono risolti. Chi la usa, nella v0.1:

- [[Riktor|riktor]] con `Kinetic Panel`, che crea un pannello da 30 punti di integrità, e
  `Reconfigure`, che **sposta o ruota** quello già in campo invece di costruirne un secondo;
- [[Gadget|gadget]] con la copertura portatile.

Le coperture create hanno una **durata**, e alla scadenza spariscono. Il turno lo registra con eventi
propri — creata, spostata, scaduta, rifiutata — quindi una copertura che non compare non è mai un
silenzio: c'è un motivo, ed è leggibile.

> **Conseguenza per chi pianifica**: una linea che oggi è protetta può non esserlo fra due turni senza
> che nessuno abbia sparato. Le coperture temporanee vanno contate come tempo, non come terreno.

## Aprire una linea e richiuderla

> 🟡 **Progettato, non in partita.** La sequenza sta nell'epic `E22`, che ha target **v0.2**. Questa
> sezione consolida il handoff *Cover Window* del corpus vault del 2026-08-20, archiviato in
> `refactor-tactics-main.vault/docs/_consumati/`.

L'idea è una manovra di squadra in tre tempi: qualcuno **apre**, qualcuno **spara** attraverso
l'apertura, qualcuno **richiude**.

```text
PIANIFICAZIONE   A dichiara APRI · B dichiara SPARA · C dichiara CHIUDI

APRI      valida l'elemento, cambia lo stato logico, aggiorna la mappa
   ↓      ← qui la linea di vista viene rivalutata, e possono nascere reazioni
SPARA     usa lo stato reale corrente: colpito, mancato, bloccato
   ↓
CHIUDI    se l'elemento è ancora ripristinabile, chiude
          se è distrutto, rifiuta con un motivo dichiarato
```

### La trappola: togliere una copertura bassa non apre una linea

È la correzione più importante di tutto il disegno, e il nome trae in inganno perché entrambe si
chiamano «copertura».

```text
rimuovere una Low Cover   ≠   aprire una linea di vista
```

La copertura bassa **non blocca la vista**: riduce il danno. Distruggerla crea una *finestra di
danno*, non una finestra di visuale. Chi vuole davvero aprire una linea deve agire su qualcosa che la
linea la blocca sul serio — una **porta**, una barriera alta reversibile, un pannello commutabile.

> ⚠️ **Non usare la copertura bassa come surrogato di una porta.**

### Aperto, disattivato, distrutto

Tre stati, e la differenza decide se la manovra si può chiudere:

| Stato | Si può richiudere? |
|---|---|
| **Aperto** | sì — è uno stato reversibile |
| **Disattivato** | dipende dall'elemento: temporaneamente non operativo |
| **Distrutto** | **no**, salvo un sistema di riparazione che oggi non esiste |

Aprire e distruggere non sono la stessa cosa. Chi sfonda una barriera per sparare ha rinunciato a
richiuderla.

### La finestra è del mondo, non di chi l'ha aperta

```text
A apre una linea  →  la squadra di A può usarla
                  →  la squadra di B PUÒ USARLA ANCHE LEI
```

Non esiste una finestra «solo per amici». È uno stato del mondo, non un potenziamento invisibile: se
apri un varco per sparare, hai aperto un varco anche verso di te.

### Quello che vedi mentre pianifichi

La pianificazione non conosce il futuro, e la preview deve dirlo:

| Situazione | Come te la mostra |
|---|---|
| il varco è **già** aperto, pubblicamente | **confermato** |
| un alleato ha pianificato di aprirlo | **previsto** |
| la tua linea esiste solo se quell'apertura riesce | **previsto** o **incerto**, secondo cosa dipende da cosa |

Una preview non diventa più precisa simulando informazioni avversarie nascoste. Gli avvisi usano solo
stato pubblico, stato tuo, e i piani della tua squadra.

## Facing e copertura

La direzione della copertura e il facing dell'unità sono **due cose diverse**:

- la copertura appartiene al bordo della mappa;
- il facing appartiene all'unità.

La regola di facing decisa per una versione successiva della v0.1 prevede che un attacco fuori dall'arco frontale possa annullare la protezione della Low Cover. Questa parte è **decisa ma non ancora implementata**.

## Intercept

Se un attacco viene rediretto da una reazione come `Intercept`, la geometria difensiva deve essere rivalidata sul **bersaglio effettivo**: LOS, copertura e facing non restano quelli della vittima originale.

## Cosa deve ricordare il giocatore

- Low Cover = **mitigazione direzionale**, non muro.
- High Cover = **barriera vera**.
- Girarsi non sposta una copertura.
- Distruggere una barriera può cambiare LOS e pathfinding per le fasi successive.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-COVER` · Release: `v0.1` · Roadmap: `E9.1, E9.2`  
> Stato: **INTEGRATED** · Gate: `6/8`  
> Scenario: `Visual.Map.LowCoverEdge`  
> Verificato il `2026-08-09` su `3353266`



> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-DYNAMIC-COVER` · Release: `v0.1` · Roadmap: `E9.5`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Spec.Cover.TemporaryCoverExpires`  
> Le coperture si **erigono, si spostano e scadono** in partita (CP 9.5). Resta da riscrivere la pagina wiki delle coperture, che descrive solo il dato di mappa.  
> Verificato il `2026-08-09` su `b5e295a`


## Fonti normative

- `docs/gameplay/spec-copertura-cp91.md`
- `docs/gameplay/spec-copertura-alta-cp92.md`
- `docs/decisions/adr-0005-orientamento.md`
