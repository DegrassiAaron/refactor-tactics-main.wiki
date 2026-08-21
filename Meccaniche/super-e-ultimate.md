# Super e ultimate

> **Tipo:** guida giocatore, non normativa

> 🟡 **Nessuna Super è giocabile.** La feature esiste nel registry — `RT-FEAT-ACTION-SUPERS`, release
> **v0.2** — ma non c'è contenuto e non c'è runtime. Questa pagina raccoglie **come è deciso che
> funzionino**, perché le decisioni sono molte e finora non stavano in nessun posto leggibile.

> **Già giocabile?** No. Lo stato è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

Una Super è l'azione più impegnativa che un personaggio possiede: costa tutta la risorsa che ha
accumulato e, di solito, si **annuncia** prima di colpire. Quell'annuncio non è una cinematica — è la
parte giocabile. L'avversario lo vede, ha il tempo di rispondere, e rispondere gli costa qualcosa.

La cosa che conviene sapere prima di tutte è questa:

> **Quando la confermi hai già pagato.** Che vada a segno, che manchi, che venga interrotta: la
> risorsa è spesa e non torna.

Sotto il cofano non c'è un sistema a parte. Una Super è una definizione di abilità con requisiti,
costi, cooldown e politica di commit più severi — **nessun secondo motore**.

## Selezionare non è attivare

Durante il Planning puoi selezionarla, deselezionarla, cambiare bersaglio, cambiare variante, rifare
il piano. Fino al **commit finale** non succede niente: nessuna risorsa spesa, nessun cooldown
avviato, nessun evento definitivo, e soprattutto **nessun annuncio all'avversario**.

```text
Seleziona / pianifica  →  Commit  →  Arma / annuncia  →  Risolve
```

I quattro momenti hanno nomi diversi perché sono cose diverse. Chiamare «attivazione» il click in
pianificazione è l'errore che fa credere di poter tornare indietro dopo.

## Il ciclo di vita, quando dura più di un turno

Una Super confermata **non può tornare direttamente pronta**.

```text
PRONTA
  ↓
PIANIFICATA
  ↓  commit
ARMATA / IN CARICA
  ↓
  ├── RILASCIATA      release normale
  ├── ANNULLATA       scelta volontaria, solo se la Super lo consente
  ├── INTERROTTA      il nemico o il mondo le impediscono di proseguire
  └── A VUOTO         parte, ma il colpo utile non arriva
          ↓
   RECUPERO / COOLDOWN
          ↓
       PRONTA
```

Nessuno dei quattro esiti dà un rimborso, e nessuno riporta la Super a *pronta* saltando il recupero.

> ⚠️ **Essere armata non è essere in cooldown.** Mentre carichi, il conto alla rovescia del cooldown
> **non scende**. Comincia dopo, dall'esito. Chi si aspetta il contrario calcola male ogni volta il
> turno in cui potrà rifarla.

## Lenta ma nello stesso turno, oppure davvero su due turni

Sono due cose diverse, e la differenza si misura su una sola domanda: **l'avversario riesce a
ripianificare dopo aver visto l'annuncio?**

| | Cosa succede | Che counterplay concede |
|---|---|---|
| **Lenta, stesso turno** | annuncio in `Prep`, colpo in `Blast` | solo azioni già confermate e reazioni legali |
| **Multi-turno vero** | annuncio nella risoluzione del turno *N*, colpo nel turno *N+1* | un **Planning intero** in cui tutti vedono la minaccia |

Se vuoi che il nemico possa davvero cambiare piano, il colpo deve attraversare un confine di
pianificazione. Altrimenti stai dando spettacolo, non tempo.

## «Scatta, o prenditela»

È la regola che rende una Super annunciata una scelta invece di un annuncio, e discende dall'ordine
delle fasi senza aggiungere niente:

```text
Prep  →  Dash  →  Blast  →  Move
                    ↑
              qui colpisce
```

Il **movimento normale arriva dopo**. Quindi:

- una mobilità che risolve **prima** del `Blast` — `Dash`, e non solo lei — può portarti fuori
  dall'area;
- il `Move` pianificato **non basta**: arriva quando ti ha già colpito.

Non c'è nessun flag speciale «ha schivato la Super». Il gioco guarda dove sei nel momento in cui il
colpo si risolve, e basta.

> **Qualunque mobilità pre-`Blast` è una risposta valida**, se le regole normali te la consentono.
> La regola non nomina un'azione: nomina un momento.

## L'annuncio è gameplay, e schivarlo costa

Una Super annunciata **deve** offrire una risposta. Ma la risposta **deve avere un prezzo**: evitarla
non significa aver vinto lo scambio.

Le risposte possibili sono più di una — schivare, incassare irrigidendosi, interrompere, rompere il
setup, spezzare la linea di vista, cambiare l'ambiente, o accettare il colpo per non cedere un
obiettivo.

Ed è qui che una Super può valere anche senza colpire nessuno:

```text
ha costretto due nemici a spendere il Dash
ha fatto cedere l'obiettivo
ha spezzato la formazione
ha fatto abbandonare una copertura
ha lasciato terreno alterato dietro di sé
```

È una **tassa sulle risorse** avversarie, non solo un pacchetto di danni.

### Più preciso è l'annuncio, meno puoi correggere la mira

C'è una simmetria voluta:

| L'annuncio mostra | Dopo l'annuncio resta bloccata |
|---|---|
| un'area precisa | la cella e l'area |
| una direzione | la direzione |
| una previsione | né l'una né l'altra: mostra presenza o direzione, la cella prevista resta nascosta |

Quello che il gioco non deve permettere è questo:

```text
turno N     area precisa, pubblica
turno N+1   il nemico ne esce
il caster   ri-mira liberamente sulla nuova posizione
```

Sarebbe un annuncio falso: chiederebbe al nemico di reagire a un'informazione che poi non vale.

## Quando una Super ha più momenti

Se una Super si risolve in più tempi e nel frattempo qualcosa cambia — ti spostano, la geometria non
è più quella — vale una regola sola:

> **Ogni tempo è atomico, e quello che è già successo non si annulla.**

```text
tempo 1  ✓  resta
tempo 2  ✓  resta
tempo 3  ✗  non avviene
```

Mai «mezzo tempo 3», mai un rimborso a ritroso.

Le due forme di fallimento hanno nomi diversi perché sono due errori diversi:

| | Che cosa è successo |
|---|---|
| **A vuoto** *(whiff)* | il colpo si è risolto, ma non ha trovato quello che cercava — l'area si apre e il bersaglio non c'è più |
| **Spento** *(fizzle)* | un momento successivo **non può più partire**, perché un requisito necessario è diventato falso |

Il primo è una lettura sbagliata. Il secondo è una condizione venuta a mancare.

**Cosa interrompe e cosa no**, come direzione preferita: il KO interrompe sempre; il danno **no**; lo
spostamento **no** — ma obbliga a ricontrollare le condizioni. Se ti spostano, la geometria dei
momenti successivi riparte normalmente **dalla posizione dove sei davvero**. Solo alcune Super
dichiarano di aver bisogno di un'origine stabile, e per quelle lo spostamento le spegne.

> 🔵 **Una trappola che vale la pena conoscere.** Il fatto che una Super si riadatti alla nuova
> posizione **non vale per il tuo `Move` normale**: quello, se l'origine pianificata non coincide più,
> decade (`D-045`). Quindi una Super che ti sposta può costarti il movimento che avevi pianificato —
> ed è un suo svantaggio tattico, non un difetto.

## Annullare: vietato, salvo dichiarazione

Il default è `Abort = vietato`. Una singola Super può abilitarlo, e in quel caso l'annullamento è
**terminale**: nessun rimborso, recupero pieno, e mai un ritorno diretto a *pronta*.

Non esiste un diritto universale di ritirare una minaccia dopo averla resa pubblica: sarebbe un modo
gratuito di far spendere il Dash a qualcun altro.

## Non è un sistema per le sole Super

Il lavoro è partito dalle Super e si è generalizzato. Ogni azione del gioco — `Wait`, `Move`, `Dash`,
attacco base, `Interact`, `Guard`, `Brace`, `Overwatch`, abilità, reazioni — si descrive con lo stesso
contratto:

```text
Azione = profilo tattico
       + famiglia di effetti
       + inviluppo temporale
       + contratto informativo
       + contratto di impegno
       + politica di bersaglio
       + counterplay
       + profilo di fallimento
       + risoluzione e rivalidazione
```

> **Una Super non usa un motore diverso: è una configurazione più impegnativa dello stesso contratto.**

La sorgente sviluppa il framework in matrici numerate — dodici profili tattici, sei famiglie di
effetto, otto profili di counterplay, sette politiche di bersaglio, otto profili di fallimento e
tredici gate di qualificazione. Sono **strumenti di progettazione** in workbook, non regole di gioco:
non stanno qui perché nessuna di quelle sigle cambia una decisione in partita.

## Cosa deve ricordare il giocatore

- **Confermare è pagare.** Non c'è rimborso per una Super che manca, che viene interrotta o che
  annulli.
- **Il `Move` non schiva.** Serve una mobilità che risolva prima del `Blast`.
- **Schivare costa.** Se l'hai evitata spendendo il Dash e cedendo la posizione, la Super ha comunque
  funzionato.

## Cosa non è deciso

- Se una Super debba **sempre** svuotare tutta la barra: il commit consuma il 100% del **costo
  dichiarato**, che è un'altra affermazione. Quanto sia quel costo è bilanciamento.
- L'esatto conteggio dei tick fra fine del caricamento e inizio del recupero.
- Se una reazione difensiva possa annullare lo spostamento che **la tua stessa** Super ti infligge.
  La direzione proposta è **no** — altrimenti si prepara una reazione per cancellare gratis lo
  svantaggio della propria Super — ma non è registrata come decisione.
- Il numero di epic delle Super. **Non è E39**: quella è già `Spatial Transfer`.

## Stato di sviluppo

Feature `RT-FEAT-ACTION-SUPERS` — release **v0.2**, stato **IMPLEMENTING**, gate **0/9**, nessuna
epic assegnata, nessuno scenario. ⛔ La pagina che ne teneva il valore aggiornato — *Stato delle feature* — è stata ritirata il 2026-08-21: oggi si legge nella roadmap del repository, [`roadmap-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-v0.1.md).

La scelta di scope è esplicita e vale la pena riportarla: **la v0.1 non implementa il runtime delle
Super.** Rende solide le primitive che una Super userà — la finestra di decisione, gli hazard nel
TurnLog, una geometria di combattimento comune anche ai boundary speciali — e si ferma lì.

> ⚙️ Come per [[Status e controllo|status-e-controllo]], questa pagina **non ha ancora il blocco
> generato**: finché il registry non la elenca nei `wiki_refs` della feature, i numeri qui sopra sono
> scritti a mano e invecchiano in silenzio.

## Fonti normative

- `docs/gameplay/brief-super-e-cooldown.md` — owner della feature
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-045`, `D-118`, `D-119`

Il resto della pagina consolida due handoff del corpus vault, archiviati in
`refactor-tactics-main.vault/docs/_consumati/`:

- `CLAUDE_SuperActions_v01_Foundations_Consolidation_2026-08-19.md`
- `RefactorTactics_ActionDesign_Super_ProfileMatrix_Claude_Consolidation_2026-08-20.md`

## Pagine collegate

[[Azioni e movimento|azioni-e-movimento]] · [[Struttura del round|struttura-del-round]] ·
[[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]] ·
[[Status e controllo|status-e-controllo]]
