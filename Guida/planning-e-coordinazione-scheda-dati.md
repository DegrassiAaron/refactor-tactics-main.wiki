# Planning e coordinazione — scheda dati

> **Tipo:** scheda tecnica, non normativa. Gemella di [[Planning e coordinazione|planning-e-coordinazione]].
> Quella pagina risponde a «cosa decido in partita»; questa risponde a «qual è il modello, e chi ne è owner».

> **Già giocabile?** Lo stato di sviluppo delle feature citate qui è [in fondo alla pagina](#stato-di-sviluppo).

> ⚠️ **Questa pagina non decide niente.** Ogni riga ha un owner nel repository del gioco. Se una frase
> qui contraddice l'owner, ha ragione l'owner e la contraddizione va in `docs/DOC_CONFLICT_MATRIX.md`.

## Chi possiede cosa

| Domanda | Owner |
|---|---|
| Gli invarianti, fra cui il #6 | `docs/product/piano-canonico-mvp.md` |
| Estensione della privacy al tempo | `D-021` (2026-08-08) |
| Privacy applicata alle reazioni | `docs/decisions/adr-0003-modello-azioni-v01.md` (CP 5.4) |
| Sospensione logica e finestre | `docs/decisions/adr-0004-finestre-di-reazione.md` §5 |
| HUD, ghost, log di pianificazione | `docs/technical/systems/brief-planning-visuale.md` |
| Durata del Planning e parametri di formato | `docs/gameplay/spec-durata-partita-e-scala-mappe.md` |

## Invariante #6 — il testo

> **Privacy dell'intento**: le intenzioni di pianificazione **non raggiungono i client avversari** —
> stato server + replica filtrata per squadra + autorizzazione server-side. Nell'MVP offline: nessuna
> mossa avversaria mostrata o replicata durante la pianificazione.

È un invariante, non una linea guida: non ammette deroghe locali, e nessuna feature può proporre un
compromesso «solo per il debug».

### Il tipo che lo implementa

`URTIntentPrivacyLibrary::FilterForTeam` → **`FRTIntentView`**, un DTO **filtrato per squadra**
(`piano-canonico-mvp.md`, tabella delle librerie).

La differenza rispetto a prima è la ragione per cui il tipo esiste, e vale la pena leggerla per intero
(ADR-0003, CP 5.4):

> Prima la UI leggeva il piano completo di tutte le unità e decideva di non disegnare quelle avversarie:
> un occultamento **grafico**, cioè un dato presente sul client e nascosto a schermo. Ora un piano
> avversario non rivelato **non esiste proprio nella vista**.

È il motivo per cui l'affermazione della pagina del giocatore — «non ci arriva proprio» — è una
proprietà del tipo, non una promessa dell'interfaccia.

### `Status.Reveal` non è un'eccezione

La reazione non viene mai copiata in una vista avversaria, **neppure sotto `Status.Reveal`**:

> `Reveal` mostra cosa un'unità sta per **fare**, non cosa è pronta a **parare**.

È la lettura letterale della DoD di CP 5.4 («mai visibile ai nemici»).

## Anche il tempo è un canale — `D-021`

L'estensione del 2026-08-08 chiude un buco che la formulazione «payload filtrato per squadra» lasciava
aperto:

> Una **pausa osservabile** al decision boundary dice all'avversario che una finestra si è aperta, su
> quale micro-step e per quanto si è pensato, **senza che un solo byte lo attraversi**.

La conseguenza è una separazione netta, e va tenuta a mente da chiunque tocchi la presentazione:

| | |
|---|---|
| Sospensione **logica** | resta **globale** — serve al determinismo (ADR-0004 §5) |
| Presentazione **avversaria** | non deve avere una pausa variabile correlata alla scelta altrui |

**Zero leak comprende ora payload *e* timing.** È lo stesso principio che rende privata la riserva di
tempo e la Preferred Response: vedi la gemella di
[[Reazioni (scheda dati)|reazioni-overwatch-e-previsioni-scheda-dati]].

## Cosa cambia quando arriva la rete

Oggi la v0.1 è offline e `FRTIntentView` è una **precauzione**: nessuna replica reale la attraversa.

A **M10** quel DTO smette di essere una precauzione e diventa il **payload replicato**. ADR-0003 lo
dichiara come scelta di design **da riconfermare** in quel momento — non come un dettaglio che si
eredita in silenzio.

I ghost dei piani alleati restano **presentazione**: usano lo stesso percorso e lo stesso snapshot del
simulatore, per non diventare una seconda versione delle regole.

## Le tre certezze non sono stati di UI

`Confermato` · `Previsto` · `Incerto` descrivono **da cosa dipende** un esito, non quanto è probabile.
Non esistono probabilità nel modello: `Incerto` significa *dipende da un agente che non controlli*, non
*ha una percentuale*.

Nella v0.1 `Incerto` copre ciò che dipende davvero dall'avversario — bersaglio che può spostarsi,
collisione possibile, reazione nemica — e **non** copre la visibilità: la mappa statica resta nota, e
la conoscenza parziale ha la sua epic.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Mai verificata, e non lo sarà** — il registro che ne avrebbe registrato la verifica è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-PLAN-VALIDATION` · Release: `v0.2` · Roadmap: `E38`  
> Stato: **DESIGNED** · Gate: `0/10`  
> Scenario: `Spec.ActionEconomy.OverwatchReservesMovementSlot (pianificato)`  
> Verificato il `—` su `—`


## Fonti normative

- `docs/product/piano-canonico-mvp.md`
- `docs/decisions/adr-0003-modello-azioni-v01.md`
- `docs/decisions/adr-0004-finestre-di-reazione.md`
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-010`, `D-021`, `D-030`
- `docs/technical/systems/brief-planning-visuale.md`
