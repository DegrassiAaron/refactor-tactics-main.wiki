# Azioni e movimento

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

![Le azioni di base disponibili a ogni eroe, con la relativa fase di risoluzione](images/wiki/core/03_azioni-universali-dash.png)

> **Due avvertenze sulla figura.** Mostra `Dash` fra le azioni di base: `Dash` è invece una **mobilità
> speciale**, con cooldown, non una fondamentale garantita a ogni eroe. E accorpa `Brace / Guard` in una
> sola voce: sono **due azioni distinte**. Fa testo l'elenco qui sotto.

## In breve

Ogni turno ti dà **un movimento, un'azione principale e una reazione**. Non sono punti da spendere:
sono posti da occupare, e due azioni leggere non valgono una pesante. Per questo la domanda vera non è
*quanto* posso fare, ma **quando mi muovo** — schivo e sparo, oppure sparo e mi riparo.

Se un'azione ti è vietata, guarda **quale** limite te la sta vietando: lo slot, i punti movimento, la
rotazione o la ricarica sono quattro cose diverse e portano a quattro mosse diverse.

## Le azioni generiche

La grammatica comune del gioco è di **sette** voci:

```text
Wait · Move · BasicAttack · Guard · Brace · Interact · Overwatch
```

Il kit di un personaggio aggiunge abilità specifiche sopra questa base.

### Wait

Rinunci a un'azione offensiva. Può comunque avere senso per mantenere posizione, facing o preparazioni consentite.

### Basic Attack

L'attacco base del personaggio. Danno, range, forma **e ciò che lascia sul bersaglio** dipendono dall'eroe.

È il comando più usato del gioco, ed è anche quello che si capisce peggio: «attacco base» suona come
«l'abilità debole di riserva». Non lo è. È una **categoria universale** — stessa fase, stesso posto
nell'economia del turno — a cui ogni personaggio dà un ruolo diverso.

I ruoli sono quattro, e sapere quale ha in mano cambia come si gioca:

| Ruolo | Che cosa vuol dire | Chi lo ha in v0.1 |
|---|---|---|
| **Arma primaria** | Lo userai spesso: è una parte vera della tua pressione, e il resto del kit serve a creare le occasioni in cui conviene premerlo | [[Wraith\|wraith]] |
| **Motore** | Non conta solo per il danno: alimenta o prepara una meccanica del personaggio | [[Gadget\|gadget]] — *in v0.1 il motore elettrico passa dalle sue abilità, non dall'attacco base* |
| **Preparazione** | Il danno è basso di proposito: serve a creare la condizione che qualcun altro sfrutta | [[Phase\|phase]] — applica `Wet`, e la scarica di Gadget vale di più su un bersaglio bagnato |
| **Utilità / emergenza** | Danno modesto, ma resta la mossa giusta in situazioni precise: finire un bersaglio, rallentare chi passa, rispondere senza spendere niente | [[Riktor\|riktor]] — applica `Slow` |

**Danno basso non significa pulsante finto.** È la regola di design che tiene insieme le quattro famiglie: se
l'attacco base di un personaggio è *sempre* la scelta sbagliata, è il profilo a essere rotto, non il
giocatore ad avere torto. Ogni scheda personaggio dichiara quando il suo attacco base è corretto, quando non
lo è, e che counterplay esiste — nella sezione *Profilo di attacco base*.

Il rovescio vale altrettanto: un attacco base **forte** non autorizza a ignorare il resto del kit. Riktor
faceva 24 danni fino al 2026-08-09, cioè più di chiunque altro, e quel numero contraddiceva tutto ciò che
l'eroe è.

> La regola sta in **ADR-0007**; i numeri stanno nel **catalogo eroi**. Questa pagina non è la fonte né
> dell'una né degli altri: se divergono, hanno ragione loro.

### Interact

Interazione con elementi della mappa come porte, console, ponti o obiettivi quando le relative regole lo permettono.

### Guard

Guardia: riduce di **15** il primo danno diretto ricevuto e regge una spinta di 1 cella. La riduzione vale
solo contro ciò che arriva nell'arco frontale — vedi [[Facing e direzionalità|facing-e-direzionalita]].

### Brace

Ti irrigidisci. Ogni colpo diretto del turno fa **10 danni in meno** — non solo il primo — e la **prima** spinta non ti sposta, a qualsiasi distanza. In cambio rinunci al movimento volontario.

A differenza di `Guard`, `Brace` protegge la **persona** e non un lato: regge anche da dietro.

> ℹ️ **Come scegliere fra Guard e Brace.**
> `Guard` è la difesa del **primo colpo**: toglie di più, ma una volta sola. `Brace` è la difesa dei **colpi
> ripetuti**: toglie di meno, su ognuno. Su un colpo solo `Guard` è avanti di 5 danni; da due colpi in su
> `Brace` recupera e passa avanti.
>
> ⚔️ **E sullo spostamento la differenza c'è, da oggi.** La variante d'arma **Impact** porta la spinta di
> [[Phase\|phase]] da una cella a **due**, e a quella distanza `Guard` **cede** mentre `Brace` **regge**: è la
> situazione in cui la seconda mostra il proprio mestiere. Chi non monta Impact spinge di una cella sola, e
> lì le due difese danno lo stesso esito sullo spostamento — la scelta torna a giocarsi sul danno.
>
> 🔵 **Aggiornato il 2026-08-16, e questo riquadro ha detto il falso in due modi opposti prima di
> assestarsi.** Diceva che il confine fra le due difese era «una domanda aperta»: non lo è più, la scelta
> di design è stata presa e le due restano come sono, senza cambiare un numero. Poi una prima correzione
> ha detto che la spinta forte **c'era già**, perché Impact è il default di Phase — vero nel catalogo e
> falso in partita. Poi una seconda ha scritto che l'equipaggiamento non veniva assegnato «a nessuno in
> partita», che era vero **quel giorno** e ha smesso di esserlo nello stesso: da `#1054` il gioco monta i
> default d'equipaggiamento all'ingresso in campo, quindi Phase entra con Impact e la spinta di due celle
> è quella che il giocatore vede davvero.
>
> ⏳ **Un limite resta, ed è dichiarato**: due eroi su quattro — [[Gadget\|gadget]] e [[Wraith\|wraith]] — entrano ancora
> **senza** equipaggiamento, perché il gadget che il catalogo assegna loro non esiste in v0.1 (uno è un
> effetto passivo che il motore non sa ancora esprimere, l'altro dipende dalla conoscenza parziale). Non
> gli è stato dato un ripiego: meglio una lacuna visibile di un default che nessuno ha scelto.

### Move

Il movimento normale segue un percorso e risolve **dopo il Blast**.

### Overwatch

Rinunci all'azione offensiva immediata per sorvegliare un'area o un trigger e reagire se la previsione si verifica.

## Quanto puoi fare in un turno

Ogni unità ha **un movimento, un'azione principale e una reazione**. Non è un punteggio da spendere: è una
domanda di *posti occupati*. Guardia e attacco non stanno insieme perché sono la stessa cosa — l'azione
principale — non perché il totale sfori.

Quello che scegli davvero è **quando** ti muovi:

- **schivo e sparo** — mobilità rapida prima, colpo dopo;
- **sparo e muovo** — colpo prima, movimento normale dopo, per ripararti.

Nessuna delle due domina l'altra. Ed è il motivo per cui uno scatto **non** ti toglie l'azione: ti toglie il
movimento.

Sono **quattro** limiti che rispondono a domande diverse, e non si convertono l'uno nell'altro:

| Limite | Domanda |
|---|---|
| slot | *cosa posso fare?* |
| punti movimento | *fin dove arrivo?* |
| capacità di rotazione | *con quale orientamento ci arrivo?* |
| ricarica e risorsa | *ogni quanto posso ripeterlo?* |

Se un'azione ti è vietata, il gioco deve dirti **quale** dei quattro te la sta vietando: «slot occupato» e
«non ancora ricaricata» portano a due mosse diverse.

![Action economy: un movimento, una principale, una reazione, e Wait che non occupa nessuno slot; i quattro budget indipendenti, fase diversa da slot, piani legali e illegali, drawback invece di costo](images/wiki/technical/45_action-economy.png)

> 📌 **La stessa cosa detta con i nomi tecnici.** `VIS-3` · v1.0 · 23 agosto 2026, e si autodichiara
> `CURRENT CANON` accanto a `IMPL. DEBT`. Se questa sezione ti basta, la figura non aggiunge regole:
> aggiunge i nomi con cui le stesse regole compaiono nel codice e nei documenti. Il dettaglio, con gli
> owner riga per riga, sta nella [[scheda dati|azioni-e-movimento-scheda-dati]].
>
> **Verificata contro `Source/` e contro gli owner doc**: `Sprint 8 MP`, `Withdraw 2 MP`, `Move 5 MP`
> — e `Sneak` senza valore, che è il buco già registrato come `AE-5`. `Charge` sulla principale,
> `Brace` che si radica da sé, `Sprint` che rinuncia alla reazione: sono le quattro forme di drawback
> di questa pagina.
>
> ⚠️ **Il riquadro in fondo dichiara un debito vero.** `Sprint` è canonicamente un profilo della
> famiglia `Move` e deve risolvere dopo il `Blast`; nel codice risolve ancora prima, come movimento
> rapido. È `D-116`, ed è aperto.

> 🔜 **In arrivo nella v0.2 — i limiti diventeranno cinque.** Oggi i punti movimento rispondono da soli a
> *«fin dove arrivo?»*, e per questo il terreno accidentato e la distanza si mangiano lo stesso numero.
> [D-117](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/decisions/RT_PDR_00_Decision_Log.md)
> li separa: i **passi** diranno quanto lontano si arriva, i **punti movimento** quanta asperità si assorbe —
> il terreno normale non ne costerà nessuno, il difficile e le rampe sì.
>
> Serve a rendere possibile una cosa che oggi non si può dire: che qualcosa ti renda **indifferente al
> terreno rotto** senza renderti più veloce. E il rovescio: che un'azione impegnativa ti faccia **pagare il
> terreno** che prima attraversavi gratis, invece di toglierti strada.
>
> Non è ancora nel gioco: i numeri sono provvisori e il loro banco di prova è il playtest.

## Perché un'azione forte non è sempre la scelta giusta

Gli slot non hanno una grandezza: **due azioni leggere non valgono una pesante**, e non c'è modo di
comprarne una grossa spendendo di più. Il che lascia una domanda ovvia — se attacco pesante e attacco di
precisione occupano lo stesso posto, perché non scegliere sempre il pesante?

Perché **un'azione forte porta uno svantaggio dichiarato**. Non è nascosto e non è casuale: è scritto
sull'azione, e lo vedi prima di sceglierla.

| Se scegli | Guadagni | Paghi |
|---|---|---|
| attacco pesante invece che di precisione | più danno | resta a ricaricarsi più a lungo |
| **Sprint** invece di **Move** | più distanza | resti esposto, rinunci alla reazione — e **non potrai usare le azioni che chiedono di stare fermi** |
| **Brace** | tieni da ogni lato, a ogni colpo | ti pianti: quel turno non ti muovi |
| **Charge** | arrivi addosso al bersaglio | è il tuo attacco, non il tuo movimento |

Sono quattro modi di pagare, e valgono per tutto il gioco: **aspettare**, **subire uno stato**, **rinunciare
alla reazione**, **occupare un posto diverso da quello che ti aspetteresti**.

Il modo pratico di leggerlo: quando due azioni sembrano fare la stessa cosa e una è chiaramente migliore,
**guarda cosa ti costa** — la differenza è lì, non nel danno.

## Move ha profili

Sono modi di percorrere lo stesso movimento, non azioni diverse: occupano lo stesso posto e risolvono nello
stesso momento.

- **Sneak** — meno distanza, meno rumore ed esposizione;
- **Normal** — il profilo di riferimento;
- **Sprint** — più distanza, più rumore, ti lascia esposto e ti toglie la reazione. 🚧 In arrivo: gli attacchi di precisione, le preparazioni e le azioni pesanti **non si potranno più pianificare** insieme a uno Sprint. Non perché spari correndo — non lo fai mai — ma perché hai speso il turno a coprire distanza;
- **Withdraw** — il ripiegamento breve dopo una sorveglianza. **Non si sceglie**: te lo impone l'Overwatch,
  ed è la ragione per cui chi sorveglia non può anche scattare — il posto del movimento è già preso.

**In partita, oggi**, il profilo cambia distanza, rumore ed esposizione e nient'altro: puoi sprintare e
sparare con la stessa precisione con cui spari da fermo.

**Come regola, no.** La domanda *«il movimento deve cambiare anche quali azioni restano disponibili?»*
è stata **decisa di sì**, e questo paragrafo diceva il contrario di ciò che dice il punto su `Sprint`
qui sopra. La forma scelta è una soglia: ogni azione dichiara quanta stabilità le serve, ogni profilo
dichiara quanta ne concede, e sotto quella soglia l'azione arriva **ridotta** o **non pianificabile**.

Vedrai l'effetto mentre scegli, non dopo: cambiando movimento, le abilità si aggiornano subito e la
scheda mostra il valore risultante — `gittata 6 → 4`, non `−2`. I numeri e la forma esatta sono nella
[[scheda dati|azioni-e-movimento-scheda-dati]].

I numeri sono ancora da playtestare, e quelli di **Sneak** non esistono affatto: il profilo ha un nome e non
ha un budget.

## Non tutti eseguono la stessa azione allo stesso modo

Il **profilo** non riguarda solo il Move. Le azioni generiche sono lo stesso comando per tutti — stessa fase,
stesse regole, stesso posto nell'economia del turno — ma **come** si comportano dipende dal personaggio.

L'Overwatch è l'esempio più visibile: tutti possono armarlo, ma un tiratore sorveglia un arco stretto a lunga
distanza e risponde con `FIRE` o `HOLD`, mentre un difensore sorveglia un arco largo attorno a un alleato e
risponde intercettando. Non sono due abilità diverse: è la stessa azione con due profili.

Vale la pena saperlo per una ragione pratica: **conoscere il personaggio non basta a prevederlo, serve
conoscere il suo profilo.** Due eroi che dichiarano Overwatch sulla stessa cella non stanno minacciando la
stessa cosa.

Un profilo non è un potenziamento: se dà un vantaggio, ha un prezzo dichiarato — è la stessa logica delle
varianti, dove non esistono scelte gratuitamente migliori.

> In questa versione il profilo di un personaggio è **fisso**: non si cambia durante la partita.

## Mobilità speciale

Queste non sono varianti del Move normale:

- **Dash** — scatto lineare, non attraversa muri né coperture alte;
- **Charge** — è **un attacco** che ti porta addosso al bersaglio: occupa la principale, e il movimento ti
  resta;
- **Leap** — scavalca unità e coperture basse, conta solo dove atterri;
- **Reposition** — due celle, tattico, non ti espone;
- **displacement forzato** — non lo scegli tu: sei spinto, tirato o trascinato.

Risolvono prima del Blast, ed è precisamente ciò che permette di sparare da un'altra posizione nello stesso
turno.

### Percorrere e trasferirsi non sono la stessa cosa

È una distinzione decisa (`D-118`), e cambia che cosa il gioco sa di te mentre ti sposti:

| | Che cosa fa | Chi ci sta dentro |
|---|---|---|
| **Percorso** | attraversa lo spazio, e **le celle attraversate sono fatti** — occupazione, hazard, trigger, bordi, rumore | `Move` · `Dash` · spostamento forzato |
| **Trasferimento** | cambia posizione **senza attraversare** le celle intermedie | `Leap` · `Blink` · scambio · richiamo |

Sotto quella tabella c'è tutto quello che conta in partita: un percorso può far scattare un Overwatch a
metà strada, può farti passare sul fuoco, fa rumore lungo la via. Un trasferimento **no**: non c'è
nessun punto intermedio in cui qualcosa possa succederti.

> 🟡 **`Blink` non c'è ancora.** Il trasferimento vero e proprio è l'epic `E39`, con target **v0.2**
> (`D-119`): nel codice non esiste. `Leap` esiste come mobilità, ma è **lineare** sulle direttrici
> dell'esagono; un `Blink` deve poter scegliere una destinazione entro portata anche non allineata,
> quindi non è `Leap` con un altro nome.
>
> La baseline registrata per il primo Blink corto: **portata 2**, stesso piano, destinazione
> **visibile** e **libera**, nessun percorso, nessuna cella intermedia — e il bersaglio è una
> **cella**, non un'unità.
>
> Una regola già decisa vale la pena saperla: se due trasferimenti puntano alla **stessa** cella nello
> stesso momento, **falliscono entrambi**. Nessuno dei due «arriva primo»: non esiste un ordine da cui
> dedurre una precedenza.

## Regola fondamentale

> **Sprint non è Dash.** Sprint è un profilo del Move e risolve **dopo** il Blast: non ti fa sparare da
> un'altra parte. Dash è uno spostamento speciale pre-Blast.

🚧 **Questa regola è decisa ma non ancora nel gioco.** Al 12 agosto 2026 lo Sprint risolve ancora *prima* del
Blast, quindi in partita ti fa sparare da dove arrivi — cioè fa ciò che questa pagina dice sia del Dash. È un
arretrato riconosciuto, non un'incertezza di design: la regola qui sopra è quella che vale, e il codice la
raggiungerà.

Quando ci arriverà, lo Sprint cambierà mestiere: oggi è «corri e spara da lì», domani sarà «spara e poi corri
via». Se stai imparando adesso, tieni presente che il secondo è il gioco vero.

## Da che parte guardi quando arrivi

Alla fine di un movimento sei orientato **verso l'ultimo passo che hai compiuto**. Quanto puoi correggerlo
dipende dal personaggio: alcuni si girano liberamente, altri arrivano guardando dove sono andati e basta.

Da questo segue una cosa che vale la pena tenere a mente: **la stessa cella vale diversamente a seconda del
lato da cui la raggiungi**, e un percorso più lungo può essere la mossa migliore perché ti fa arrivare
guardando dalla parte giusta. Un movimento bloccato non ti regala una rotazione.

## Esempio

Lo scenario `Spec.ActionEconomy.CooldownBlocksWithSlotFree` racconta il caso in una riga: **l'azione
principale è libera, e l'abilità resta comunque illegale**, perché non è ancora ricaricata.

Il punto non è che sia vietata: è che il gioco te lo dice con una ragione **diversa** da «slot
occupato». Sullo schermo le due situazioni si somigliano, ma portano a mosse opposte — con lo slot
occupato cambi azione, con la ricarica in corso cambi turno, o cambi personaggio.

## Cosa deve ricordare il giocatore

- **Non c'è un totale da far quadrare.** Guardia e attacco non convivono perché sono lo stesso posto,
  non perché sforerebbero: chiedersi come «spendere meglio» il turno è la domanda sbagliata.
- **Quando ti muovi conta più di quanto ti muovi.** Schivo-e-sparo e sparo-e-riparati aprono due turni
  diversi, e nessuno dei due domina l'altro.
- **Se un'azione è più forte, cerca cosa paga.** Lo svantaggio è dichiarato sull'azione e lo vedi
  prima di sceglierla: è lì che sta la differenza fra due azioni che sembrano fare la stessa cosa.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-11** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-EQUIPMENT` · Release: `v0.1` · Roadmap: `E7.1, E7.2, E7.3, E7.4, E7.5`  
> Stato: **IMPLEMENTING** · Gate: `1/8`  
> Scenario: `Spec.Reaction.AnchorCancelsPush`  
> Verificato il `2026-08-11` su `891534c`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-BUDGET` · Release: `v0.2` · Roadmap: `E38`  
> Stato: **DEFERRED** · Gate: `0/9`  
> Scenario: `—`  
> Verificato il `—` su `—`



> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-MOVEMENT-COMPAT` · Release: `v0.2` · Roadmap: `E38`  
> Stato: **SPECIFIED** · Gate: `1/9`  
> Scenario: `Spec.ActionEconomy.MoveImpairsPrecision (pianificato)`  
> Verificato il `—` su `—`



> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-BASIC-ATTACK-PROFILES` · Release: `v0.1` · Roadmap: `E4`  
> Stato: **RELEASE_READY** · Gate: `7/9`  
> Scenario: `Combat.BasicAttack`  
> Verificato il `2026-08-09` su `8a43866`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-PATHFINDING` · Release: `v0.1` · Roadmap: `E2.2`  
> Stato: **RELEASE_READY** · Gate: `6/7`  
> Scenario: `Movement.Basic`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-ENGINE` · Release: `v0.1` · Roadmap: `E4.1, E4.3, E4.8`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Movement.Collision`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-17** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-GENERIC` · Release: `v0.1` · Roadmap: `E4.4, E4.6, E4.7`  
> Stato: **IMPLEMENTING** · Gate: `3/9`  
> Scenario: `Combat.BasicAttack`  
> I pezzi che mancano li porta: `RT-FEAT-REACTION-OVERWATCH` · `RT-FEAT-OBJECTIVE-SYSTEM`  
> Quattro azioni generiche su sette sono complete: `Wait`, `Move`, `BasicAttack`, `Guard`. `Brace` funziona ma come reazione; `Interact` dichiara l'apertura della porta ma non ha ancora un produttore lato giocatore; di `Overwatch` il resolver costruisce le opportunity, e quello che manca è la UI con cui rispondere.  
> Verificato il `2026-08-17` su `a3affe04`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-MOVE-PROFILES` · Release: `v0.1` · Roadmap: `E4.2, E4.5`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Movement.Charge`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-DASH-DISPLACEMENT` · Release: `v0.1` · Roadmap: `E2.5, E2.5`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Combat.PushResistance`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-COOLDOWNS` · Release: `v0.1` · Roadmap: `E4.4`  
> Stato: **TESTABLE** · Gate: `6/9`  
> Scenario: `Spec.ActionEconomy.CooldownBlocksWithSlotFree`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-SUPERS` · Release: `v0.2` · Roadmap: `—`  
> Stato: **IMPLEMENTING** · Gate: `0/9`  
> Scenario: `—`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- catalogo azioni v0.1 — i numeri
- specifica dell'economia del turno — come i limiti si tengono insieme
- specifica della sequenza del turno — l'ordine delle fasi
- brief delle azioni generiche e dell'Overwatch

---

## Per sviluppatori

Mappa slot → fase, forma di un piano completo, le quattro forme di drawback col criterio di revisione
del catalogo, e i conflitti ancora aperti sull'economia delle risorse: la scheda tecnica è
[[Azioni e movimento (scheda dati)|azioni-e-movimento-scheda-dati]], ed è un documento **separato per
scelta**. Questa pagina risponde a «cosa decido in partita»; quella risponde a «quali sono i numeri, e
chi ne è owner».
