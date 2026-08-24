# Come si gioca

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).




## Una partita in una frase

Pianifica contemporaneamente agli avversari, conferma il piano, osserva la Resolution e usa ciò che hai imparato per preparare il round successivo.

## 1. Inizio del round

Il gioco entra in **Planning**. Lo stato pubblico della mappa è visibile e ogni giocatore prepara le decisioni delle proprie unità.

Un piano può comprendere, secondo il personaggio e le regole disponibili:

- azione principale;
- percorso o profilo di movimento;
- facing finale;
- una reazione preparata;
- eventuale azione predittiva;
- fallback quando un bersaglio o un percorso non è più valido.

## 2. Planning simultaneo

Le due squadre pianificano **nello stesso intervallo di tempo**. Non esiste un giro in cui prima agisce A e poi B.

Nel 2v2 della v0.1 il timer massimo di Planning parte da **30 secondi**, ma il giocatore può dichiararsi `Ready` prima.

## 3. Ready e Commit

`Ready` significa «ho terminato il piano». Quando gli intenti vengono **committati**, diventano canonici per quel round.

Da quel punto non si riapre un nuovo Planning durante la Resolution. Le sole scelte live consentite sono piccole decisioni esplicitamente previste da una finestra di reazione.

## 4. Resolution

Il gioco risolve le macro-fasi nell'ordine:

```text
Prep → Dash → Blast → Move
```

- **Prep:** preparazioni, stance e setup che devono esistere prima dello scontro.
- **Dash:** mobilità speciale pre-attacco.
- **Blast:** attacchi, abilità, controllo e interazioni della fase offensiva.
- **Move:** movimento normale, sempre dopo il Blast.

## 5. Cleanup

Alla fine del round vengono gestiti gli effetti di fine round, scadenze, cooldown, KO e aggiornamenti necessari prima del Planning successivo.

## 6. Fine della partita

Una partita può terminare per:

- eliminazione della squadra avversaria;
- condizione dell'obiettivo;
- raggiungimento del `RoundLimit` previsto dal formato/scenario.

## Cosa vedi a schermo

L'interfaccia è divisa in due strati, e la divisione conta perché rispondono a domande diverse.

**Sopra la mappa** — ancorato alle unità e alle celle: la barra di salute, scudo ed energia sopra ogni unità
viva, il percorso che stai tracciando, la traiettoria del Dash, l'area colpita da un attacco, l'avviso
quando un **alleato** finisce dentro quell'area, e l'intento dichiarato dei tuoi compagni. Risponde a
«cosa succede *lì*».

**Ai bordi dello schermo** — il round corrente sul limite del formato, la fase, il timer di Planning e, in
Resolution, quale fase si sta riproducendo. Risponde a «a che punto siamo».

Il **centro resta libero**: la mappa è la vista principale e nessun pannello la copre.

### Quello che manca

Oggi non c'è un pannello che riassuma il **piano dell'unità selezionata** nei suoi tre slot — movimento,
azione principale, reazione — e non c'è un elenco laterale della squadra: la salute si legge solo dalla
barra sopra ciascuna unità.




> Riguarda **solo** questo paragrafo: tutto ciò che è descritto sopra **esiste già ed è giocabile**.

## La regola mentale più importante

Non chiederti soltanto:

> «Qual è la mia azione migliore?»

Chiediti:

> «Quando questa azione risolverà, dove saranno tutti gli altri?»

## Stato di sviluppo

Quanto di questa pagina il gioco esegue davvero. ⛔ **Non è più generato**: il Feature Registry che
produceva questi blocchi è stato rimosso il 2026-08-21, quindi da qui in poi si corregge **a mano** —
e ogni blocco porta la data a cui è fermo.


> ⛔ **Fotografia ferma al 2026-08-14** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-TACTICAL-CAMERA` · Release: `v0.1` · Roadmap: `E11.1`  
> Stato: **IMPLEMENTING** · Gate: `2/6`  
> Scenario: `—`  
> Verificato il `2026-08-14` su `a330ba79`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-PLANNING` · Release: `v0.1` · Roadmap: `E11.1`  
> Stato: **RELEASE_READY** · Gate: `6/7`  
> Scenario: `Movement.SwapRejectedByPlanning`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-ACTION-GHOSTS` · Release: `v0.1` · Roadmap: `E11.5, E11.6`  
> Stato: **SPECIFIED** · Gate: `1/8`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-18** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-CERTAINTY` · Release: `v0.1` · Roadmap: `E11.2`  
> Stato: **IMPLEMENTING** · Gate: `3/8`  
> Scenario: `—`  
> Verificato il `2026-08-18` su `0accdd4`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-NET-PRIVATE-PLANNING` · Release: `v0.1` · Roadmap: `E5.4`  
> Stato: **TESTABLE** · Gate: `5/8`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`


I due blocchi che seguono descrivono il **puntatore** e lo **Screen HUD**, citati nel corpo della pagina.
Stavano accanto ai rispettivi paragrafi: sono stati portati qui, dove la pagina dichiara di tenere lo stato.
Lo Screen HUD è `CP 11.7`, la terna degli slot `CP 11.1`.

> ⛔ **Fotografia ferma al 2026-08-13** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-POINTER-INTERACTION` · Release: `v0.1` · Roadmap: `E11.8`  
> Stato: **IMPLEMENTING** · Gate: `1/8`  
> Scenario: `Visual.UI.SelectMoveCancel (pianificato)`  
> Verificato il `2026-08-13` su `80e10a1d`


> ⛔ **Fotografia ferma al 2026-08-13** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-SCREEN-HUD` · Release: `v0.1` · Roadmap: `E11.7`  
> Stato: **IMPLEMENTING** · Gate: `1/7`  
> Scenario: `—`  
> Verificato il `2026-08-13` su `7afe6264`


## Fonti normative

- `docs/gameplay/spec-sequenza-turno.md`
- `docs/gameplay/spec-durata-partita-e-scala-mappe.md`
- `docs/product/piano-canonico-mvp.md`
