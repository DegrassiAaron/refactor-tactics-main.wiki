# Status e controllo

> **Tipo:** guida giocatore, non normativa

> 🟡 **Metà pagina è già in partita, metà è un framework deciso e non costruito.** Gli undici status
> elencati qui esistono e il gioco li applica. Le **categorie**, la **severity**, la pipeline di
> `Resistance / Immunity / Cleanse` sono il contenuto dell'epic **E36**, che ha target **v0.2**.
> Le sezioni interessate lo dichiarano una per una.

> **Già giocabile?** Lo stato di sviluppo è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

`Wet`, `Burning`, `Root`, `Slow`, `Braced`: il gioco te li mostra da subito, ma non li tratta come
«buff e debuff». Un buff e un debuff sono la stessa cosa con il segno cambiato, e quella lettura
nasconde l'unica domanda che conta in partita: **che cosa questo status mi impedisce di fare, e che
cosa posso ancora fare lo stesso.**

`Wet` non è un malus. Diventa pericoloso solo se qualcuno porta l'elettricità, e altrove ti spegne un
incendio addosso. Per questo la categoria di uno status è *dove agisce*, e il segno è un attributo a
parte — che per `Wet` non è né più né meno: è **contestuale**.

## Gli undici status che esistono

Questo è l'elenco misurato sul progetto, non una matrice riempita a tavolino:

| Status | Che cosa fa, in una riga |
|---|---|
| `Braced` | riduce ogni colpo diretto del turno e blocca la prima spinta |
| `Burning` | brucia finché qualcosa non lo spegne |
| `Electrified` | la cella o l'unità è sotto tensione |
| `Exposed` | il primo danno diretto ricevuto è aumentato — è il prezzo di `Sprint` |
| `Guarded` | difesa direzionale del primo colpo |
| `Marked` | bersaglio segnato per qualcun altro |
| `Obscured` | più difficile da vedere |
| `Reveal` | visibile anche quando non dovresti esserlo |
| `Root` | niente movimento volontario, niente scatto — ma **puoi ancora attaccare** |
| `Slow` | ogni cella costa di più |
| `Wet` | bagnato: conduce, e spegne `Burning` |

### Quelli che *non* esistono, ed è deliberato

`Stun` · `Disarm` · `Suppressed` · `Dazed` · `Frozen` · `Knockdown` — nessuno di questi è nel gioco.

Non è una lacuna da colmare: è la regola di progetto enunciata al contrario.

> **Non si aggiunge il dodicesimo status. Si rende economico aggiungerlo.**

Ha una conseguenza concreta e recente: `D-169` ha **tolto** da un checkpoint il requisito «Stun e
Disarm invalidano l'Overwatch», perché chiedeva un comportamento a due stati che non esistono. Un
requisito scritto su un'entità immaginaria non è severo: è solo impossibile da verificare.

## `Root` non è «bloccato»

È la distinzione che cambia più decisioni in partita, e vale la pena isolarla:

```text
Root    blocca il movimento volontario
        blocca lo scatto
        NON impedisce di attaccare
        NON impedisce di essere spostato da altri
```

Quando usi [[Brace|azioni-e-movimento]] ti radichi **da solo**: `Brace` applica a chi la usa sia
`Status.Braced` sia `Status.Root`. Non è una regola privata di `Brace` — è lo stesso `Root` di
chiunque altro, e a negarti il movimento è il sistema degli status, non l'azione.

La differenza si vede quando qualcuno ti spinge: `Root` non ti tiene fermo contro una spinta
altrui. Quello lo fa `Braced`, che è l'altro status della coppia.

## `Slow` costa una cella in più, non «metà movimento»

```text
Slow → MoveCostModifier = +1
```

È un numero **intero** sul costo di ogni cella, non una percentuale sul totale. Chi si aspetta di
dimezzare la propria portata sbaglia il conto in entrambe le direzioni: su terreno libero perde meno
del previsto, su terreno già accidentato molto di più.

> ⚠️ Se trovi scritto da qualche parte che «`Slow` dimezza il movimento», è vecchio. Il runtime non
> ha mai fatto così.

## Una configurazione non è uno status

> 🟡 **Progettato, non in partita.** Feature `RT-FEAT-CHAR-TRANSFORMATION`, stato **`DESIGNED`**.
> A differenza del resto della pagina, questa parte **ha un owner doc**:
> `docs/gameplay/brief-stati-personaggio-e-trasformazioni.md` (`D-035`).

In italiano si chiamano entrambi «stato», ed è un guaio. Sono due sistemi diversi:

| | Che cos'è | Chi lo decide |
|---|---|---|
| `Status.*` | condizione temporanea su un'unità o una cella | **succede**: qualcuno te lo applica, o l'ambiente |
| **configurazione del personaggio** | come il personaggio è impostato in questo momento | **scegli tu**, secondo le regole della configurazione |

`Wet`, `Marked`, `Burning` stanno nella prima colonna. Cambiare postura o assetto sta nella seconda —
e i due sistemi **non si unificano** solo perché la parola è la stessa.

Le famiglie previste sono cinque:

| Famiglia | Che cosa cambia |
|---|---|
| **postura** | configurazione leggera, commutabile |
| **forma** | cambia il comportamento in modo sostanziale |
| **sovraccarico** | stato forte, tipicamente temporaneo |
| **ambientale** | causato o alimentato da quello che ti circonda |
| **assetto** | riconfigurazione tecnologica, di norma esclusiva |

Il principio che le governa tutte è il criterio con cui una trasformazione si accetta o si scarta:

> **Una buona trasformazione aumenta le decisioni più di quanto aumenti le cose da ricordare.**

Ne discende un secondo vincolo, che si applica al personaggio intero: **chi ha una trasformazione
importante deve essere più semplice altrove.** Non è una formula — è il motivo per cui una candidata
spettacolare può essere scartata anche quando funziona: se somma una forma pesante, evocazioni,
trappole, molte reazioni e terreno complesso, il costo non è di bilanciamento, è di leggibilità.

### Non deve essere un interruttore

Un cambio di configurazione dev'essere **impegnativo**. Passare da A a B e ritorno ogni turno senza
pagare niente non è una scelta, è una casella da spuntare. Il sistema deve saper esprimere — dai dati,
non nel codice — un costo in preparazione, una durata minima, una ricarica, un costo in risorsa, una
regola di ritorno, una scadenza.

E soprattutto: **lo capisci prima di confermare il piano, non durante la risoluzione.** Una
configurazione che cambia quali abilità hai deve dirtelo mentre stai decidendo — con l'icona, la
silhouette, il ghost, le portate mostrate, le abilità che risultano disabilitate o diverse.

La sequenza tipica:

```text
pianificazione   dichiari il cambio
Prep             si attiva
Dash · Blast · Move   leggono la configurazione GIÀ applicata
Cleanup          una forma a durata fissa può scadere qui
```

> ⚙️ **Un cambio rifiutato non è un silenzio.** Deve avere un motivo registrato: *«non è successo
> niente»* non è un esito accettabile per una cosa che il giocatore aveva dichiarato.

## Sette cose che si somigliano e non vanno confuse

Un errore ricorrente è collassare stato dell'unità e stato del mondo. Restano separati:

```text
STATO DELL'UNITÀ          Wet, Root, Braced…
STATO DI CELLA/SUPERFICIE Water, Conductive…
STATO DI BORDO/STRUTTURA  porta, ponte, copertura
STATO PREPARATO/REAZIONE  Overwatch armato, Reaction Profile
CONOSCENZA DI SQUADRA     chi sa cosa
TIPO DI DANNO             Damage.Electric
HAZARD                    Electrified
```

La regola che ne discende è quella che sorprende di più:

> **`Wet` su un'unità non è `Conductive` su una cella.** Un'unità bagnata su terreno asciutto **non
> diventa un nodo della rete elettrica.**

Chi legge «bagnato ⇒ conduce» come una regola unica pianifica catene che il gioco non risolve. Il
dettaglio di come funziona davvero sta in [[Acqua ed elettricità|acqua-e-elettricita]].

## Severity — la scala che impedisce lo stun-lock

> 🟡 **Framework E36, target v0.2.** Deciso nella forma, non costruito.

Quattro classi, e la severity di uno status **si deriva** dalla sua categoria — non si assegna a mano:

| Classe | Che cosa tocca |
|---|---|
| `C0` | modificatore: cambia un numero |
| `C1` | controllo leggero: degrada una capacità |
| `C2` | controllo duro su **un** dominio |
| `C3` | incapacitante su **più** domini |

La scala esiste per una regola sola, e la regola è il motivo per cui viene prima dei contenuti:

> **Nessuno status comune e ripetibile può togliere contemporaneamente movimento, azione principale e
> reazione.**

È destinata a diventare un test automatico, non una linea guida. E `Root` **non** riceve una severity
prima che la tassonomia esista: assegnargliela adesso vorrebbe dire tarare la scala sul caso che
dovrebbe collaudarla.

## Resistere, essere immuni, ripulire

> 🟡 **Framework E36, target v0.2.** `Action.Cleanse` esiste già; il resto è deciso e non costruito.

Tre cose diverse, e nessuna delle tre tira un dado:

| | Che cosa fa | Esempio |
|---|---|---|
| **Resistance** | **degrada** lo status in uno più leggero, in modo deterministico | `Root` → `Slow` · una spinta di 2 celle → 1 |
| **Immunity** | lo **rifiuta**, e resta stretta: mai un'immunità universale al controllo | `Root` → rifiutato |
| **Cleanse** | lo **rimuove**, per tag specifico o per categoria | `Cleanse.Control` · `Cleanse.Environment` |

> Nessuna percentuale, nessun tiro. Una resistenza che funziona «il 40% delle volte» non è
> pianificabile in un gioco dove decidi in cieco: sarebbe RNG travestito da statistica.

## Che cosa succede quando uno status ti arriva addosso

> 🟡 **Framework E36, target v0.2.**

L'ordine conta, perché ogni passo può fermare il successivo:

```text
impatto
  → il bersaglio è valido?
  → i requisiti sono soddisfatti?
  → immunità        → RIFIUTATO
  → resistenza      → DEGRADATO
  → interazione con status già presenti
  → esito: pieno / degradato / rifiutato
  → le capacità dell'unità vengono ricalcolate
  → le reazioni preparate vengono rivalidate
  → TurnLog
```

Due conseguenze che il giocatore vede:

- **Danno e status hanno esiti separati.** Un colpo può ferirti e non applicarti niente, o applicarti
  una versione degradata di ciò che avrebbe dovuto.
- **Una reazione già armata viene rivalidata**, non silenziosamente conservata: se lo status ti toglie
  ciò che serviva a rispondere, la risposta smette di essere legale in quel momento, non alla fine
  del turno.

## Cosa deve ricordare il giocatore

- **`Root` non ti impedisce di attaccare.** Radicato non vuol dire inerme, e vuol dire ancora meno
  inamovibile: contro una spinta ti tiene `Braced`, non `Root`.
- **`Slow` è +1 a cella.** Il conto cambia con la lunghezza del percorso, non con una percentuale.
- **Bagnato non è conduttivo.** Lo status sull'unità e lo stato della cella sono due cose, e le catene
  elettriche passano dalla seconda.

## Cosa non è deciso

- La **tassonomia delle capability**: quali assi servono davvero, e se `Capability` debba esistere
  come concetto separato da `ERTActionSlot` — che già esiste.
- Il nome della primitiva oggi chiamata `INTERRUPT`, che collide con `Action.Interrupt`, un'azione
  viva. Va rinominata prima di essere usata.
- La severity concreta dei singoli status, `Root` compreso.

## Stato di sviluppo

La feature è `RT-FEAT-STATUS-FRAMEWORK` — roadmap **E36**, release **v0.2**, stato **DESIGNED**,
gate **0/9** al momento in cui questa pagina è stata scritta. ⛔ La pagina che ne teneva il valore aggiornato è stata ritirata il 2026-08-21: oggi si legge in [`roadmap-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-v0.1.md).

> ⛔ **Questa pagina non ha mai avuto il blocco generato, e ora non può più averlo.** Il deploy lo
> trasportava solo sulle pagine che il registry dichiarava nei propri `wiki_refs`, e
> `RT-FEAT-STATUS-FRAMEWORK` non elencava questa; il registry è stato rimosso il 2026-08-21. Il numero
> qui sopra resta **scritto a mano e invecchia in silenzio** — che era esattamente ciò che il blocco
> generato esisteva per impedire, e che ora vale per **tutte** le pagine. Aggiungere il
> riferimento nel registry è il modo di chiudere la questione.

## Fonti normative

L'epic esiste (`E36`, issue `#435`, checkpoint `36.1`–`36.6`); un owner doc del framework, **no**.
Questa pagina consolida il handoff
`RefactorTactics_Claude_Consolidated_Status_Reactions_Roadmap_2026-08-20.md` del corpus vault,
archiviato in `refactor-tactics-main.vault/docs/_consumati/`.

Le parti **già in partita** — `Brace` → `Braced` + `Root`, `Slow` → `+1`, `Sprint` → `Exposed` —
hanno owner reali:

- `docs/balance/RT_ActionCatalog_v0.1.md`
- `docs/gameplay/spec-economia-del-turno.md`
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-169`

## Pagine collegate

[[Azioni e movimento|azioni-e-movimento]] · [[Acqua ed elettricità|acqua-e-elettricita]] ·
[[Fuoco, Burning e Wet|fuoco-e-stati]] · [[Collisioni|collisioni]] ·
[[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]]
