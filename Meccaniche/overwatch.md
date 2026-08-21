# Overwatch e Fast Reactions

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## Il concetto

Overwatch significa **rinunciare a colpire adesso** per preparare una risposta a ciò che pensi farà il nemico.

La regola economica è:

```text
Attack  OPPURE  Ability  OPPURE  Overwatch
```

Salvo eccezioni esplicite del kit, non ottieni attacco e Overwatch insieme.

## Perché ha un costo

Se nessuno entra nella tua zona o attiva il trigger, hai speso la tua scelta offensiva senza ottenere un colpo. Questo è intenzionale: Overwatch deve essere una **scommessa**, non il pulsante sicuro da premere quando non sai cosa fare.

## Overwatch è universale, il profilo no

La struttura è comune, ma ogni personaggio può sorvegliare in modo diverso:

| Profilo | Esempio di trigger/risposta |
|---|---|
| Marksman | movimento nemico → `FIRE / HOLD` |
| Tank | nemico minaccia un alleato → `INTERCEPT / HOLD` |
| Controller | attraversamento di un bordo → spinta a sinistra/destra/HOLD |
| Assassin | ingresso in prossimità → `AMBUSH / HOLD` |
| Engineer | interazione con dispositivo → `HACK / HOLD` |

Questi sono **archetipi di design**, non la promessa che tutti siano presenti nella v0.1.

### I quattro profili della v0.1

Per i personaggi che giochi davvero il contenuto non è più aperto: `D-122` ha deciso quattro profili.

| Eroe | Profilo |
|---|---|
| [[Gadget\|gadget]] | `Profile.Conductive` |
| [[Phase\|phase]] | `Profile.Pressure` |
| [[Riktor\|riktor]] | `Profile.Frontline` |
| [[Wraith\|wraith]] | `Profile.Predictive` |

Il ciclo resta lo stesso per tutti e quattro — armi, il bersaglio completa un passo, viene rilevato,
nasce l'opportunità, rispondi. **I profili cambiano i dati e le opzioni, non la macchina**: il gioco
non contiene una diramazione sul nome dell'eroe.

Lo stesso vale per `Brace`, con una differenza che vale la pena notare: i profili sono **tre**, non
quattro, e Riktor non ne ha uno perché la sua firma anti-spostamento è già coperta dallo status che
`Brace` applica a chiunque. I dettagli sono nella
[[scheda dati|reazioni-overwatch-e-previsioni-scheda-dati]].

### Che cosa serve perché il trigger scatti

Quattro condizioni insieme, non una:

```text
il bersaglio è dentro l'area sorvegliata
E lo vedi
E lo hai rilevato
E la tua reazione è ancora armata
```

**La linea di vista da sola non basta**, e sentire un rumore o ricordare dov'era non autorizza a
sparare: l'Overwatch di base è una guardia **visiva**. Vale anche il contrario — se una di queste
condizioni cade mentre il bersaglio attraversa la tua zona, l'occasione semplicemente non nasce.

> Se ti spostano contro la tua volontà mentre sei in guardia, **non perdi l'Overwatch**: il cono si
> ricostruisce dalla cella dove sei finito. Perdi invece la guardia se vieni messo fuori combattimento.

## Tre modi di risolvere una opportunity

Il comportamento emerge dalle risposte legali:

### Automatic

Resta una sola risposta possibile. Nessuna finestra live.

### Conditional

Una condizione scelta nel Planning riduce le risposte quando il trigger avviene. Se ne resta una sola, il resolver procede senza fermarsi.

### FastSelect

Restano almeno due risposte: si apre un **decision boundary**.

Baseline decisa:

- finestra **3,0 s**;
- `Timeout → HOLD`;
- `HOLD` non consuma la charge;
- trigger simultanei nello stesso micro-step vengono aggregati;
- nessun interrupt annidato nella v0.1.

## Prepared Reaction vs Fast Reaction

Una reazione come l'Interposition di Riktor può essere **preparata** e avere una sola risposta legale: non apre una finestra.

Una Fast Reaction invece chiede una decisione live, ma solo nel punto previsto dalle regole. Non trasforma la Resolution in un secondo Planning.

## Facing

La zona che sorvegli **deriva dal tuo orientamento**: non scegli una direzione di guardia separata da quella
verso cui guardi. Chi arma la guardia decide dove guardare **orientandosi**, e non può girarsi di 180° per
consumare l'opportunità che stava aspettando dall'altra parte.

![Come il facing controlla l'area e le opportunità di Overwatch](images/wiki/gameplay/20_facing-overwatch-reaction.png)

Tre cose che il diagramma rende esplicite:

- **linea di vista e rilevamento sono controlli separati** dall'orientamento: stare nel settore giusto non
  basta se non ti vedo, e vederti non basta se sei fuori dal settore;
- i trigger si valutano **sui micro-step**, cioè mentre il bersaglio attraversa la zona, non solo dove finisce;
- l'orientamento che conta è quello del **momento** in cui l'opportunità scatta.

> Il facing è già attivo nella build (E16, chiusa il 2026-08-09); quello che continua a crescere è la
> **finestra di decisione** che trasforma l'opportunità in una risposta. Vedi
> [Facing e direzionalità](facing-e-direzionalita.md).

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-16** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-OVERWATCH` · Release: `v0.1` · Roadmap: `E14.4`  
> Stato: **TESTABLE** · Gate: `6/10`  
> Scenario: `Spec.Overwatch.HoldThenFire`  
> Le reazioni **preparate** esistono e funzionano in partita; l'**Overwatch interattivo** apre la finestra e la registra nel TurnLog dal 2026-08-14, ma nessun giocatore puo' ancora rispondere: la UI e' CP 14.6.  
> Verificato il `2026-08-16` su `0ecde11b`


## Fonti normative

- `docs/gameplay/brief-azioni-generiche-overwatch.md`
- `docs/gameplay/brief-overwatch-reazioni.md`
- `docs/gameplay/spec-sequenza-turno.md`
- `docs/decisions/adr-0004-finestre-di-reazione.md`
- `docs/decisions/adr-0005-orientamento.md`
