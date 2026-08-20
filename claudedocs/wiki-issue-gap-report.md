# Wiki Issue Gap Report — 2026-08-17

> Referto di `GAP-4`. **Nessuna issue è stata creata o modificata**: questa è una tabella di
> candidati, e la decisione è dell'autore.
>
> Metodo: una feature è «coperta» se ha almeno un riferimento che il generatore risolve su una pagina
> del clone — `wiki:<PageName>` **oppure** `docs/characters/v0.X/<nome>.md`, che
> `feature_registry.py:1346` mappa su `Personaggi/`.

## Dove siamo

| | |
|---|---|
| Feature nel registry | **120** |
| Con almeno una pagina | **86 (71%)** |
| Senza alcuna pagina | **34** |
| Di cui `v0.1` | **13** |

Il consolidamento ne ha recuperate **11** in questa sessione — determinismo (5), Tactical Designer
(4), formato partita (2) — più equipaggiamento e browser degli scenari, tutte assegnate su evidenza
di sezione, mai per assonanza di nome.

## Le 13 `v0.1` scoperte

### A · Frontend e schermate — 5 feature

`UI-FRONTEND-SHELL` `IMPLEMENTING` · `UI-FRONTEND-MAIN-MENU` `SPECIFIED` ·
`UI-FRONTEND-MATCH-FLOW` `SPECIFIED` · `UI-FRONTEND-PAUSE` `SPECIFIED` ·
`UI-REPLAY-VIEWER` `IMPLEMENTING`

**Azione suggerita: `DECISIONE RICHIESTA`.**

Sono menu, pausa, schermata di risultato e lista dei replay: il contorno della partita, non le sue
regole. Una Wiki di vertical slice può legittimamente ignorarli; una Wiki di gioco pubblicato no.

Se la risposta è sì, **una pagina sola** le copre tutte e cinque — non cinque pagine. Il momento
naturale è quando `PROD-PACKAGED` chiude: prima, si documenterebbe una schermata che cambia ancora.

### B · Linguaggio delle icone — 1 feature

`UI-ICON-LANGUAGE` `IMPLEMENTING` — «HUD Icon Language»

**Azione suggerita: `NUOVA PAGINA CANDIDATA`.**

È l'unica del gruppo UI che il giocatore incontra **dentro** la partita: se un'icona significa
qualcosa, saperlo cambia una decisione. Nessuna pagina la copre.

⚠️ Vincolo dichiarato: la pagina deve **linkare** il manifest tecnico delle icone, non ricopiarlo.
Un secondo catalogo di icone è nell'elenco di ciò che il §1.4 dell'handoff vieta.

### C · Partita non presidiata — 1 feature

`MATCH-AUTOBATTLE` `IMPLEMENTING` — «bot contro bot, dall'avvio al risultato»

**Azione suggerita: `ESTENDI ESISTENTE` → `Guida/avversario-bot.md`.**

La pagina esiste e ha già 5 feature mappate, ma **non nomina** il bot-contro-bot — verificato: zero
occorrenze di *autobattle*, *bot contro bot*, *non presidiata*. È l'unica candidata sensata, e serve
un paragrafo prima del ref: mappare una feature su una pagina che non la descrive sposta il buco,
non lo chiude.

Nota: il comando esiste già ed è documentato in `Tecnica/tactical-designer.md` §3
(`rt.Match.Autobattle`). La pagina del giocatore direbbe **perché** serve, non come si invoca.

### D · Dati e contenuti — 3 feature

`DATA-STABLE-IDS` `RELEASE_READY` · `DATA-ASSET-PIPELINE` `RELEASE_READY` ·
`DATA-HASH` `RELEASE_READY`

**Azione suggerita: `NESSUNA PAGINA` per due, `DECISIONE` per una.**

| | |
|---|---|
| `DATA-ASSET-PIPELINE` | `NESSUNA` — pipeline di build, nessuna domanda del lettore |
| `DATA-STABLE-IDS` | `DECISIONE` — ha un aggancio reale: `Meta/Character-Wiki-Guide.md` distingue già display name e `CharacterId`, ed è la regola che il rename `D-130` ha reso necessaria. Candidata a una gemella dei personaggi, non a una pagina nuova |
| `DATA-HASH` | `DECISIONE` — «hash di regole e contenuti» è **il meccanismo** che rende verificabile lo *«stesse regole»* del determinismo. **Non l'ho mappata** su `turnlog-e-determinismo-scheda-dati` di proposito: quella gemella parla dell'hash del **TurnLog**, che è un'altra cosa, e confonderli creerebbe esattamente l'ambiguità che quella pagina esiste per togliere |

### E · Produzione e stress — 3 feature

`PROD-PERFORMANCE` `IMPLEMENTING` · `PROD-PACKAGED` `IMPLEMENTING` ·
`STRESS-4V4` `IMPLEMENTING`

**Azione suggerita: `NESSUNA PAGINA`.**

Budget di performance, verifica su build packaged, stress 4v4: sono criteri di rilascio, non
contenuto. Il loro stato è già visibile nelle viste generate (`Stato-del-progetto`,
`Stato-delle-feature`), che è il posto giusto. Una pagina Wiki aggiungerebbe solo un secondo posto
da tenere allineato.

## Le 21 non-`v0.1` scoperte

Fuori scope per questo giro: documentare una feature `v0.2`+ prima che la sua forma sia decisa è il
modo in cui nasce una pagina da riscrivere. Si rivalutano quando entrano in una release.

## Un difetto del gate, trovato per caso

`deploy --check` risponde `0` anche quando una pagina porta blocchi di feature che **non la
referenziano più**.

È stato osservato in diretta: `Tecnica/turnlog-e-determinismo.md` ha continuato a esporre cinque
blocchi generati mentre il registry aveva **zero** riferimenti a quella pagina, e il gate restava
verde. Il generatore inserisce quando manca e sostituisce quando c'è — **non rimuove**, e non
segnala.

Conseguenza pratica: il gate protegge dai blocchi *mancanti o stantii*, non da quelli **orfani**. Un
ref rimosso lascia sulla pagina uno stato che nessuno aggiornerà più, e nessun comando lo dice.

**Azione suggerita: `NUOVA ISSUE CANDIDATA`** — un controllo che segnali i blocchi presenti sulla
pagina ma non più dichiarati dal registry. Una riga di output, e chiude una classe intera di
divergenze silenziose.

## Nota operativa — concorrenza sul registry

Durante questa sessione i riferimenti aggiunti a `feature-registry.yaml` sono stati **persi due
volte** e riapplicati. Verificato che non è il tool: né `deploy --check` né `deploy --write`
riscrivono il YAML (misurato per md5 prima e dopo). La causa è la scrittura concorrente dello stesso
file da due parti.

Prima di riprendere il lavoro sul registry conviene che il file sia committato o chiuso da un lato
solo.
