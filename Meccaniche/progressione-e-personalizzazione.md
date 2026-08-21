# Progressione e personalizzazione

> **Tipo:** guida giocatore, non normativa

> 🟡 **La progressione non esiste, e non è nemmeno pianificata in una release.** Questa pagina
> consolida due handoff del corpus vault del 2026-08-20 — archiviati in
> `refactor-tactics-main.vault/docs/_consumati/` — e serve a una cosa sola: che il giorno in cui verrà
> pianificata non venga reinventata da capo.
>
> **La personalizzazione, invece, esiste già** e si gioca: è l'equipaggiamento, ed è la prima parte
> della pagina.

## Quello che puoi già scegliere

Prima della partita ogni eroe monta tre cose, una per tipo:

```text
1 variante d'arma   ·   1 gadget   ·   1 modulo di reazione
```

Sono **scelte orizzontali**: cambiano che cosa sai fare, non quanto sei forte. La variante `Impact` di
[[Phase|phase]] porta la sua spinta da una cella a due — e in cambio le toglie qualcos'altro. Il
dettaglio di che cosa monta ciascuno sta nelle [[schede personaggio|Personaggi]].

Due cose che è utile sapere subito:

- **il gioco monta i default all'ingresso in campo**, quindi non entri mai senza equipaggiamento per
  distrazione;
- **due eroi su quattro entrano comunque scoperti** — il gadget che il catalogo assegna loro non
  esiste ancora nella v0.1. Non gli è stato dato un ripiego: meglio una lacuna visibile di un default
  che nessuno ha scelto.

> 🔒 **E dentro la partita non cambia nulla.** Non c'è modo di guadagnare equipaggiamento, salire di
> livello o migliorare una statistica mentre giochi. È un vincolo protetto da un test —
> `Equipment.NoInMatchProgression` — non una cosa che non è ancora arrivata.

## Come sarà la progressione

> 🟡 Da qui in avanti: **direzione di prodotto**. Nessuna release, nessuna feature, nessun codice.

La riga che decide tutto il resto:

> **La progressione fa crescere la varietà, non i numeri.**

| Deve aumentare | **Non** deve aumentare |
|---|---|
| varietà, espressione, scelta | danno, punti vita, difesa |
| personalizzazione | ricariche più brevi |
| conoscenza del personaggio | portate migliori senza un costo |
| | statistiche permanenti superiori |

### Sei vincoli, e il primo vale per tutti gli altri

**Il kit di base è completo dal primo minuto.** Un personaggio dev'essere giocabile e riconoscibile
alla prima partita: attacco base, mobilità, difesa, reazione e la meccanica che lo rende sé stesso
**non** stanno dietro a una barra da riempire.

**Ogni sblocco è uno scambio, non un miglioramento.** Sostituisce, specializza, sposta il ruolo,
cambia il modo di risolvere un problema. Non esiste lo sblocco che è semplicemente *meglio*.

**Il motore di gioco non sa niente della tua progressione.** Non c'è nessun *«se il grado è almeno 10,
+5 danni»*. La catena è un'altra:

```text
profilo → cosa possiedi → un assetto valido → identificativi stabili → il motore, come sempre
```

**Il profilo non cresce durante la partita.** Niente livelli al turno cinque, niente statistiche dopo
un'eliminazione. I bonus temporanei che una partita può darti sono un sistema **diverso** e vivono
interamente dentro la partita — vedi [[Obiettivi dinamici|obiettivi-dinamici]].

**Si salvano riferimenti, non nomi.** Un profilo registra identificativi stabili di eroi, sblocchi,
equipaggiamento, varianti, azioni, cosmetici — mai il nome visibile, che può cambiare.

**Quasi tutto è privato.** Esperienza, gradi, sblocchi posseduti e valute sono **solo tue**; le
transazioni restano sul server. Il profilo di progressione non finisce in uno stato di partita
replicato a tutti.

### Tre livelli che non si fondono

```text
il profilo dice      →  questo giocatore POSSIEDE X
l'assetto dice       →  questa combinazione È VALIDA
il motore dice       →  questa combinazione PRODUCE questi effetti
```

Il rischio concreto che questa separazione previene è un **secondo sistema di assetto** costruito
accanto a quello che esiste già.

### Il modello futuro, in breve

**Maestria per personaggio**, indipendente da eroe a eroe: si gioca, si guadagna esperienza, si sale
di grado, e il grado apre ricompense estetiche, contenuti di lore e **sblocchi laterali**.

**L'esperienza non viene dalle uccisioni.** La baseline proposta la lega al completare una partita,
con piccoli bonus per la vittoria e per il contributo agli obiettivi, più sfide specifiche. Legarla al
danno o alle eliminazioni incentiverebbe a giocare contro la propria squadra.

**I gradi sono un numero da dati.** Venti è la proposta, non il canone: non va scritto nel codice.

**Gli sblocchi riusano quello che c'è.** Varianti, gadget, moduli di reazione, alternative già previste
dall'assetto. Non nasce un motore dei talenti per alimentare una barra dei premi.

**Il prestigio, se arriverà, è estetico e sociale.** Nessun effetto sul gioco, e tagliabile senza che
nulla si rompa.

## Cosa deve ricordare il giocatore

- **Non c'è niente da sbloccare per essere competitivo.** Il kit completo ce l'hai dalla prima
  partita.
- **L'equipaggiamento si sceglie prima e non cambia più**, fino alla fine della partita.
- **Un vantaggio conquistato in partita non è progressione.** Vive lì e finisce lì.

## Stato di sviluppo

L'equipaggiamento è l'epic `E7`. ⛔ La pagina che ne teneva gli stati aggiornati — *Stato delle feature* — è stata ritirata il 2026-08-21: oggi si legge in [`roadmap-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-v0.1.md).

**La progressione non ha una feature, non ha una epic e non ha una release**, e questo è lo stato
corretto: la direzione di prodotto esiste, la pianificazione no. Il materiale storico contiene una
famiglia di domande aperte, che resta un **elenco di domande** — non un insieme di decisioni vive.

## Fonti normative

Per l'equipaggiamento gli owner esistono nel repository (`E7`, catalogo eroi, catalogo azioni). Per la
progressione **nessuna**: le sorgenti sono due handoff del corpus vault, archiviati in
`refactor-tactics-main.vault/docs/_consumati/`:

- `RefactorTactics_Claude_Progressione_Consolidata_2026-08-20.md`
- `RefactorTactics_Customization_Equipment_Claude_Consolidated_2026-08-20.md`

## Pagine collegate

[[Indice personaggi|Personaggi]] · [[Profilo tattico|Profilo-tattico]] ·
[[Obiettivi dinamici|obiettivi-dinamici]] · [[Azioni e movimento|azioni-e-movimento]] ·
[[Percorso di release|Percorso-di-release]]
