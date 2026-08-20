# Reazioni, Overwatch e predizione

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

![Reazioni e decision boundary: Overwatch, Fast Reaction a 3 secondi, trigger predittivi e commit](images/wiki/core/04_reazioni-decision-boundary.png)

> Nella figura «HOLD / COMMIT» accosta due cose diverse: il **Commit** chiude il piano a fine Planning,
> mentre `HOLD` è la risposta di default quando una finestra scade. Il testo qui sotto è quello valido.

## In breve

Reagire vuol dire **decidere in un momento diverso**, e i momenti sono tre: prepari la risposta in
pianificazione e parte da sola; scegli dal vivo mentre il turno si risolve; oppure decidi tutto in
anticipo e scommetti su dove sarà l'avversario. Il Reaction Clash è il caso in cui la scelta dal vivo
la fate **in due, in cieco**.

L'Overwatch è la reazione che incontrerai più spesso: costa l'azione principale, e se nessuno entra
nella tua linea l'hai spesa per niente.

## Tre concetti diversi

### Prepared Reaction

La prepari durante il Planning. Quando il trigger avviene, la risposta è già determinata oppure esiste una sola risposta legale. Non richiede una nuova scelta live.

Esempio: un'interposizione che devia un attacco verso il difensore.

### Fast Reaction

È una scelta **live** provocata da un evento esterno durante la Resolution.

Esempio tipico: Overwatch con `FIRE` oppure `HOLD`.

### Reaction Clash

È una Fast Reaction in cui **entrambi** avete una scelta che conta. Scegliete **in cieco**, nello stesso
istante, e il gioco rivela le due scelte insieme.

Serve a rendere giocabili bluff, lettura dell'avversario e bait: non «chi ha i numeri più alti», ma chi legge
meglio l'altro.

> Non ogni attacco apre un confronto. Se una delle due risposte è di fatto obbligata, non c'è niente da
> leggere e la reazione si risolve da sola.

### Predictive Action

È decisa **interamente nel Planning** e risolve più tardi. Non ricevi nuova informazione quando arriva il momento di risolverla.

È la vera scommessa del tipo:

> «Penso che entrerai proprio lì.»

![Modello decisionale unificato: Opportunity, Commit, Resolution, Effect e dove si applica a ciascun tipo di azione](images/wiki/gameplay/13_opportunity-commit-resolution-effect.png)

Lo stesso schema `Opportunity → Commit → Resolution → Effect` copre azione normale, azione ritardata,
Predictive Action e reazione: cambia **quando** avviene il commit, non la struttura.

## Overwatch

Overwatch è una postura/comando disponibile come concetto a tutti, ma ogni personaggio può avere un profilo diverso per area, trigger e risposta.

La scelta fondamentale è:

```text
Attack  OPPURE  Ability  OPPURE  Overwatch
```

Se prepari Overwatch e nessuno attiva il trigger, hai perso quell'opportunità offensiva. È intenzionale: la previsione deve avere un costo.

## Quando si apre una finestra

Il modello usa il numero di risposte legali:

- **0–1 risposta:** commit immediato, nessuna pausa;
- **2+ risposte:** può aprirsi un decision boundary.

Per la baseline di Overwatch:

- finestra: **3,0 s**;
- `Timeout → HOLD`;
- `HOLD` non consuma automaticamente la charge;
- trigger simultanei dello stesso micro-step vengono aggregati in una sola opportunity;
- niente interrupt annidati nella v0.1.

### Decidere prima, per non decidere dopo

Puoi porre una **condizione** alla reazione mentre pianifichi: *«spara solo se il bersaglio è al 50% di salute
o meno»*. Non è un'impostazione a parte, ed è la ragione per cui vale la pena conoscerla: la condizione
**toglie risposte** dall'elenco di quelle legali prima che ti venga chiesto qualcosa.

Se dopo averla applicata resta una sola risposta possibile, la finestra **non si apre affatto** — il gioco
committa da solo e la partita non si ferma. Chi dichiara bene le proprie condizioni viene interrotto meno, e
non perde nulla in potere: le stesse cose sarebbero successe, senza la pausa.

La v0.1 ammette una sola condizione — la soglia di salute del bersaglio — ed è una scelta deliberata: poche e
leggibili. Un elenco lungo trasformerebbe la pianificazione in programmazione, e la finestra di reazione
tornerebbe a essere il posto dove si decide davvero, solo con più passaggi.

> Come per il resto di questa pagina, la condizione fa parte del modello ma non è ancora esercitabile in una
> partita: arriva con la finestra live.

## La tua riserva di tempo

Le decisioni live sono brevi, ma sono tante: una catena di finestre può allungare la partita più di quanto
valga. Per questo ogni giocatore ha una **riserva di tempo** che vale per tutto il match e che tutte le
finestre condividono.

Funziona così:

- **rispondi subito** e non consumi nulla: c'è un margine iniziale, pensato per accorgerti che la finestra si
  è aperta e leggere le opzioni;
- **ci pensi più a lungo** e consumi il tempo oltre quel margine;
- **lasci scadere** e paghi la finestra intera — è il costo più alto possibile.

L'ultima riga è la più importante da capire: se vuoi tenere l'Overwatch armato, **premi `HOLD`**. Lasciar
scadere dà lo stesso risultato ma ti costa tutta la finestra, perché il gioco non distingue chi ha scelto di
aspettare da chi non c'era. Il fallback è sempre preselezionato: confermarlo è un tasto solo.

Quando la riserva finisce non perdi le tue opzioni — restano tutte legali. Perdi il tempo *in più*: le
finestre successive ti lasciano solo un margine molto breve, poi si applica la risposta di default.

> La riserva è **tua e privata**: non vedi quella degli avversari e loro non vedono la tua. Non è una svista —
> vedere quanto tempo ha speso un altro giocatore direbbe quando ha deciso, e quello è esattamente ciò che le
> scelte in cieco esistono per nascondere.

> ⏳ I valori — quanto dura la riserva, quanto è ampio il margine iniziale — sono **baseline di playtest**, non
> numeri definitivi. La riserva iniziale non è un numero fisso: si ricava dalla lunghezza del formato, quindi
> una partita più lunga ne ha di più.

### E se comandi più di un personaggio

Alcuni formati possono assegnarti **due unità** invece di una. Non è il caso della prima versione, dove ne
comandi una sola per volta, ma la regola c'è già ed è breve:

- la **riserva cresce**, perché ti verranno poste più domande nello stesso turno, e cresce anche il margine
  iniziale di ogni finestra;
- la **singola finestra non si allunga mai**. Comandare due personaggi non ti dà più secondi per rispondere a
  una domanda: te ne dà di più *in totale*.

La seconda riga è deliberata. Allungare la finestra allungherebbe la risoluzione per tutti, a ogni domanda —
cioè renderebbe peggiore proprio il problema che la riserva esiste per contenere.

## Decidere in anticipo: la risposta preferita

> Come il resto di questa pagina, fa parte del modello e **non è ancora esercitabile in una partita**: arriva
> con la finestra live.

Il fallback preselezionato ti fa confermare **il default** con un tasto. La risposta preferita ti fa
preselezionare **quello che vuoi tu**.

Quando prepari una reazione in pianificazione puoi dichiarare quale risposta preferiresti dare, se la finestra
si aprirà. Al momento della domanda:

```
REACTION
> FIRE <        ← la tua preferita, ancora legale: è già selezionata
  HOLD
[CONFERMA]      ← un tasto, e spara
```

Se nel frattempo quella risposta non è più legale — il bersaglio è uscito dalle opzioni — la selezione torna a
una scelta sicura, e il gioco te lo dice invece di cambiarla in silenzio.

Tre cose che **non** succedono, e sono la parte importante:

| Cosa non succede | Perché |
|---|---|
| Il timeout **non** applica la preferita | Se lasci scadere si applica sempre la risposta di default, che per l'Overwatch è `HOLD`. Un input mancato non spende una risorsa che non torna indietro — e questo non cambia perché avevi dichiarato una preferenza |
| Vedere `FIRE` selezionato **non** spende la charge | Preselezionato non è confermato: finché non premi, non è successo niente |
| La preferenza **non** ti toglie opzioni | L'elenco delle risposte legali è lo stesso con e senza: la preferenza decide cosa è già evidenziato, non cosa puoi scegliere |

> La tua preferenza è **privata**. L'avversario non la vede, non la deduce dai tempi, e non può accorgersi che
> hai risposto in fretta perché avevi previsto la situazione.

## Irrigidirsi prepara una reazione

`Brace` non è solo «incasso meglio». Prepara il personaggio a **reagire**, e *come* reagisce dipende da lui.

La risposta che hanno tutti è **tenere la posizione**: resti dove sei, incassi meglio e non ti spostano.
Personaggi con un profilo più ricco convertono la stessa preparazione in qualcos'altro — parare, scartare di
lato, far scattare un dispositivo.

> Oggi in partita esiste la risposta base. I profili che ne aggiungono altre arrivano con le finestre di
> reazione.

## Quando due scelte si incontrano

Nel confronto ogni risposta esprime una di tre intenzioni:

| | Cosa fai |
|---|---|
| **Tieni** | mantieni posizione, linea, spazio |
| **Leggi** | anticipi la mossa dell'altro |
| **Sposti** | cambi angolo, geometria, vettore |

E si battono in cerchio, come una morra:

```text
Leggi  batte  Tieni
Tieni  batte  Sposti
Sposti batte  Leggi
```

Il confronto dice solo **chi ha il vantaggio**. *Quanto* vale quel vantaggio lo decide la mossa che hai
scelto: un difensore regge male una sconfitta ma vince poco, un duellante vince molto e perde male.

> ⚠️ Questa grammatica è **in prova**: decisa come proposta da playtestare, non come regola definitiva.
> I nomi delle mosse dei singoli personaggi non sono ancora stabiliti.

Il reveal avviene **allo scadere del tempo**, sempre: nessuno dei due può capire dall'attesa quando l'altro
ha deciso.

## Esempio

Lo scenario che il gioco esegue per questa regola è `Spec.Overwatch.HoldThenFire`, e racconta due
turni con la stessa unità armata.

Wraith arma l'Overwatch e copre un corridoio. Gadget ci entra per primo: la finestra si apre e la
risposta è `HOLD` — l'Overwatch **resta armato** e la charge non si spende. Poi entra Phase, e questa
volta la risposta è `FIRE`: il colpo parte e il movimento di Phase **si tronca nella cella
raggiunta**, invece di proseguire fino a dove era pianificato.

Due domande, due risposte diverse, e alla fine nessuna decisione rimasta in sospeso. È il caso che
mostra la cosa da capire: tenere il fuoco è una **scelta**, non un rinvio.

## Cosa deve ricordare il giocatore

- Se vuoi tenere l'Overwatch armato, **premi `HOLD`**. Lasciar scadere dà lo stesso esito in campo,
  ma ti costa l'intera finestra di riserva: il gioco non distingue chi ha aspettato da chi non c'era.
- **Dichiarare una condizione conviene sempre.** Non ti toglie opzioni: toglie le domande. Se dopo la
  condizione resta una sola risposta legale, la finestra non si apre e la partita non si ferma.
- **Armare l'Overwatch spende l'azione principale.** Se nessuno entra nella tua linea, quel turno non
  hai attaccato — ed è voluto: la previsione deve avere un costo.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-CORE-DECISION-TIME-BANK -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-CORE-DECISION-TIME-BANK` · Release: `v0.1` · Roadmap: `E14.8`  
> Stato: **SPECIFIED** · Gate: `1/10`  
> Scenario: `Spec.TimeBank.GraceDoesNotDrain (pianificato)`  
> Le **regole** sono decise (2026-08-09); i **valori** restano baseline di playtest. La Wiki non deve pubblicarli come definitivi finché §3.2 non li promuove.  
> Verificato il `2026-08-13` su `0cff74e`

<!-- RT_FEATURE_STATUS:END RT-FEAT-CORE-DECISION-TIME-BANK -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-PROFILE -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-PROFILE` · Release: `v0.1` · Roadmap: `E14.7`  
> Stato: **IMPLEMENTING** · Gate: `1/9`  
> Scenario: `Visual.Combat.BraceReducesEveryHit`  
> `Hold Ground` — la risposta base — funziona gia' in partita; i profili d'eroe che ne dichiarano altre no.  
> Verificato il `2026-08-09` su `ea26c0f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-PROFILE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-CLASH -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-CLASH` · Release: `v0.1` · Roadmap: `E14.7`  
> Stato: **SPECIFIED** · Gate: `1/10`  
> Scenario: `Spec.Clash.ReadBeatsStand`  
> Decisa nella forma (D-048), **non implementata** e con la grammatica ancora in playtest.  
> Verificato il `2026-08-09` su `ea26c0f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-CLASH -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-CORE-DECISION-BOUNDARY -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-CORE-DECISION-BOUNDARY` · Release: `v0.1` · Roadmap: `E14.1, E14.2, E14.3`  
> Stato: **SPECIFIED** · Gate: `1/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-CORE-DECISION-BOUNDARY -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-PREDICTIVE -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-PREDICTIVE` · Release: `v0.1` · Roadmap: `E18.1, E18.2`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Spec.Predictive.WhiffOnEmptyCell`  
> Verificato il `2026-08-10` su `800b83a`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-PREDICTIVE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-PREPARED -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-PREPARED` · Release: `v0.1` · Roadmap: `E5.1, E5.2, E5.3, E5.4, E5.5`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Combat.CounterStrikesBack`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-PREPARED -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-OPPORTUNITY -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-OPPORTUNITY` · Release: `v0.1` · Roadmap: `E14.3`  
> Stato: **IMPLEMENTING** · Gate: `5/10`  
> Scenario: `—`  
> Verificato il `2026-08-15` su `53ec531f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-OPPORTUNITY -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-FAST -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-FAST` · Release: `v0.1` · Roadmap: `E14.5, E14.6`  
> Stato: **TESTABLE** · Gate: `6/10`  
> Scenario: `—`  
> Verificato il `2026-08-15` su `53ec531f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-FAST -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-OVERWATCH -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-OVERWATCH` · Release: `v0.1` · Roadmap: `E14.4`  
> Stato: **TESTABLE** · Gate: `6/10`  
> Scenario: `Spec.Overwatch.HoldThenFire`  
> Le reazioni **preparate** esistono e funzionano in partita; l'**Overwatch interattivo** apre la finestra e la registra nel TurnLog dal 2026-08-14, ma nessun giocatore puo' ancora rispondere: la UI e' CP 14.6.  
> Verificato il `2026-08-16` su `0ecde11b`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-OVERWATCH -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-FAST-ACTION -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-FAST-ACTION` · Release: `v0.1` · Roadmap: `E14.6`  
> Stato: **DESIGNED** · Gate: `0/10`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-FAST-ACTION -->

## Fonti normative

- `docs/gameplay/spec-sequenza-turno.md`
- `docs/gameplay/brief-azioni-generiche-overwatch.md`
- `docs/decisions/adr-0004-finestre-di-reazione.md`
- `docs/gameplay/spec-reaction-clash-e14.md`
- `docs/gameplay/spec-decision-time-bank.md`

---

## Per sviluppatori

Identità dei tipi, cardinalità delle risposte, parametri, contratto di TurnLog e privacy, e cosa
separa una decisione **presa** da una **implementata**: la scheda tecnica è
[[Reazioni (scheda dati)|reazioni-overwatch-e-previsioni-scheda-dati]], ed è un documento **separato
per scelta**. Questa pagina risponde a «cosa decido in partita»; quella risponde a «qual è il modello,
e chi ne è owner».
