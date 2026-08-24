# Facing e direzionalità

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

Il facing è la direzione verso cui la tua unità guarda: **una delle sei** di un esagono. Non è un
dettaglio estetico — un colpo che arriva fuori dall'arco frontale annulla copertura e `Guard`, e lo
stesso arco decide cosa vedi e dove puoi reagire.

Non lo scegli con un comando a parte: **deriva** da come ti muovi e da cosa bersagli, entro un tetto
di rotazione che dipende da chi sei.

## Che cos'è il facing

Il facing è la direzione logica verso cui una unità guarda su una griglia esagonale: una delle **sei direzioni** possibili.

La direzione di design è farlo contare per tre sistemi con **la stessa geometria frontale**:

- difesa;
- percezione;
- reazioni direzionali / Overwatch.

## Le sei direzioni relative

Quando qualcosa ti colpisce, la domanda non è *«da che parte del mondo arriva»* ma **da quale dei tuoi sei
lati**. Il lato verso cui guardi è il `FRONT`; gli altri cinque si contano in senso orario:

| # | Lato | |
|---:|---|---|
| 0 | `FRONT` | il lato verso cui sei orientato |
| 1 | `FRONT RIGHT` | |
| 2 | `REAR RIGHT` | |
| 3 | `REAR` | il lato opposto al `FRONT` |
| 4 | `REAR LEFT` | |
| 5 | `FRONT LEFT` | |

![Le sei direzioni relative attorno al bersaglio](images/wiki/gameplay/19_facing-direzione-relativa.png)

Le quattro direzioni non frontali restano **distinte**: non esiste un generico «fianco». Un'abilità o una
difesa può **raggruppare** i lati che le servono — uno scudo largo può coprire `{5, 0, 1}`, un colpo alle
spalle può funzionare solo da `{3}` — ma quel raggruppamento appartiene alla singola abilità, non è una
regola globale del gioco. **Non esiste un moltiplicatore universale «colpo alle spalle = +X% danno»**.

> ⚠️ Nel diagramma, il pannello *«Direzione in entrata»* (`FromSource`, `FromTrajectory`,
> `FromImpactCenter`…) è una **proposta ancora aperta**: riguarda come si determina la provenienza di un
> colpo che non parte da una casella precisa — un'esplosione, una traiettoria. Oggi la direzione è quella
> della cella di chi attacca. Gli esempi `Shield Front Arc` e `Backstab` sono illustrativi, non valori del
> gioco.

## Come verrà scelto

### Se attacchi o usi un'abilità con un bersaglio

Ti giri verso il bersaglio **prima** che l'azione risolva. Non spari guardando altrove, e quel nuovo
orientamento **resta**: vale per tutto ciò che viene dopo nello stesso round.

### Alla fine di un movimento

Arrivi guardando nella direzione dell'ultimo passo — o, per Dash, Charge e Leap lineari, in quella del
movimento. Da lì puoi correggere, e **quanto** puoi correggere dipende dal personaggio, misurato in *step*
di 60°:

| Step | Quanto ti giri |
|---:|---|
| 0 | niente: resti come sei arrivato |
| 1 | fino a 60° (la direzione dell'arrivo e le due adiacenti) |
| 2 | fino a 120° |
| 3 | fino a 180°: qualunque direzione |

E ogni personaggio ha **due** valori, perché muoversi e scattare non sono la stessa cosa:

| Personaggio | Alla fine di un Move | Alla fine di un Dash |
|---|---:|---:|
| Gadget | 2 | 2 |
| Phase | 2 | 3 |
| Riktor | 1 | 0 |
| Wraith | 3 | 3 |

Riktor è pesante: chiude una carica guardando dove è andato, e basta. Wraith si gira come vuole. Phase è
fluida soprattutto quando scatta.

> ⚠️ Sono **valori di partenza**, non bilanciamento definitivo: cambieranno col playtest.

### Unità ferma

Se non si muove, **chiunque** può scegliere liberamente fra tutte le sei direzioni, senza consumare uno slot
d'azione. Questo non dipende dal personaggio.

### Mentre ti stai muovendo

Durante il movimento guardi sempre **nella direzione dell'ultimo passo che hai fatto**. Conta: se qualcuno ti
tiene sotto Overwatch e scatta a metà tragitto, il lato che gli offri è quello di *quel* momento, non quello
in cui finirai. Girarti alla fine non cambia ciò che è già successo.

![Il loop del movimento: passo, aggiornamento del facing, Decision Boundary](images/wiki/gameplay/18_facing-move-microstep-pivot.png)

Due conseguenze che si leggono nel diagramma: un passo **bloccato** non ti gira — se provi a entrare dove non
puoi, resti come sei — e la correzione finale avviene **dopo** l'ultimo passo, quindi non cambia
retroattivamente il lato che hai offerto a metà strada.

![Movement + Facing System: traversal contro transfer, la matrice dei quattro modi di muoversi, profili di movimento, facing durante il movimento, movimento forzato, pivot finale e angolo d'ingresso tattico](images/wiki/technical/52_movement-facing-system.png)

> 📌 **Il facing e il movimento, nella stessa tavola.** `VIS-10` · v1.0 · 23 agosto 2026 · UE 5.8.1,
> con tre badge: `CANON`, `RUNTIME`, `IMPL. DEBT`. La matrice al centro è la parte che qui non c'era:
> quattro modi di attraversare lo spazio — `Move`, `Dash`, `Transfer`, `Forced` — confrontati su otto
> proprietà, fra cui **da dove ciascuno prende il facing**.
>
> **La regola di questa sezione è la sua, parola per parola**: il facing è la direzione dell'**ultimo
> passo completato**, mai del prossimo passo pianificato. E la figura dice anche perché l'alternativa è
> stata scartata, che è la ragione dichiarata in `adr-0008` §3: il facing è una posa **osservabile**, e
> derivarlo dal passo successivo lascerebbe leggere a un avversario dove stai per andare.
>
> **I numeri coincidono con `Source/` e con gli owner doc**: `Move 5 MP`, `Sprint 8 MP`,
> `Withdraw 2 MP`, `Sneak` senza valore — il buco `AE-5` — e i cinque valori di `ERTMovementStyle`
> sono quelli dell'enum, nessuno in più.
>
> 🎯 **Due righe che chiudono equivoci ricorrenti.** Il movimento forzato — spinte, trazioni,
> respingimenti — **non consuma** punti movimento della vittima, non le occupa slot, e le fa
> attraversare le celle davvero, hazard compresi: essere spinti dentro il fuoco brucia anche con zero
> punti spesi. E il piano **non si ricalcola da solo**: un percorso ostruito produce una risoluzione
> dichiarata, non una rotta nuova scelta dal motore.
>
> ⚠️ **Il riquadro `Sprint` dichiara un debito aperto**, lo stesso di `D-116`: canonicamente `Sprint` è
> un profilo della famiglia `Move` e risolve dopo il `Blast`, nel codice risolve ancora prima.

## Quando cambia, dentro il round

Il facing non è un valore per turno: cambia **più volte**, e ogni sistema legge il valore più recente al
momento in cui gli serve.

```text
inizio round        eredita il facing finale del round precedente
   ↓ Prep           un'azione con bersaglio ti orienta
   ↓ Dash           una mobilità speciale ti orienta nella sua direzione
   ↓ Blast          il bersaglio del colpo ti orienta, prima che il colpo risolva
   ↓ Overwatch      la zona sorvegliata usa il facing con cui hai armato la guardia
   ↓ Move           l'ultimo passo fissa il facing finale
fine round          quel facing resta, ed è quello con cui inizi il round dopo
```

![Il ciclo di vita del facing, dal planning alla persistenza](images/wiki/gameplay/17_facing-lifecycle-turno.png)

Il `Move` è l'ultima fase volontaria: il facing con cui **chiudi** il round è quindi una scommessa su dove
arriverà la minaccia nel round successivo. È la stessa forma di impegno anticipato dell'Overwatch armato — se
prevedi male, resti scoperto.

## Stessa cella, facing diverso

Due percorsi che finiscono nello stesso esagono **non** ti lasciano nello stesso stato: entrando da un lato
diverso, l'ultimo passo è diverso, e quindi lo sono le direzioni fra cui puoi scegliere.

Per questo un percorso un po' più lungo può essere la mossa migliore: se ti fa entrare nella cella dal lato
giusto, ci arrivi guardando dove serve. Quanto la cosa ti pesi dipende dal personaggio — Riktor, che alla
fine di un Move si gira di un solo step, deve pianificare l'ingresso; Wraith no.

Un percorso leggermente più lungo può valere di più, se ti fa arrivare guardando dalla parte giusta.

## Movimento forzato

Una unità spinta si orienta verso la **sorgente dell'ultimo spostamento forzato**. Uno spostamento ambientale senza sorgente lascia il facing invariato.

## Arco frontale

L'arco frontale è un cono esagonale di circa **120°**, ottenuto dalla stessa primitiva `HexCone` usata dal progetto.

Questa singola forma deve essere condivisa da difesa, vista e Overwatch: niente tre definizioni diverse di “davanti”.

Le due cose rispondono a domande diverse e **non sono intercambiabili**:

| Domanda | Chi risponde |
|---|---|
| *da quale mio lato è arrivato questo colpo?* | le **sei direzioni relative** qui sopra |
| *quale area sto sorvegliando o vedendo?* | l'**arco frontale**, il cono a 120° |

> ⚠️ Sembrano la stessa cosa e non lo sono. Un cono di 120° e l'insieme dei tre lati frontali coincidono
> solo **da vicino**: già a due caselle di distanza esistono posizioni che il cono lascia fuori e i tre lati
> comprendono. È il motivo per cui la difesa continua a usare il **cono** — cambiarla ti proteggerebbe di
> più, e sarebbe un cambio di bilanciamento mascherato da cambio di parole.

## Difesa prevista

Un attacco proveniente fuori dall'arco frontale annulla:

- riduzione da **Low Cover (-10)**;
- riduzione da **Guard (-15)**.

Scudi, Deflect, Brace e protezioni non geometriche restano invece valide da ogni direzione.

## Percezione prevista

- vista piena nell'arco frontale fino a `VisionRange`;
- consapevolezza a **360° entro 2 celle**;
- oltre 2 celle, ciò che è dietro non viene percepito soltanto perché è entro il range numerico.

## Overwatch previsto

La direzione sorvegliata deriva dal facing. Non si sceglie un secondo orientamento separato per l'Overwatch.

Di conseguenza un'unità **non** si gira di 180° per consumare una guardia: sorveglia il settore verso cui era
orientata quando l'ha armata.

## Nel Planning

L'anteprima del movimento è prevista mostrare, oltre al percorso e alla destinazione, **il facing finale** e
le direzioni fra cui puoi scegliere. Senza, sceglieresti alla cieca un orientamento che vale per tutto il
round successivo.

Vale la regola generale della pianificazione: vedi le intenzioni della **tua** squadra, mai quelle avversarie.
L'orientamento che un avversario ha **assunto** è visibile perché è una posa; quello che *intende* assumere no.

![Chi vede cosa: intent team-only, stato pubblico, last-known](images/wiki/gameplay/22_facing-privacy-team-only.png)

Se un nemico esce dalla tua linea di vista, l'ultimo orientamento che gli hai visto resta come **ricordo**: non
si aggiorna di nascosto mentre non lo vedi.

## Esempio

Lo scenario `Spec.Facing.RearHitOnCoverIsTraced` prende il caso limite e cambia una cosa sola.

Stessa unità, stessa copertura, stesso attacco: cambia **da quale dei sei lati** arriva. Dal `FRONT`
la copertura fa il suo lavoro. Dal `REAR` non ne fa nessuno — e non perché il colpo sia «più forte»,
ma perché quella copertura non era mai stata rivolta da quella parte.

È la ragione per cui spostarsi di una cella per prendere qualcuno di spalle vale spesso più che
cercare un bersaglio meno protetto.

## Cosa deve ricordare il giocatore

- **Non esiste un fianco generico.** I cinque lati non frontali restano distinti, e ogni abilità
  raggruppa quelli che le servono: non c'è un bonus universale «colpo alle spalle».
- **La rotazione ha un tetto, e il tetto è tuo.** Quanto puoi girarti dipende dal personaggio e da
  come ti sei mosso: due unità nella stessa cella non hanno le stesse opzioni.
- **L'arco frontale oggi lo devi dedurre.** La HUD non lo disegna ancora: finché non arriva, ricordati
  da che parte hai lasciato guardare le tue unità.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-13** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-FACING` · Release: `v0.1` · Roadmap: `E16.1, E16.2`  
> Stato: **IMPLEMENTING** · Gate: `6/10`  
> Scenario: `Spec.Facing.RearHitOnCoverIsTraced`  
> I pezzi che mancano li porta: `RT-FEAT-UI-PLANNING`  
> Il facing e' **stato di gioco autorevole** e il turno lo esegue: deriva dal movimento, un'azione con bersaglio riorienta prima di risolvere, e la difesa direzionale lo legge. Restano scoperti l'**input** della rotazione dichiarata (#291) e l'**indicatore in HUD** dell'arco frontale: la regola c'e', il modo di sceglierla e di vederla no.  
> Verificato il `2026-08-13` su `83fb5ee9`


## Fonti normative

- `docs/decisions/adr-0005-orientamento.md` — decisione, con l'emendamento §2-bis · ⚠️ §1 e §3 **superate**
- `docs/decisions/adr-0008-rotazione-e-policy-di-facing.md` — la rotazione come **capacità del personaggio**, il facing durante i micro-step, le policy dichiarative
- `docs/decisions/RT_PDR_00_Decision_Log.md` — **D-020**, il facing cambia più volte dentro il round · **D-060**, il modello attuale · **D-126**, i sei lati come primitiva semantica
- `docs/OPEN_DECISIONS.md` — le **nove** domande ancora aperte (`FAC-3`, `FAC-5`…`FAC-9`, `FAC-12`…`FAC-14`)

---

## Per sviluppatori

Le nove domande aperte, quali parti di ADR-0005 sono superate, perché il cono a 120° e i tre lati
frontali non sono intercambiabili, e la fotografia datata della copertura scenari: la scheda tecnica è
[[Facing e direzionalità (scheda dati)|facing-e-direzionalita-scheda-dati]], ed è un documento
**separato per scelta**. Questa pagina risponde a «cosa decido in partita»; quella risponde a «qual è
il modello, e chi ne è owner».
