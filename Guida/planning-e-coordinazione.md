# Planning e coordinazione

> **Stato nel gioco:** modello deciso; anteprima e strumenti di coordinazione in sviluppo (epic E11)
> **Tipo:** guida giocatore, non normativa

![Planning e coordinazione di squadra: ghost path, label e ping, Ready, stato del piano](images/wiki/core/08_planning-coordinazione.png)

Il Planning è la fase in cui si decide tutto. Dura al massimo **30 s** nel 2v2 della v0.1 — è un parametro di
formato, non una costante del gioco — e finisce quando tutti sono `Ready` oppure quando il timer scade.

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

## Cosa deve ricordare il giocatore

> **La coordinazione è informazione condivisa dentro la squadra, non informazione rubata all'avversario.**

## Collegamenti

- [[Struttura del round|struttura-del-round]]
- [[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]]
- [[Visibilità, rumore e informazione|visibilita-rumore-e-informazione]]

## Fonti normative

- `docs/technical/brief-planning-visuale.md`
- `docs/gameplay/spec-durata-partita-e-scala-mappe.md`
- `docs/decisions/RT_PDR_00_Decision_Log.md` (D-010, D-030)
