# Planning e coordinazione

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

![Planning e coordinazione di squadra: ghost path, label e ping, Ready, stato del piano](images/wiki/core/08_planning-coordinazione.png)

Il Planning è la fase in cui si decide tutto. Dura al massimo **30 s** nel 2v2 della v0.1 — è un parametro di
formato, non una costante del gioco — e finisce quando tutti sono `Ready` oppure quando il timer scade.

## In breve

Pianificate **tutti insieme e in segreto**: vedi il tuo piano e quello della tua squadra, mai quello
avversario. Non è nascosto dalla grafica — non arriva proprio al tuo computer.

Dentro la squadra invece si vede tutto, e serve: i piani degli alleati appaiono come ghost disposti
per fase, e l'anteprima ti dice **quanto fidarti** di ciò che mostra, distinguendo ciò che è certo da
ciò che dipende da un alleato e da ciò che dipende dal nemico.

## Cosa vedi e cosa non vedi

Questa è la regola più importante della fase, e non è una scelta di interfaccia:

- vedi **i tuoi** intenti;
- vedi gli intenti **della tua squadra**, in una forma già filtrata;
- **non** vedi il planning avversario.

Il piano avversario non viene inviato al tuo client e poi nascosto dalla grafica: non ci arriva proprio. Il
riferimento completo degli intenti resta lato server, e ciò che raggiunge una squadra è una vista sanitizzata.
La conseguenza pratica è che nessuno strumento — nemmeno la modalità di debug — può mostrare l'intento di un
avversario, perché quel dato non è presente.

Vale anche per le reazioni: quando durante la Resolution ti viene offerta una scelta, l'opportunità che ricevi
non contiene percorsi futuri, trigger futuri o esiti già calcolati.

## Coordinare senza parlare

### Ghost dei piani alleati

I piani degli alleati sono mostrati come copie semitrasparenti disposte **per fase**: dove sarà l'unità nel
Dash, da dove sparerà nel Blast, dove finirà nel Move. Serve a rendere leggibile in pochi secondi un turno in
cui tutti agiscono insieme.

I ghost sono presentazione: non decidono nulla e usano lo stesso percorso e lo stesso snapshot del simulatore,
per non diventare una seconda versione delle regole.

### Label e ping

Bersagli e intenti si comunicano con label e ping sulla mappa, senza dover descrivere a voce una posizione.

### Ready e Commit

`Ready` segnala che il tuo piano è completo. Quando la squadra è pronta il **Commit** rende i piani definitivi
per il round: da quel momento non si riscrivono.

## Le tre certezze del piano

Non tutto ciò che l'anteprima mostra ha lo stesso valore, e il gioco lo dichiara invece di far finta:

| Stato | Significato |
|---|---|
| **Confermato** | esito certo date le informazioni disponibili |
| **Previsto** | dipende da un intento alleato, che è noto ma può cambiare |
| **Incerto** | dipende dall'avversario o da un evento futuro |

Nella v0.1 *incerto* copre ciò che dipende davvero dall'avversario — un bersaglio che può spostarsi, una
collisione possibile, una reazione nemica. Non copre la visibilità: la mappa statica resta nota e la
conoscenza parziale arriva con la sua epic dedicata.

## Esempio

Pianifichi un tiro su un nemico fermo. Il tuo compagno, nello stesso momento, dichiara uno
spostamento che gli passa davanti alla linea.

L'anteprima ti dà due righe con due valori diversi. Il tuo tiro è **Previsto**: dipende da un intento
alleato, che conosci ma che può ancora cambiare. La reazione del nemico che copre quel corridoio resta
**Incerto**, perché dipende da qualcuno che non puoi vedere.

Se il compagno toglie il `Ready` e cambia percorso, la prima riga cambia con lui — e te ne accorgi
prima del Commit. La seconda non cambierà mai prima della Resolution, e nessuna informazione in tuo
possesso può migliorarla: è lì che si decide se il piano vale il rischio.

## Cosa deve ricordare il giocatore

> **La coordinazione è informazione condivisa dentro la squadra, non informazione rubata all'avversario.**

- **Guarda i ghost prima di scegliere il bersaglio.** Sono disposti per fase: dove sarà l'alleato nel
  Dash, da dove sparerà nel Blast, dove finirà nel Move. Metà delle collisioni fra alleati si evitano lì.
- **Tratta «Previsto» e «Incerto» in modo diverso.** Il primo lo puoi risolvere parlando con la squadra;
  il secondo no, e insistere è come pianificare due volte lo stesso turno.
- **`Ready` non è un tasto di cortesia.** Chiude il tuo piano per il round: dopo il Commit non si
  riscrive niente.

## Collegamenti

- [[Struttura del round|struttura-del-round]]
- [[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]]
- [[Visibilità, rumore e informazione|visibilita-rumore-e-informazione]]

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-ACTION-PLAN-VALIDATION -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-ACTION-PLAN-VALIDATION` · Release: `v0.2` · Roadmap: `E38`  
> Stato: **DESIGNED** · Gate: `0/10`  
> Scenario: `Spec.ActionEconomy.OverwatchReservesMovementSlot (pianificato)`  
> Verificato il `—` su `—`

<!-- RT_FEATURE_STATUS:END RT-FEAT-ACTION-PLAN-VALIDATION -->

## Fonti normative

- `docs/technical/systems/brief-planning-visuale.md`
- `docs/gameplay/spec-durata-partita-e-scala-mappe.md`
- `docs/decisions/RT_PDR_00_Decision_Log.md` (D-010, D-030)

---

## Per sviluppatori

Il testo dell'invariante #6, il tipo che lo implementa, perché `Status.Reveal` non lo viola e cosa
succede quando la rete arriva a M10: la scheda tecnica è
[[Planning e coordinazione (scheda dati)|planning-e-coordinazione-scheda-dati]], ed è un documento
**separato per scelta**. Questa pagina risponde a «cosa decido in partita»; quella risponde a «qual è
il modello, e chi ne è owner».
