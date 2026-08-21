# Camera e illuminazione

> **Tipo:** pagina tecnica, non normativa

> 🟡 **La wiki non aveva niente sulla camera**, e la feature esiste da tempo:
> `RT-FEAT-UI-TACTICAL-CAMERA`, roadmap `E11.1`, stato **IMPLEMENTING**, gate **2/6**. Questa pagina
> consolida quattro handoff del corpus vault — il più recente del **2026-08-20** — archiviati in
> `refactor-tactics-main.vault/docs/_consumati/`. Non esiste un owner doc della camera nel repository:
> il materiale più vicino è il piano di triage `docs/roadmap/plans/camera-roadmap-v1-triage-2026-08-14.md`.
>
> Numeri e soglie qui sotto sono **baseline di taratura**, e lo dicono ogni volta.

## La regola che viene prima di tutte

> **La camera mostra il campo di battaglia e le informazioni autorizzate. Non decide mai il gameplay.**

Non è autorità su nessuna di queste cose: linea di vista, rilevamento, conoscenza di squadra, legalità
di un bersaglio, movimento, collisioni, risoluzione, trigger di reazione, propagazione del rumore.

```text
stato autorevole della partita
        │
        ├──►  LOS · rilevamento · rumore · conoscenza di squadra
        ├──►  stato di pianificazione sanitizzato
        └──►  TurnLog / eventi di presentazione
                        │
                        ▼
              vista autorizzata
                        │
                        ▼
              camera · HUD · marker
```

Quello che non deve mai succedere è il percorso corto: un raycast del renderer che decide se vedi
qualcuno.

## Non ci sono tre modalità

L'idea di tre stati discreti — ravvicinata, tattica, strategica — è **superata**. Il modello corrente
ne ha due e mezzo:

```text
vista ravvicinata  ←──── continuo di zoom ────►  vista tattica
                                                      │
                                            soglia    ▼
                                              VISTA STRATEGICA
```

Ravvicinata e tattica sono lo **stesso continuo**. Solo la strategica è una transizione funzionale —
cambia che cosa viene disegnato, non solo quanto è lontano.

## I comandi

Prospettica quasi-isometrica. Il **pivot** è il punto del campo che stai guardando: la panoramica lo
sposta, il focus lo sposta, la rotazione ci gira attorno, lo zoom cambia la distanza.

| Comando | Cosa fa |
|---|---|
| `LMB` | seleziona / conferma contestuale |
| `RMB` | azione di gioco secondaria, o annulla |
| `MMB` trascinato | trascina il campo |
| `Alt` + `MMB` orizzontale / verticale | rotazione libera / inclinazione vincolata |
| rotella | zoom **verso il punto sotto il cursore** |
| `WASD` | panoramica relativa alla camera |
| `Q` · `E` | direzione canonica precedente / successiva |
| `F` | inquadra la selezione · `LMB` doppio: seleziona **e** inquadra |
| `PagSù` · `PagGiù` | piano verticale precedente / successivo |
| `Home` | riporta orientamento e inclinazione al default |
| `M` | vista strategica: entra e torna |

Tutto rimappabile.

> ⚠️ **`RMB` resta un comando di gioco.** Non è l'orbita della camera: quel tasto ha già un lavoro.

**Lo snap va alla direzione, non aggiunge un angolo.** Se sei a 73° e premi `E`, arrivi a **90°**, non
a 163°. È la differenza fra «portami a nord-est» e «ruota di novanta gradi», e solo la prima è
prevedibile.

Baseline di inclinazione: default circa `−55°`, campo visivo `35–40°`, limiti fra `−70°` e `−35°`.
Se lo scatto debba essere di 60° o di 90° è ancora aperto.

## La vista strategica

Si entra allontanandosi, con **isteresi** — la soglia per entrare e quella per uscire sono diverse,
altrimenti la vista sfarfalla intorno al punto di passaggio. `M` salva la posizione precedente,
inquadra tutto il campo ed entra; lo stesso tasto riporta indietro.

Quello che cambia non è la distanza, è il **livello di astrazione**:

| Tattica | Strategica |
|---|---|
| modelli, materiali, muri, geometria delle coperture, effetti locali, percorso dettagliato | superfici semplificate, contorni, gettoni delle unità, obiettivi, collegamenti verticali, piani alleati semplificati, regioni di pericolo |

La strategica tiene sempre evidente **quale piano è attivo**, e tornando a zoomare conserva il piano
che avevi scelto. Può separare i piani con un piccolo scarto verticale — che è pura presentazione: non
tocca l'identità delle celle, né il movimento, né la vista.

## Un solo piano alla volta

In vista tattica un solo piano è geometricamente attivo. Gli altri si comunicano con marker,
silhouette autorizzate e indicatori verticali:

```text
▲1   ▼1   ▲2   ▼2
```

E i marker portano con sé **quanto ne sai**, con forme diverse:

| Conoscenza | Come appare |
|---|---|
| confermata | gettone pieno |
| ultima posizione nota | contorno vuoto o tratteggiato |
| solo acustica | area o direzione, con la precisione che ti spetta |
| ignoto | **niente** |

### Il raycast non decide il piano

Il mouse lavora per default sul piano attivo. Un raggio fisico **non** sceglie da solo il piano
logico, e non c'è nessun ripiego automatico «prendi il più vicino»: sarebbero entrambi modi di far
decidere alla grafica una cosa che appartiene ai dati.

Cliccare il marker autorizzato di un altro piano cambia piano e inquadra. Ma **spostarsi** su un altro
piano richiede una transizione valida del grafo — quella regola non la tocca nessuna camera.

## Quando qualcosa è in mezzo

Un tetto sopra il piano attivo si apre localmente; un muro che copre il fuoco si dissolve; un decoro
sparisce senza cerimonie; un ponte sfuma restando leggibile come struttura. Si lavora su una **regione
di interesse**, non su un singolo raggio fragile, e con isteresi contro lo sfarfallio.

Due vincoli che è facile perdere:

> **Occlusione visiva ≠ linea di vista di gioco.** Il muro che si dissolve per farti vedere continua a
> bloccare esattamente quello che bloccava.

**Una copertura sfumata deve restare riconoscibile come copertura.** Se sparisce del tutto, hai tolto
al giocatore l'informazione per cui era lì.

**La camera non si accorcia da sola.** Il braccio che collide con l'ambiente e si ritira cambia lo zoom
percepito senza che tu abbia toccato niente: meglio far sfumare l'ostacolo e tenere i limiti di zoom
indipendenti da ciò che c'è in mezzo.

## Inquadrare, e non farlo

- **Un click seleziona e basta**: non ricentra.
- `F` inquadra. Il doppio click fa entrambe le cose.
- Inquadrare **conserva** rotazione e inclinazione, e quando può anche lo zoom.
- In pianificazione l'inquadratura automatica è **quasi assente**. Un ping non muove la camera.
- Un input manuale **vince sempre** su un'inquadratura automatica in corso.

Selezionare un'abilità cambia gli overlay e la rilevanza dell'inquadratura — **non ricentra e non
aumenta quello che sai**. Le tre domande restano separate: fin dove arrivo geometricamente, che cosa
conosco, che cosa è un bersaglio legale.

L'inquadratura si adatta alla forma: una linea mostra origine, linea e impatto; un'area mostra origine
e limiti; uno scatto mostra partenza, percorso e destinazione; un cono mostra origine, direzione e
area. Un'azione su sé stessi **non muove la camera**.

## Durante la risoluzione

Il regista consuma eventi di presentazione derivati dal TurnLog, e la sua regola è conservativa:

```text
l'evento è già leggibile?          →  NON TOCCARE NIENTE
non è leggibile?                   →  ricomponi con una panoramica e il minimo zoom
è una decisione critica?           →  inquadratura forzata
```

Un movimento normale **non produce mai uno stacco**. Niente rotazioni cinematografiche automatiche.
Un evento secondario fuori schermo diventa un marker cliccabile, non un taglio.

E una cosa vale più delle altre: **la simultaneità logica non va falsata**. Se due cose accadono
insieme, la camera non deve raccontarle come una sequenza.

**Una finestra di reazione** è l'eccezione: interrompe l'avanzamento rapido, torna a tempo reale,
mostra chi reagisce, i bersagli, l'area e ciò che blocca — e può cambiare il piano attivo. Non mostra
trigger o percorsi futuri, ed è una transizione rapida, non una cinematica.

## Una sola camera, tre sorgenti di comando

Gioco, replay e spettatore usano **lo stesso** nucleo, con comandi diversi. Non tre architetture.

Il replay lavora su identificativi stabili — unità, celle, eventi — non su puntatori ad attori. Lo
spettatore rispetta la politica di informazione del momento (squadra A, squadra B, trasmissione
neutrale, debug), e **la camera non decide quale sia**.

> **Nessuna minimappa obbligatoria per la v0.1** finché il playtest non ne dimostri il bisogno. La
> vista d'insieme è la strategica.

## Il Camera Lab

Una mappa sola, con otto zone, ciascuna costruita per rompere una cosa diversa:

| | Zona | Che cosa mette alla prova |
|---|---|---|
| **A** | campo aperto | panoramica, rotazione, scatto, zoom al cursore, limiti morbidi |
| **B** | occlusione urbana | tetti che si aprono, muri che sfumano, leggibilità delle coperture |
| **C** | pila verticale | tetto `+2`, piano `+1`, strada `0`, tunnel `−1` — con **almeno una coordinata presente su tutti** |
| **D** | ponte | unità sopra e sotto, marker verticali, bersagli fra piani, rumore sotto il ponte |
| **E** | conoscenza | nemico visibile, confermato su un altro piano, ultima posizione nota, solo acustico, ignoto, noto ma coperto |
| **F** | inquadratura delle abilità | linea, area, cono, scatto, interazione con la mappa, abilità fra piani |
| **G** | regia della risoluzione | movimento, attacco, spinta, combo ambientale, KO, obiettivo, reazione, eventi lontani simultanei |
| **H** | stress | molte unità, molti marker, percorsi, aree, pericoli, più piani insieme |

La zona `C` è quella che scopre gli errori peggiori: senza una coordinata presente su tutti i piani,
l'ambiguità del raycast non si manifesta mai in prova e si manifesta in partita.

> Una seconda mappa dedicata alle regressioni **non è obbligatoria**: prima la zona `H`, poi una mappa
> reale già esistente, e solo se nessuna delle due basta si propone un file nuovo.

## L'illuminazione è infrastruttura di test

Non è rifinitura. Serve a una cosa: che la scena sia **leggibile appena aperta** e che il risultato
sia **ripetibile**.

Quindi: niente casualità, niente ora del giorno reale, niente ciclo giorno/notte nel preset canonico.
Esterno, ombra, sotto un ponte, interno e tunnel devono essere tutti verificabili, gli overlay devono
restare leggibili — e l'illuminazione **non tocca il gioco**.

L'esposizione è stabile, la gradazione neutra, e restano fuori vignettatura pesante, aberrazione
cromatica e profondità di campo non necessaria. Entrare e uscire dalla vista strategica non deve
produrre sbalzi di esposizione, e cambiare piano nemmeno.

> **Un tunnel è più scuro dell'esterno. Non è nero.** Selezione, marker, unità, percorsi, aree e
> overlay del suono devono restare leggibili: un tunnel illeggibile non è atmosfera, è una zona in cui
> il gioco smette di essere giocabile.

I profili previsti — *giorno sereno*, *interni*, *tunnel*, *coperto*, *alto contrasto*, *penombra* —
arrivano scaglionati, uno per volta, e **senza una mappa per profilo**.

## Luce e visibilità non sono la stessa cosa

> ```text
> buio di rendering  ≠  linea di vista bloccata
>                    ≠  nemico non rilevato
>                    ≠  conoscenza di squadra
> ```

Se un giorno la luce dovrà contare per la furtività, diventerà una **feature di gioco** esplicita,
deterministica e guidata dai dati, nel dominio della percezione — non un effetto collaterale del
renderer.

I casi da tenere verdi lo dicono meglio di una regola: sentito-ma-non-visto in un tunnel, in ombra e
su un altro piano; noto-ma-coperto in ombra; **ignoto in piena luce**.

## Stato di sviluppo

Feature `RT-FEAT-UI-TACTICAL-CAMERA` — roadmap **E11.1**, stato **IMPLEMENTING**, gate **2/6**, nessuno
scenario. ⛔ La pagina che ne teneva il valore aggiornato — *Stato delle feature* — è stata ritirata il 2026-08-21: oggi si legge nella roadmap del repository, [`roadmap-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-v0.1.md).

> ⚙️ Questa pagina non ha ancora il blocco generato: finché il registry non la elenca nei `wiki_refs`
> della feature, i numeri qui sopra sono scritti a mano e invecchiano in silenzio.

## Fonti normative

Nessun owner doc. Il materiale più vicino nel repository è
`docs/roadmap/plans/camera-roadmap-v1-triage-2026-08-14.md`, e una delle sorgenti di questa pagina è
già conservata come provenienza in `docs/archive/src/`.

Le sorgenti sono quattro handoff del corpus vault, archiviati in
`refactor-tactics-main.vault/docs/_consumati/`:

- `RefactorTactics_CameraLab_Lighting_Claude_CURRENT_Consolidated_2026-08-20.md`
- `RefactorTactics_Camera_Consolidated_Context_for_Claude_2026-08-20.md`
- `RefactorTactics_Camera_TestMaps_Lighting_Consolidation_Claude.md`
- `RefactorTactics_Claude_Handoff_Lighting_Assets_Issues_2026-08-17.md`

## Pagine collegate

[[Verticalità, layer e cadute|verticalita-e-cadute]] ·
[[Visibilità, rumore e informazione|visibilita-rumore-e-informazione]] ·
[[Icone e colori|icone-e-colori]] · [[Planning e coordinazione|planning-e-coordinazione]] ·
[[Graybox Toolkit|graybox-toolkit]]
