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

![Status e controllo: i sette status temporanei con i loro numeri, Electrified che non è uno status, la pipeline di applicazione, modello di durata, ordine del Cleanup e separazione dei domini](images/wiki/technical/56_status-control-system.png)

> 📌 **Sette, non undici — e non è una contraddizione con la tabella qui sopra.** `VIS-14` · v1.0 ·
> 23 agosto 2026 · UE 5.8.1, `CURRENT RUNTIME`. Gli undici sono i **tag** dichiarati in
> `RTGameplayTags.h`, contati: undici esatti. I sette sono gli **status temporanei
> dell'unità**: `Root`, `Slow`, `Exposed`, `Marked`, `Wet`, `Burning`, `Obscured`. Gli altri quattro
> hanno lifecycle diversi — `Guarded`, `Braced` e `Reveal` sono tag di stato preparato o di visibilità,
> ed `Electrified` non ha durata affatto.
>
> ⚡ **`Electrified` è un evento, non uno status**, e la figura è la prima fonte della Wiki a dirlo per
> esteso. Nel codice il tag esiste, ma nessuno lo scrive in `StatusTurns`: la propagazione elettrica
> produce un evento istantaneo, non una condizione che dura. Scrivere `Electrified` con una durata è
> l'errore che la figura vieta per nome. Questa pagina lo collocava già fra gli **hazard**, non fra gli
> stati dell'unità; ora c'è anche il perché.
>
> **I numeri coincidono con `Source/`**: `ExposedFirstHitBonus = 5`, `MarkedFirstHitBonus = 6`,
> `BurningCleanupDamage = 8` con durata 2, e `Slow` che alza di **1 il costo di ogni cella**. Su
> quest'ultimo la figura sta con questa pagina e **contro un commento rimasto nel codice**, che accanto
> alla dichiarazione del tag dice ancora *«range di movimento dimezzato»*. È esattamente la formula che
> la sezione più sotto dichiara superata: il commento non è stato aggiornato, il runtime sì.

![Status e controllo — UML: specifica dell'effetto, vocabolario dei tag, ARTUnit come unico proprietario dello storage, i due storage StatusTurns e CellBoundStatuses, ciclo di Cleanup](images/wiki/technical/57_status-control-uml.png)

> 📌 **Non esiste uno Status Manager, e la figura lo dichiara barrando i nomi che non ci sono.**
> `VIS-15` · v1.0 · 23 agosto 2026 · UE 5.8.1. Verificato: `UStatusManager`, `UStatusComponent`,
> `UControlManager` e `UStatusSubsystem` hanno **zero occorrenze** in `Source/`. Lo storage vive dentro
> `ARTUnit`, e sono **due**: `StatusTurns` per gli status a durata, `CellBoundStatuses` per quelli che
> la cella sostiene finché ci stai sopra. La distinzione ha una conseguenza che sorprende, e la figura
> la mostra con un esempio: lo **stesso tag** può arrivare da due sorgenti indipendenti, e le due non
> si sovrascrivono.
>
> 🎯 **Anche il controllo non ha un manager.** `Root`, `Slow` e gli spostamenti forzati non passano da
> un sistema di controllo: emergono da status e da effetti. `Push` e `Pull` non sono nemmeno status —
> sono effetti di spostamento, e la figura tiene la riga separata.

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

![Character State Configuration: le cinque famiglie, il budget di complessità, il ponte con il profilo d'azione fisso, lifecycle proposto, sei regole di design, anti-pattern e stato del roster v0.1](images/wiki/technical/47_character-state-configuration.png)

> 📌 **La sezione qui sopra, disegnata — e con lo stesso avvertimento in cima.** `VIS-5` · v1.0 ·
> 23 agosto 2026 · UE 5.8.1, e i tre badge dicono tutto prima del contenuto: `CURRENT BRIEF`,
> `POST-v0.1`, `NOT IMPLEMENTED`. Le cinque famiglie sono le cinque di questa pagina —
> **Stance** postura, **Form** forma, **Overdrive** sovraccarico, **Environmental** ambientale,
> **Configuration** assetto — e il principio in cima è quello che le governa tutte.
>
> **Il lifecycle coincide**: pianificazione → `Prep` → Dash/Blast/Move → `Cleanup`, e la figura ci
> aggiunge la riga che chiude la domanda ricorrente — **Character State non aggiunge una macro-fase**.
> Gli anti-pattern in fondo sono la stessa cosa detta al negativo, incluso il *«free toggle»* che qui
> si chiama «non deve essere un interruttore».
>
> ℹ️ **Il roster non ne ha nessuno.** Gadget, Phase, Riktor e Wraith hanno `CHARACTER STATE ASSIGNED:
> NONE`, e tutte le candidate restano proposte. I pesi accanto alle famiglie sono indicativi, non
> statistiche: la figura lo scrive da sé.

![Character State — UML: confini del sistema corrente, architettura proposta post-v0.1, flusso e contratto di fase, integrazione con i dati esistenti, Character State contro Temporary Status](images/wiki/technical/48_character-state-uml.png)

> 📌 **Una UML che dichiara di non descrivere codice.** `VIS-6` · v1.0 · 23 agosto 2026, e il riquadro
> proposto porta la riga *«nessun prefisso U / F / A / E — non sono classi Unreal»*. È l'onestà che a
> questa Wiki è costato più tempo ottenere dalle figure precedenti, e qui arriva dichiarata.
>
> **Verde e viola sono il codice di oggi, e sono veri**: `URTHeroData` 56 file, `URTActionData` 49,
> `FRTActionDef` 50, `URTEquipmentData` 13, `ARTTurnManager` 96. Il tratteggio è tutto il resto.
>
> 🎯 **Il riquadro in basso a destra è la tesi di questa pagina, in forma di diagramma**: Character
> State e `Status.*` **non hanno alcuna relazione di ereditarietà**, e non esiste un collegamento
> diretto da `Status.Wet` a uno stato del personaggio. Sono due sistemi che l'italiano chiama con la
> stessa parola.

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
