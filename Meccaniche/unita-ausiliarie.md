# Unità ausiliarie, dispositivi e trappole

> **Tipo:** guida giocatore, non normativa

> 🟡 **Niente di questa pagina è in partita.** La feature `RT-FEAT-CHAR-AUXILIARY-UNITS` è
> **`DESIGNED`**, gate `0/9`, senza release assegnata. La pagina esiste perché l'argomento tornava in
> due handoff del corpus vault — 16 e 17 agosto 2026, archiviati in
> `refactor-tactics-main.vault/docs/_consumati/` — e non aveva un posto dove stare.

## In breve

Un drone, un famiglio, una torretta, una mina, un sensore, un pannello portatile: tutte cose che *non*
sono un eroe e che stanno in campo. La tentazione ovvia è metterle sotto un'unica etichetta —
«ausiliari» — e trattarle allo stesso modo.

È la decisione che il progetto ha preso al contrario:

> **«Ausiliaria» è una famiglia di design, non una classe.** Serve a decidere *quali pezzi esistenti
> riusare*, non a creare un contenitore per tutto ciò che non è un eroe.

## Quattro cose diverse

| Categoria | Che cos'è | Esempi |
|---|---|---|
| **unità controllata** | si muove sul grafo, occupa una cella, riceve ordini | drone da combattimento, famiglio, evocazione, robot |
| **entità persistente** | resta sul campo, ha uno stato, può essere bersagliata — ma non necessariamente si muove | torretta, faro, barriera temporanea, stazione |
| **dispositivo o trappola** | piazzato, con un innesco e una durata | mina, sensore, emettitore di fumo, irrigatore |
| **elemento di mappa** | appartiene alla topologia, non alle unità | porte, ponti, pannelli |

### Perché non una gerarchia sola

Un drone e una mina hanno bisogni **opposti**:

```text
DRONE     posizione, percorso, orientamento, movimento, azioni,
          salute e status, ingombro, proprietario

MINA      posizione, innesco, durata, effetto
          nessun percorso, nessun piano

PORTA     stato del bordo, verbi di interazione
          nessuna identità di unità, nessun turno
```

Metterli nella stessa classe produce campi sempre vuoti, diramazioni per tipo, e un pathfinding che
gira su cose che non si muovono. La classificazione si fa per **capacità dichiarate**, non per
etichetta narrativa.

> Una **torretta** è il caso di confine che chiarisce la regola. Se non si muove e scatta da sola, è
> un'entità persistente. Se ogni turno scegli tu il bersaglio, e ha slot e reazioni, è più vicina a
> un'unità controllata **immobile**. Decide che cosa sa fare, non come si chiama.

## Un ordine a un drone non è un linguaggio nuovo

Il criterio per l'unità controllata è netto:

> Se deve muoversi sul grafo, occupare una cella e ricevere ordini come un'unità, **usa la pipeline
> delle unità.** Non ne nasce una seconda.

E il comando è un **involucro** attorno a comandi che esistono già:

```text
«drone, muoviti»     →  un normale intento di movimento, con il drone come soggetto
«famiglio, attacca»  →  un normale intento d'azione
```

L'involucro decide *chi* riceve l'ordine, *quale sottoinsieme* di azioni può usare e *chi paga*. Il
risolutore riceve comunque primitive canoniche.

> ⚠️ Niente `DroneResolver`, niente `AuxiliaryPathfinder`, niente seconda pipeline di pianificazione.
> Le differenze sono **dati e capacità**, non motori.

**Riusare la macchina delle unità non fa di un drone un eroe.** Può avere identità, proprietario,
squadra, insieme di azioni, profilo di movimento e durata **senza** avere kit completo, risorsa firma,
equipaggiamento, progressione o tutte le azioni generiche. Ogni capacità è dichiarata, non dedotta dal
fatto di essere un'unità.

### Di chi è, e chi lo comanda

Sono quattro domande diverse, e schiacciarle in un solo «proprietario» costa caro:

```text
squadra          la squadra 0
controllo        il giocatore A
eroe d'origine   Gadget
creato da        l'abilità che l'ha prodotto
```

Un'abilità futura potrebbe **prendere il controllo** di un drone senza cambiarne la squadra né
l'origine. Con un campo solo non si potrebbe nemmeno esprimere.

## Il vero costo di un ausiliario è il tuo tempo

Ed è la ragione per cui la forma del comando conta più delle statistiche:

| | Che cosa comporta |
|---|---|
| **piano indipendente** | comandi **due** unità: più decisioni, più percorsi, più collisioni, più reazioni — e una pianificazione sensibilmente più lunga |
| **comando come azione dell'eroe** | l'eroe spende il proprio slot e il drone esegue un comando vincolato: nessun secondo piano |

Per le prime versioni la seconda forma è la più semplice che regga alla crescita. E una via di mezzo
esiste: il drone ha un **comportamento di base autonomo** — tiene la posizione, ti segue — e l'eroe può
dargli **un** comando esplicito quando serve.

L'autonomia però non è una scorciatoia: deve essere deterministica, dichiarata, riproducibile nel
replay, e **non può leggere niente che tu non potresti leggere** — non gli intenti avversari, non i
percorsi futuri, non un esito già calcolato. La politica di un drone non è il modo di introdurre un
bot con informazioni privilegiate.

> **La riserva di tempo è del giocatore, non dell'unità.** Chi comanda tre entità non riceve tre
> riserve: riceve un adeguamento al carico. Altrimenti ogni ausiliario allungherebbe il turno di tutti.

## Due cose che non cambiano

**`Guard` non diventa una reazione perché fa comodo.** La domanda ricorrente — *non si può attaccare e
mettersi in parata?* — ha già una risposta: `Guard` e `Brace` sono azioni principali, e lo slot di
reazione è l'ingresso della macchina degli innesci. Se un'entità ha una vera reazione difensiva,
dichiara una reazione; se ha `Guard`, ne paga il costo.

**Le reazioni di un ausiliario passano dalla macchina esistente**: opportunità, risposte legali,
finestra solo se ce n'è più d'una. Resta da decidere una cosa sola, ed è di interfaccia: *chi risponde*
quando la finestra si apre per un drone. La risposta più leggibile è **il giocatore che lo controlla**,
salvo entità dichiaratamente autonome.

## L'aggancio che esiste già

Il catalogo della v0.1 ha otto gadget — kit medico, ancora, isolante, copertura portatile, sensore,
carica da breccia, irrigatore, emettitore di fumo.

**Non sono unità ausiliarie.** Sono i produttori naturali di entità persistenti e dispositivi il giorno
in cui la famiglia esisterà davvero: una copertura portatile diventa una struttura, un sensore un
dispositivo con un innesco.

> ⚠️ E non vanno convertiti tutti in oggetti persistenti per simmetria. Un kit medico che si usa e
> finisce non ha bisogno di esistere sulla mappa.

## Cosa deve ricordare il giocatore

- **Comandare qualcosa costa a te**, in tempo e attenzione, prima ancora che in slot.
- **Un ausiliario non ha una riserva di tempo sua.** Averne tre non ti dà tre volte il tempo per
  decidere.
- **Che cosa sa fare lo dichiara il suo profilo**, non la parola con cui lo chiami.

## Stato di sviluppo

Feature `RT-FEAT-CHAR-AUXILIARY-UNITS` — stato **DESIGNED**, gate **0/9**, nessuna roadmap, nessuno
scenario. ⛔ La pagina che ne teneva il valore aggiornato — *Stato delle feature* — è stata ritirata il 2026-08-21: oggi si legge nella roadmap del repository, [`roadmap-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-v0.1.md).

> ⚙️ Questa pagina non ha ancora il blocco generato: finché il registry non la elenca nei `wiki_refs`
> della feature, il numero qui sopra è scritto a mano.

## Fonti normative

Nessuna. Le sorgenti sono due handoff del corpus vault, archiviati in
`refactor-tactics-main.vault/docs/_consumati/`:

- `RefactorTactics_Auxiliary_Units_Consolidated_2026-08-17.md`
- `RefactorTactics_Claude_Handoff_Auxiliary_Consolidation_2026-08-16.md`

## Pagine collegate

[[Topologia dinamica|topologia-dinamica]] · [[Azioni e movimento|azioni-e-movimento]] ·
[[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]] ·
[[L'avversario (bot)|avversario-bot]] · [[Coperture|coperture]]
