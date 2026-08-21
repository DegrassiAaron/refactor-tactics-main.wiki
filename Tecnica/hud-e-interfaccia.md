# HUD e interfaccia

> **Tipo:** pagina tecnica, non normativa

> 🟡 **Consolida cinque handoff del corpus vault** — il più recente del 2026-08-20 — archiviati in
> `refactor-tactics-main.vault/docs/_consumati/`. A differenza della camera, qui **un owner doc esiste**:
> `docs/technical/systems/progettazione-hud.md`. Se una riga di questa pagina lo contraddice, ha
> ragione l'owner.
>
> La pagina che spiega al **giocatore** come si legge lo schermo è
> [[Icone e colori|icone-e-colori]]. Questa risponde a «com'è fatta l'interfaccia, e perché».

## Il principio spaziale

Riferimento `1920×1080`, PC-first.

```text
70–80% centrale   →  viewport 3D libero
bordi e angoli    →  HUD su schermo
nel mondo         →  percorsi, aree, orientamento, ghost, coni, marker tattici
```

Al centro **non** finiscono mai: grandi pannelli, una minimappa, una plancia 2D, una scheda
personaggio, un log verticale grosso, una coda di azioni.

Il motivo non è estetico: il campo di battaglia **è** l'interfaccia. Ogni cosa che occupa il centro
sposta una decisione dallo spazio dove si prende a un pannello che la descrive.

## Un solo HUD, che cambia densità

Non esiste un HUD per fase. Ne esiste uno che si adatta:

| Momento | Comportamento |
|---|---|
| pianificazione | densità decisionale alta |
| risoluzione | densità ridotta, priorità al mondo |
| finestra di decisione | overlay temporaneo ad alta priorità |

E vale anche qui: **una reazione non è una quinta fase.**

## Due strati che non si invadono

| Sullo schermo | Nel mondo |
|---|---|
| round, fase, timer, obiettivo | cella sotto il cursore, celle raggiungibili |
| roster della squadra | percorso, tappe, destinazione |
| unità selezionata, vita, scudo, risorsa | traiettoria dello scatto, linea di bersaglio |
| barra delle azioni, ghost timeline | area d'effetto, celle a rischio di fuoco amico |
| avvisi, log, conferma del piano | orientamento e orientamenti legali |
| notifiche di sistema | cono di Overwatch, relazione di copertura, pericoli |
| | ghost delle azioni, ultimo contatto, contatto sonoro |

> **Percorsi, aree e coni non migrano dentro widget statici.** Vivono dove il giocatore li guarda.

## Il widget presenta, non calcola

```text
runtime  →  filtro di privacy  →  query canonica  →  view model sanitizzato  →  UMG
```

Il widget **non ricalcola** legalità, percorso, linea di vista, visibilità, certezza, danno, cooldown,
regole di obiettivo o motivi di rifiuto. Li riceve.

È la stessa regola che vale per la camera, detta per l'interfaccia: se un pannello sa dedurre da solo
se una cosa è legale, esistono due regole e un giorno divergeranno.

Due corollari che si violano spesso:

- **Nessun numero cablato nel widget.** Il limite dei round arriva dal formato di partita: scrivere
  `/12` nell'intestazione lo rende falso il giorno in cui un formato ne usa venti.
- **Nessun nome cablato nel widget.** I nomi visibili arrivano dal catalogo. Se un nome è vuoto o
  sbagliato, si corregge **il dato**, non si aggiunge un caso speciale.

## Che cosa mostra ciascun pezzo

**Intestazione** — compatta: `ROUND 04 · PIANIFICAZIONE · 00:21`.

**Roster** — ritratto, nome, vita, scudo, gli status essenziali, e lo stato di pianificazione se il
sistema lo supporta davvero. Non una fila di schede grandi.

**Unità selezionata** — quel che serve a decidere adesso: ritratto, ruolo, vita, scudo, risorsa firma,
status, costo dell'azione selezionata. **Non è una scheda del personaggio.**

**Obiettivo** — compatto e sempre presente: nome, punteggio, stato, progresso, se è conteso, il conto
alla rovescia, il cambiamento recente.

**Intenti alleati** — pannello compatto e richiudibile: unità, destinazione, azione, bersaglio,
orientamento, etichetta, stato. Il dettaglio completo **su richiesta**, non sempre a schermo.

### I tre slot devono essere leggibili a colpo d'occhio

```text
MOVIMENTO      MAIN      REAZIONE
```

L'interfaccia deve rispondere immediatamente a due domande: *che cosa ho già impegnato?* e *che cosa
posso ancora scegliere?*

Una classificazione visiva — movimento, attacco, difesa, contesto — aiuta a leggere, ma sono
**corsie di lettura, non quattro economie**. E il kit di un eroe può stare in una fila separata senza
che questo significhi due azioni principali: **la classificazione grafica non cambia l'economia del
turno.**

> **`Ready` non è un'azione** e non occupa uno slot. Sta con i controlli del piano — conferma,
> annulla, stato, numero di avvisi. E non deve mostrare un falso «squadra pronta 1/2» finché il
> sistema non lo sa davvero.

## La barra contestuale

Alcune meccaniche d'eroe hanno bisogno di un controllo in più. La forma scelta è una **fila
contestuale sopra la barra standard**, che compare solo quando serve e sparisce quando è vuota.

Ci entrano solo parametri **realmente modellati**: un selettore di modalità, una carica, una variante,
una condizione dichiarata, la scelta di un profilo di reazione.

> ⚠️ Non ci entra un pulsante perché un'abilità «ha una meccanica interessante». La fila non crea uno
> slot, non cambia l'economia, e non deve diventare una seconda barra permanente.

## Uno slot di azione è un dato, non un'immagine

Deve saper rappresentare otto stati: disponibile, sotto il cursore, selezionato, pianificato, in
ricarica, non disponibile, non valido, con avviso.

E si compone a livelli separati — cornice, icona, scorciatoia, costo, ricarica, stato, avviso, marchio
di «pianificato». Un `.png` con il numero già disegnato dentro è un dato che nessuno può cambiare.

```text
gameplay → identificativo semantico dell'icona → catalogo → texture → widget
```

Il widget non referenzia mai una texture: è la stessa regola che [[Icone e colori|icone-e-colori]]
enuncia come `D-031`.

## La vista d'insieme

Il mondo 3D resta la superficie primaria; la vista dall'alto è **secondaria**, ed è quella che
[[Camera e illuminazione|camera-e-illuminazione]] chiama strategica. Serve a leggere il campo,
confrontare gli intenti alleati, capire i piani sovrapposti, e nei replay.

È una proiezione di quello che sai: stato autorizzato della mappa, conoscenza di squadra, intenti
alleati, stato pubblico della partita.

> **Nessuna minimappa permanente in un angolo è ancora decisa.** L'owner dice che il centro resta
> libero — il che non vieta un widget piccolo ai bordi, ma non ne definisce il contratto. Se un giorno
> arriverà, sarà consumatrice di conoscenza autorizzata, consapevole dei piani, con confermato,
> ultimo-noto e incerto distinguibili — e **non** una seconda fonte di verità.

Restano da decidere le cose che ne determinano l'utilità: permanente o contestuale, quanto grande,
orientata al mondo o alla camera, presente in pianificazione o solo in risoluzione, quanto dettaglio
dei piani alleati.

> **L'Overwatch nemico si mostra solo se lo conosci.** Non si genera un avviso a partire dallo stato
> completo del server «tanto l'icona è nascosta»: quello che il client non deve sapere non deve
> ricevere.

## La grammatica visiva della mappa

`D-146` fissa la regola, ed è la stessa che governa le icone:

> **Ogni categoria si distingue da almeno due canali indipendenti.** Colore **e** forma, mai colore da
> solo.

Il controllo è meccanico: **uno screenshot in scala di grigi.** Se le categorie diventano
indistinguibili, la grammatica ha fallito — non è un'opinione sul contrasto.

E i colori **non sono il contratto**: la palette è sostituibile, la ridondanza no.

### Muro e copertura non sono la stessa cosa

Entrambi vivono sul **bordo**, e per questo si confondono. Devono differire per colore *e* per forma:
il muro è pieno, verticale, occlusivo, con una silhouette forte; una copertura bassa è una barriera
bassa, che si legge come protezione e non come muro.

> ⚠️ **La copertura sta sul bordo, non al centro della cella.** Un glifo al centro costringe il
> giocatore a indovinare quale lato protegga — che è esattamente l'informazione per cui la copertura
> esiste.

```text
       ______
     /        ╲
    /          ╲
   |            |
   |          ║ |   ← la copertura è QUI
    ╲          /
     ╲________/
```

### Tre cose che sembrano funzionare e non funzionano

- **I tratteggi non sono un canale primario.** Nelle prove non si capiva cosa indicassero: sembravano
  coperture mancanti, o terreno, o visibilità. Se si usano, siano secondari e con **una** semantica.
- **Le frecce non sono grammatica strutturale.** Restano utili per movimento, percorsi, vettori
  temporanei, spinte — cioè per cose che **succedono**. Non per dire in permanenza «questo bordo è una
  copertura».
- **Un glifo semplice ha una semantica stabile.** Lo stesso triangolo non può significare
  orientamento, copertura, pendenza, movimento e avviso.

### Dove si aggancia un oggetto

Il vocabolario del kit graybox ha quattro ancoraggi, e sbagliarne uno produce mappe che sembrano
corrette all'autore:

| | Ancorato a | Esempi |
|---|---|---|
| **alla cella** | l'ancora della cella | unità, obiettivi, oggetti interattivi |
| **al bordo** | il bordo condiviso | muri, coperture, porte |
| **alla superficie** | la superficie | acqua, ghiaccio, fuoco, fumo |
| **solo editor** | — | volumi di piazzamento, marker di spawn, ancore di debug |

E una tassonomia di lettura — normale, accidentato, copertura, pericolo, obiettivo — **non è un enum
nuovo**: si deriva dai dati che esistono già. Il renderer compone la legenda; il formato mappa non si
migra per servirla.

## Stato di sviluppo

Le feature che coprono questa pagina sono `RT-FEAT-UI-SCREEN-HUD`, `RT-FEAT-UI-PLANNING`,
`RT-FEAT-UI-ACTION-GHOSTS` e `RT-FEAT-UI-WARNINGS`. Gli stati aggiornati sono in
⛔ *Stato delle feature*, ritirata il 2026-08-21 — qui non si copiano comunque, perché invecchierebbero in silenzio: oggi si leggono in [`roadmap-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-v0.1.md).

## Fonti normative

- `docs/technical/systems/progettazione-hud.md` — owner
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-031`, `D-146`
- `docs/technical/tooling/brief-icone-v01.md`

Le sorgenti vault, archiviate in `refactor-tactics-main.vault/docs/_consumati/`:

- `RefactorTactics_UI_HUD_Planning_BatchD_Consolidated_2026-08-17.md`
- `RefactorTactics_IconLanguage_Consolidated_Claude_Handoff_2026-08-20.md`
- `RefactorTactics_Map_Visual_Debug_Language_Consolidated_2026-08-17.md`
- `CLAUDE_HUD_CONSOLIDATED.md` · `RefactorTactics_HUD_Claude_Consolidated_v0.1.md`
- `RefactorTactics_UI_MVP_Visual_Readability_Claude.md` · `RefactorTactics_Texture_HUD_ArtDirection_Consolidato_Claude.md`

## Pagine collegate

[[Icone e colori|icone-e-colori]] · [[Camera e illuminazione|camera-e-illuminazione]] ·
[[Planning e coordinazione|planning-e-coordinazione]] · [[Come si gioca|come-si-gioca]] ·
[[Graybox Toolkit|graybox-toolkit]]
