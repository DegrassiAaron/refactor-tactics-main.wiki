# Facing e direzionalità

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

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

![Le sei direzioni relative attorno al bersaglio](../images/wiki/gameplay/19_facing-direzione-relativa.png)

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

![Il loop del movimento: passo, aggiornamento del facing, Decision Boundary](../images/wiki/gameplay/18_facing-move-microstep-pivot.png)

Due conseguenze che si leggono nel diagramma: un passo **bloccato** non ti gira — se provi a entrare dove non
puoi, resti come sei — e la correzione finale avviene **dopo** l'ultimo passo, quindi non cambia
retroattivamente il lato che hai offerto a metà strada.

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

![Il ciclo di vita del facing, dal planning alla persistenza](../images/wiki/gameplay/17_facing-lifecycle-turno.png)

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

![Chi vede cosa: intent team-only, stato pubblico, last-known](../images/wiki/gameplay/22_facing-privacy-team-only.png)

Se un nemico esce dalla tua linea di vista, l'ultimo orientamento che gli hai visto resta come **ricordo**: non
si aggiorna di nascosto mentre non lo vedi.

## Cosa non è ancora deciso

Alcune domande sono aperte e questa pagina non deve inventarne la risposta:

- se una **reazione** possa girare chi reagisce;
- se `Interact` richieda di essere già rivolti verso l'oggetto oppure ti ci giri;
- se **stati alterati** o **terreni** (ghiaccio, condotti) possano limitare la rotazione;
- se `Brace` debba proteggere **solo di fronte** invece che da ogni lato (oggi protegge da ogni lato);
- se girarsi **costi** punti movimento, o resti soltanto un tetto di quanto puoi ruotare (oggi è un tetto, e
  ruotare fin lì è gratis);
- da dove «arriva» un colpo che **non parte da una casella**: una traiettoria, il centro di un'esplosione;
- se **girare a forza** un avversario debba diventare un effetto a catalogo, come spingerlo o tirarlo.

> **Deciso il 2026-08-10**: «personaggi diversi si girano di più o di meno l'uno dall'altro» era una domanda
> aperta, e la risposta è **sì**. La rotazione dipende ora da **chi sei**, non solo da come ti sei mosso —
> vedi la tabella degli step qui sopra.

> **Deciso il 2026-08-13**: «il facing è fatto di sei lati, o di una banda frontale unica?» era aperta, e la
> risposta è **sei lati**, con gli archi scelti dalla singola abilità. La geometria di difesa, vista e
> Overwatch **non cambia** — vedi la sezione *Arco frontale*.

## Che cosa il gioco esegue già, e che cosa no

**Il facing è attivo nella build**: deriva dal movimento, un'azione con bersaglio ti orienta prima di
risolvere, e un colpo che arriva fuori dall'arco frontale annulla davvero copertura e `Guard`. Nove scenari
eseguibili lo verificano, e il facing finisce in snapshot, TurnLog e hash del replay.

Quello che **manca** non è la regola, è il modo di usarla e di vederla:

- non c'è ancora un **input** per scegliere la rotazione dichiarata restando fermi: la regola esiste, ma
  nessun comando la produce;
- la HUD non **mostra** l'arco frontale, quindi devi dedurre da dove sei protetto invece di vederlo.

> ⚠️ Questa sezione diceva fino al 2026-08-13 che la meccanica non era implementata e che la Wiki non doveva
> far credere il contrario. Era vera quando è stata scritta e ha smesso di esserlo con la chiusura di **E16**
> il 2026-08-09, senza che nessuno la aggiornasse.

## Copertura degli scenari — fotografia del 2026-08-13

![Mappa di copertura degli scenari del facing](../images/wiki/technical/23_facing-scenario-coverage-snapshot.png)

> 🔴 **Questa immagine è una fotografia datata, non un cruscotto.** È stata disegnata il 2026-08-13 e
> conteneva **già allora** due righe superate: dà per «da fare» uno scenario sul percorso curvo che **esiste**
> da quel giorno, e segna come «in lavorazione» un checkpoint dell'Overwatch che era **già chiuso**. I colori
> della sua legenda sono suoi e non corrispondono agli stati usati dal registro delle feature.
>
> Lo stato vivo è la tabella qui sotto e la pagina [Stato delle feature](../Stato-delle-feature.md), che sono
> **generate** dal repository. Se le due cose divergono, ha ragione la tabella.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-MAP-FACING -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-MAP-FACING` · Release: `v0.1` · Roadmap: `E16.1, E16.2`  
> Stato: **IMPLEMENTING** · Gate: `6/10`  
> Scenario: `Spec.Facing.RearHitOnCoverIsTraced`  
> I pezzi che mancano li porta: `RT-FEAT-UI-PLANNING`  
> Il facing e' **stato di gioco autorevole** e il turno lo esegue: deriva dal movimento, un'azione con bersaglio riorienta prima di risolvere, e la difesa direzionale lo legge. Restano scoperti l'**input** della rotazione dichiarata (#291) e l'**indicatore in HUD** dell'arco frontale: la regola c'e', il modo di sceglierla e di vederla no.  
> Verificato il `2026-08-13` su `83fb5ee9`

<!-- RT_FEATURE_STATUS:END RT-FEAT-MAP-FACING -->

## Fonti normative

- `docs/decisions/adr-0005-orientamento.md` — decisione, con l'emendamento §2-bis · ⚠️ §1 e §3 **superate**
- `docs/decisions/adr-0008-rotazione-e-policy-di-facing.md` — la rotazione come **capacità del personaggio**, il facing durante i micro-step, le policy dichiarative
- `docs/decisions/RT_PDR_00_Decision_Log.md` — **D-020**, il facing cambia più volte dentro il round · **D-060**, il modello attuale · **D-126**, i sei lati come primitiva semantica
- `docs/OPEN_DECISIONS.md` — le **nove** domande ancora aperte (`FAC-3`, `FAC-5`…`FAC-9`, `FAC-12`…`FAC-14`)
