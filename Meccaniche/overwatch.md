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

Questi sono **profili di design**, non la promessa che tutti siano presenti nella v0.1.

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

![Come il facing controlla l'area e le opportunità di Overwatch](../images/wiki/gameplay/20_facing-overwatch-reaction.png)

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

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-REACTION-OVERWATCH -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-REACTION-OVERWATCH` · Release: `v0.1` · Roadmap: `E14.4`  
> Stato: **TESTABLE** · Gate: `5/10`  
> Scenario: `Spec.Overwatch.HoldThenFire`  
> Le reazioni **preparate** esistono e funzionano in partita; l'**Overwatch interattivo** apre la finestra e la registra nel TurnLog dal 2026-08-14, ma nessun giocatore puo' ancora rispondere: la UI e' CP 14.6.  
> Verificato il `2026-08-15` su `53ec531f`

<!-- RT_FEATURE_STATUS:END RT-FEAT-REACTION-OVERWATCH -->

## Fonti normative

- `docs/gameplay/brief-azioni-generiche-overwatch.md`
- `docs/gameplay/brief-overwatch-reazioni.md`
- `docs/gameplay/spec-sequenza-turno.md`
- `docs/decisions/adr-0004-finestre-di-reazione.md`
- `docs/decisions/adr-0005-orientamento.md`
