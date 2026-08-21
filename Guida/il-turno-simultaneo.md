# Il turno simultaneo

> Tutti decidono insieme, e un ordine fisso decide cosa succede prima.

## In breve

In un tattico a turni classici aspetti: muovi, l'avversario muove, e ognuno vede la mossa dell'altro
prima di scegliere la propria. Qui no. **Entrambe le squadre pianificano nello stesso momento**, senza
vedere il piano avversario, e poi il gioco risolve tutti i piani insieme.

Questo cambia la domanda che ti fai. Non è più *«qual è la mossa migliore contro quella posizione?»*,
ma **«cosa avrà deciso lui, mentre io decidevo questo?»**

## Perché conta

Se l'ordine fosse casuale, prevedere non servirebbe a niente. Invece l'ordine è **fisso e uguale per
tutti**: sapendo in che fase agisce ciascuna cosa, puoi costruire un piano che funziona *qualunque*
cosa faccia l'avversario — o che funziona benissimo se indovini, e non è un disastro se sbagli.

## Come funziona

### Le due metà del round

```text
PLANNING                    RESOLUTION
tu e l'avversario     →      Prep → Dash → Blast → Move → Cleanup
decidete in privato          i piani si applicano insieme
```

Nel **Planning** scegli, cambi idea, provi. Nessuno vede il tuo piano. Quando confermi, il piano è
bloccato.

Nella **Resolution** non si decide più — salvo le reazioni, che spiego sotto. Si guarda.

### Le quattro fasi in cui le cose accadono

| Fase | Cosa ci succede | Cosa significa per te |
|---|---|---|
| **Prep** | preparazioni e difese | chi si è protetto lo è **prima** che partano i colpi |
| **Dash** | mobilità esplosiva | chi scatta è già altrove quando comincia il tiro |
| **Blast** | attacchi e abilità offensive | qui si decide chi colpisce chi |
| **Move** | movimento normale | **arriva dopo gli attacchi** |
| *Cleanup* | il campo tira le somme | effetti dell'ambiente, stati che scadono |

### La regola che sorprende tutti all'inizio

**Il movimento normale viene dopo il Blast.**

Se decidi di avvicinarti e sparare nello stesso round, spari **da dove sei adesso**, non da dove
arriverai. E se un nemico decide di andarsene con un Dash, quando i colpi partono lui non è più lì.

Non è una penalità: è la leva. Chi capisce quale fase occupa ogni azione può far arrivare la propria
prima di quella avversaria.

## Esempio

**Prima** · Due unità si fronteggiano a distanza media, con una copertura in mezzo. Tu hai un'unità in
posizione arretrata, l'avversario una davanti alla copertura.

**Piano** · Tu decidi di attaccare la sua unità dove si trova. Lui, nello stesso momento, decide di
scattare dietro la copertura.

**Resolution** · Nel **Dash** lui si sposta. Nel **Blast** il tuo colpo parte verso una posizione che
non è più occupata, e la copertura è in mezzo.

**Risultato** · Colpo sprecato. Non perché la mira fosse sbagliata, ma perché la sua azione occupava
una fase **precedente** alla tua.

## La decisione tattica

> Vale la pena colpire dove il nemico è, o dove sarà?

È la domanda del gioco. Colpire dove è funziona contro chi resta; colpire dove sarà funziona se hai
letto bene la sua intenzione — e ti costa il round se hai letto male.

## Le reazioni: l'unico momento in cui decidi durante la risoluzione

Alcune azioni non si eseguono: **aspettano**. Un'unità in attesa che qualcosa entri nella sua linea di
tiro non agisce nel Planning, agisce quando la condizione si verifica.

Quando succede, il gioco apre una finestra: c'è **un'occasione**, e tu scegli se coglierla o lasciarla
passare. È una decisione secca e a tempo. Se non rispondi, l'occasione passa senza conseguenze — non
perdi nulla oltre a quello che avresti guadagnato.

📖 [[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]]

## Come usarlo bene

- **Occupa la fase giusta.** Se ti serve essere altrove *prima* dei colpi, muoverti normalmente non
  basta.
- **Costringi, non indovinare.** Un piano che funziona contro due risposte diverse vale più di uno che
  funziona contro quella che speri.
- **Guarda cosa può raggiungere lui**, non cosa sta facendo: nel Planning quell'informazione non
  esiste ancora.

## Come contrastarlo

Contro chi legge bene le fasi, la difesa è **l'ambiguità**: posizionati dove due opzioni tue restano
aperte, così qualunque cosa prepari contro una delle due gli costa l'altra.

## Errori comuni

| Errore | Perché non funziona |
|---|---|
| Trattare il Move come «vado e faccio» | Il movimento normale chiude il round, non lo apre |
| Preparare una reazione senza guardare cosa può entrarci | Un'attesa senza traffico è un round buttato |
| Reagire a dove era il nemico l'ultima volta che l'hai visto | Quella era una posizione, non una previsione |

## Advanced

Le fasi non sono solo un ordine: sono **il posto** dove ogni cosa succede. Due azioni nella stessa
fase si incontrano davvero — due unità che entrano nella stessa cella nello stesso momento devono
essere risolte da una regola, non dal caso. È lì che nascono le collisioni, le spinte e le situazioni
in cui nessuno dei due ottiene quello che voleva.

## Vedi anche

- [[La tua prima partita|la-tua-prima-partita]]
- [[Azioni e movimento|azioni-e-movimento]]
- [[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]]

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CORE-TURN` · Release: `v0.1` · Roadmap: `E2.2, E2.1`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Core.PhaseOrder`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/gameplay/spec-sequenza-turno.md`
- `docs/decisions/adr-0003-modello-azioni-v01.md`
- `docs/decisions/adr-0004-finestre-di-reazione.md`

---

## Per sviluppatori

I confini interni del round — segmenti, `phase boundary` contro `decision boundary`, e il ciclo
`snapshot → segmento → boundary`: la pagina tecnica è
[[Struttura del round|struttura-del-round]], ed è un documento **separato per scelta**. Questa pagina
risponde a «cosa decido in partita»; quella risponde a «dov'è esattamente il confine».
