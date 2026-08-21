# L'avversario controllato dal gioco

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

Nella v0.1 giochi **contro il bot**: non c'è multiplayer. Vale la pena sapere come ragiona, perché il gioco è a
informazione incompleta e la prima domanda di ogni giocatore è sempre la stessa — *sta barando?*

## Il bot non vede più di te

Il bot gioca con le stesse regole di percezione degli altri. Non legge le posizioni che non ha osservato, non
conosce i tuoi intenti prima della risoluzione e non consulta lo stato nascosto della partita per decidere.

Questa non è una gentilezza: è un vincolo di progetto. Un avversario che conosce l'informazione che ti è
nascosta renderebbe inutili proprio i sistemi su cui il gioco è costruito — linea di vista, rumore, memoria
dell'ultima posizione nota.

Quando il bot sembra «indovinare» dove sei, di solito ha fatto una di queste cose:

- ti ha **visto** in un round precedente e sta agendo sull'ultima posizione nota;
- ti ha **sentito**: azioni rumorose lasciano una traccia percepibile;
- non sta cercando te ma un **obiettivo**, e tu sei sulla strada.

### Come si dimostra che non bara

Perché è una promessa che nessuno può verificare guardando la partita. Leggere il registro del turno
**non basta**: mostra che cosa il bot ha fatto, non che cosa avrebbe potuto sapere.

La prova è un esperimento, e ha una forma sola:

```text
stessa conoscenza di squadra  +  verità nascosta A   →   decisione X
stessa conoscenza di squadra  +  verità nascosta B   →   decisione X
```

Si cambia **solo ciò che il bot non dovrebbe vedere** e si controlla che la decisione non si muova.
Se cambia, ha guardato.

Ne discende una conseguenza che vale la pena avere in mente quando lo inganni: **se un'esca è
indistinguibile per la tua squadra, lo è anche per lui.** Il bot non ha un canale privato per capire
che quel rumore era finto.

E la sua conoscenza è graduata come la tua: di un nemico che vede conosce cella e condizione; di uno
che ha solo sentito o ricordato conosce **la cella e basta**, non il suo stato attuale; di uno che non
ha modo di conoscere non riceve nulla — non un dato oscurato, proprio nulla.

### Niente dadi, e niente cronometro

La determinatezza non è solo «nessun numero casuale». È anche che **il tempo non decide**:

```text
✅  valuta al massimo N obiettivi, N candidati, N piani
❌  pensa per 100 millisecondi
❌  pensa finché c'è tempo nel frame
```

Un limite a tempo produrrebbe partite diverse su computer diversi, e un replay che non corrisponde
alla partita che rappresenta. I limiti sono **contati**, non cronometrati.

## Come decide

Il bot valuta le opzioni legali che ha e assegna a ciascuna un punteggio: quanto avvicina a un obiettivo,
quanto espone a una minaccia nota, se un bersaglio è eliminabile adesso. Poi sceglie il punteggio più alto.

Dal 12 agosto guarda anche **da che parte si guarda**, e la conseguenza si vede al tavolo: se gli offri il
fianco o le spalle, la tua copertura non ti protegge da lì — e lui lo sa, quindi preferisce colpirti da quel
lato. Vale in tutte e due le direzioni: evita anche di raggiungere una cella coperta *arrivandoci* di spalle,
perché la copertura che quella cella gli offrirebbe la butterebbe via voltandosi.

Una cosa che non fa, e conviene saperla: non prevede che tu ti giri. Legge l'orientamento come è all'inizio
del turno, lo stesso che vedi tu. Se attacchi qualcuno ti volti verso di lui, e il fianco che il bot aveva
puntato può non esserci più quando il colpo parte. Il vantaggio gli resta soprattutto quando sei impegnato
con un altro.

Non simula la partita in avanti e non costruisce un modello di te come giocatore. Fa una valutazione della
situazione presente, con criteri dichiarati.

Due conseguenze pratiche:

- **È prevedibile, e va bene così.** Se capisci cosa premia, puoi ingannarlo: lasciare una via apparentemente
  conveniente che porta in un campo di tiro funziona.
- **A parità di situazione fa la stessa cosa.** Il gioco è deterministico, e in un senso più forte di quanto
  si dica di solito: non c'è un generatore di numeri casuali da tenere a bada con un seme. Non ci sono dadi.
  Stesso stato, stessa partita. Se ripeti un turno e l'esito cambia, è un difetto — vale la pena segnalarlo.

## Cosa non fa ancora

Il bot della v0.1 coordina la squadra in modo elementare: evita di ostacolarsi e di colpirsi, ma non costruisce
giocate a due come faresti tu con un compagno umano. Non tiene una mappa di probabilità su dove *potresti*
essere, e non adatta il proprio stile al tuo.

> 🔴 **E su mappe con molti ostacoli può restare fermo.** È un difetto noto — issue `#1088` — e la
> catena che lo produce è tutta leggibile:
>
> ```text
> l'occlusione gli nasconde il nemico
>   → l'elenco dei nemici che conosce è vuoto
>   → nessuna azione d'attacco è candidata
>   → nessun incentivo ad avvicinarsi
>   → a parità di punteggio: resta dov'è
> ```
>
> L'esito è una partita che arriva al limite dei round **senza un solo scontro**, e finisce in
> pareggio. Non è il bot che «gioca difensivo»: è la sua onestà informativa che, senza un motivo per
> muoversi, non gliene inventa uno.
>
> Ha una conseguenza anche per chi misura il gioco: **una partita bot contro bot non è una prova
> rappresentativa della durata di un match** finché quel difetto è aperto. Dodici round di stallo non
> sono un dato di bilanciamento.

Sono cose previste per le versioni successive, non promesse mancate della v0.1.

Vale la pena sapere **con quali vincoli** arriveranno, perché sono già decisi:

> 🟡 Da un consolidamento vault del 2026-08-20, archiviato in
> `refactor-tactics-main.vault/docs/_consumati/`.

**Ipotizzare non è sapere.** Il bot potrà ordinare le celle in cui ritiene più plausibile che tu sia —
ma un'ipotesi **non promuove mai** un nemico a «visto». E le celle plausibili si ricavano dal grafo e
da quanto potevi realisticamente muoverti: non da un cerchio disegnato attorno all'ultima posizione
nota. Se apri una porta o ne crolla una, le ipotesi diventate impossibili decadono.

**Una minaccia non localizzata resta diffusa.** Un nemico che il bot non sa dove sia non diventa una
cella «più probabile» trattata come se fosse vera: la pressione si spalma, non si concentra su una
supposizione travestita da fatto.

**Cercare informazione sarà una mossa.** Un'azione potrà valere perché **riduce l'incertezza** —
guardare un settore, raggiungere un punto con visuale, verificare un ultimo contatto vicino
all'obiettivo — e non solo perché fa danno. Con il vincolo che rende la cosa onesta: **quanto vale
guardare si calcola sulla forma dell'incertezza, mai sul contenuto che verrebbe rivelato.**

E quando arriveranno i livelli di difficoltà, arriveranno con un vincolo già deciso: **un bot più difficile
ragiona di più, non sa di più.** Valuta più opzioni, guarda più avanti, rischia in modo diverso. Non riceve
salute o danno in regalo, e soprattutto non riceve informazioni che tu non hai — perché sarebbe il modo più
economico di rendere un avversario «forte», e renderebbe falsa la prima frase di questa pagina.

## Se il bot fa una mossa che non capisci

Non è detto che abbia sbagliato: spesso l'obiettivo pesa più di quanto sembri dal tuo punto di vista. Il gioco
può mostrare **perché** ha scelto una cella invece di un'altra, voce per voce del punteggio. È lo stesso
strumento che usiamo per verificare che non stia barando.

---

Vedi anche: [[Visibilità, rumore e informazione|visibilita-rumore-e-informazione]] ·
[[Obiettivi e fine partita|obiettivi-e-fine-partita]] · [[Come si gioca|come-si-gioca]]

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-12** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-BOT-FAIRNESS` · Release: `v0.1` · Roadmap: `E13.5`  
> Stato: **TESTABLE** · Gate: `3/7`  
> Scenario: `Spec.Bot.HiddenEnemyFairness`  
> Verificato il `2026-08-12` su `f963a689`



> ⛔ **Fotografia ferma al 2026-08-11** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-BOT-BELIEF` · Release: `v0.3` · Roadmap: `E27`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Bot.BeliefDoesNotBecomeKnowledge (pianificato)`  
> Verificato il `2026-08-11` su `eb3cc42`



> ⛔ **Fotografia ferma al 2026-08-11** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-BOT-PREDICTIVE` · Release: `v0.3` · Roadmap: `E28`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Bot.RobustPlanSurvivesFlank (pianificato)`  
> Verificato il `2026-08-11` su `eb3cc42`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-BOT-BASE` · Release: `v0.1` · Roadmap: `E2.6`  
> Stato: **RELEASE_READY** · Gate: `7/8`  
> Scenario: `RT_Showcase_Relay_v01`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-11** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-BOT-TACTICAL` · Release: `v0.2` · Roadmap: `E26`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Bot.TeamPlanRejectsHardConflict (pianificato)`  
> Verificato il `2026-08-11` su `eb3cc42`

