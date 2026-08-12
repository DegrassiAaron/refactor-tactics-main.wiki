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

Sono cose previste per le versioni successive, non promesse mancate della v0.1.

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

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-BOT-FAIRNESS -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-BOT-FAIRNESS` · Release: `v0.1` · Roadmap: `E13.5`  
> Stato: **TESTABLE** · Gate: `3/7`  
> Scenario: `Spec.Bot.HiddenEnemyFairness`  
> Verificato il `2026-08-12` su `f963a689`

<!-- RT_FEATURE_STATUS:END RT-FEAT-BOT-FAIRNESS -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-BOT-BELIEF -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-BOT-BELIEF` · Release: `future` · Roadmap: `fuori scope`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Bot.BeliefDoesNotBecomeKnowledge (pianificato)`  
> Verificato il `2026-08-11` su `eb3cc42`

<!-- RT_FEATURE_STATUS:END RT-FEAT-BOT-BELIEF -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-BOT-PREDICTIVE -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-BOT-PREDICTIVE` · Release: `future` · Roadmap: `fuori scope`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Bot.RobustPlanSurvivesFlank (pianificato)`  
> Verificato il `2026-08-11` su `eb3cc42`

<!-- RT_FEATURE_STATUS:END RT-FEAT-BOT-PREDICTIVE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-BOT-BASE -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-BOT-BASE` · Release: `v0.1` · Roadmap: `E2.6`  
> Stato: **RELEASE_READY** · Gate: `7/8`  
> Scenario: `RT_Showcase_Relay_v01`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-BOT-BASE -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-BOT-TACTICAL -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-BOT-TACTICAL` · Release: `v0.2` · Roadmap: `fuori scope`  
> Stato: **DESIGNED** · Gate: `0/8`  
> Scenario: `Spec.Bot.TeamPlanRejectsHardConflict (pianificato)`  
> Verificato il `2026-08-11` su `eb3cc42`

<!-- RT_FEATURE_STATUS:END RT-FEAT-BOT-TACTICAL -->
