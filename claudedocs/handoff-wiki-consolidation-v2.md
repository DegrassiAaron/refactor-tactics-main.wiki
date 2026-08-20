# Handoff — Consolidamento Wiki RefactorTactics (v2)

> Sostituisce `RefactorTactics_Claude_Wiki_Master_Consolidation_2026-08-17.md`, cancellato dopo la
> review. Motivazioni delle modifiche: [`spec-panel-wiki-consolidation-2026-08-17.md`](spec-panel-wiki-consolidation-2026-08-17.md).
>
> **Misure alla data della review** — Wiki `6d4694c` (master, pulita) · main `51b5d911` ·
> 91 pagine `.md` · 68 file in `images/` · 120 feature nel registry (ultimo audit `2094b86`, 2026-08-08).
>
> **Questo file non è una pagina Wiki.** Vive in `claudedocs/`, non tracciato. Se finisse committato
> diventerebbe una pagina pubblicata.

---

## Gate 0 — deciso: entrambi, in pagine gemelle

**Decisione dell'autore (2026-08-17):** la Wiki resta un **manuale del giocatore** e ospita **anche**
la reference del proprietario, in **pagine gemelle** separate.

La decisione non è un compromesso: è la convenzione che la Wiki **ha già**, oggi deployata su quattro
personaggi — `Personaggi/gadget.md` ↔ `Personaggi/gadget-scheda-dati.md` (idem `phase`, `riktor`,
`wraith`). Il contratto è scritto in pagina (`Personaggi/gadget.md:175-181`):

> «Questa pagina risponde a *come si gioca*; quella risponde a *quali sono i numeri*, e tenerle
> distinte è la ragione per cui la ristrutturazione player-first le ha scritte in due posti.»
> … è un documento **separato per scelta**.

Il lavoro non è quindi inventare un modello, ma **estenderlo dai personaggi ai sistemi**. Le regole
operative sono al §4-bis, e vanno lette prima di creare qualsiasi gemella.

---

## 1. Regole di ingaggio

Invariate rispetto al documento originale, e valgono anche per questo file:

1. **Prima misura, poi modifica.** Registrare i due HEAD prima di iniziare.
2. **Cerca prima di creare.** `git grep` del concetto e dei sinonimi, in italiano e in inglese.
3. **Non promuovere una proposta a canone** durante un consolidamento.
4. **Non creare un secondo** Decision Log, Feature Registry, catalogo azioni, manifest icone,
   roadmap tracker, scenario registry o balance source.
5. **Non creare, modificare o chiudere issue GitHub.**
6. **Le immagini non sono autorità.** Se un'immagine contraddice il canone, si corregge la pagina
   o si rigenera l'immagine.

## 2. Chi ha ragione, in ordine

L'ordine di precedenza esiste già (`Meta/Wiki-Guide.md:5`) e non si riscrive:

> piano canonico → ADR → roadmap → cataloghi di bilanciamento → Wiki

La Wiki **non è normativa**. Un conflitto fra pagina Wiki e owner doc si risolve a favore
dell'owner doc, e si registra in `docs/DOC_CONFLICT_MATRIX.md` del repo principale — non in una
pagina Wiki nuova.

## 3. Stato: si usa quello che esiste, su due assi

**Asse implementazione — generato, non si tocca a mano.** 8 stati dal Feature Registry
(`IDEA` → `DESIGNED` → `SPECIFIED` → `IMPLEMENTING` → `TESTABLE` → `INTEGRATED` → `RELEASE_READY`
→ `DONE`), iniettati come blocchi `RT_FEATURE_STATUS` sotto `## Stato di sviluppo`. Rigenerazione:
`python scripts/feature_registry.py wiki`.

**Asse autorità di design — dagli header degli owner doc.** `CURRENT` / `PROPOSED` / `LEGACY`,
nella forma già usata dal repo principale (`docs/gameplay/spec-economia-del-turno.md:3`).

Nessun terzo vocabolario. `IMPLEMENTED` non si scrive mai a mano: è ciò che il registry chiama
`TESTABLE` o oltre.

## 4. Struttura: si estende, non si ricostruisce

Prima di creare una pagina, consultare questa mappatura. Azioni ammesse: `ESTENDI`, `CREA`.
`RINOMINA` non è ammessa in questo giro.

La colonna «Gemella» applica il test del §4-bis: `SÌ` solo dove esiste una domanda che la pagina
del giocatore **non deve** rispondere.

| Concetto | Pagina esistente | Azione | Gemella |
|---|---|---|---|
| Anatomia del turno | `Guida/struttura-del-round.md`, `Guida/il-turno-simultaneo.md` | ESTENDI | SÌ — macro-fasi, ADR-0003 |
| Action economy | `Guida/azioni-e-movimento.md` | ESTENDI (§5) | SÌ — i quattro budget, D-114/D-028 |
| Reaction system | `Guida/reazioni-overwatch-e-previsioni.md`, `Meccaniche/overwatch.md` | ESTENDI (§6) | SÌ — ADR-0004, E14 `SPECIFIED` |
| Mappa tattica | `Meccaniche/griglia-e-geometria.md`, `Meccaniche/topologia-dinamica.md` | ESTENDI | SÌ — cell/edge/volume/render |
| Facing / cover / LOS | `Meccaniche/facing-e-direzionalita.md`, `Meccaniche/coperture.md` | ESTENDI | SÌ — ADR-0008, policy di pivot |
| Percezione e rumore | `Guida/visibilita-rumore-e-informazione.md` | ESTENDI | SÌ — canali informativi, privacy |
| Ambiente | `Guida/mappa-terreni-e-ambiente.md`, `Meccaniche/acqua-e-elettricita.md`, `fuoco-e-stati.md` | ESTENDI | no — la regola è già in lingua giocatore |
| Planning e coordinazione | `Guida/planning-e-coordinazione.md` | ESTENDI | SÌ — invariante di rete e privacy (§9) |
| Determinismo / TurnLog | `Tecnica/turnlog-e-determinismo.md` | ESTENDI | SÌ — hash, replay player vs verifier |
| Tactical Designer | `Tecnica/tactical-designer.md` | ESTENDI | **no** — *previsto SÌ, smentito dal §14*: è già una pagina da sviluppatore, non ha l'altra metà |
| Personaggi | `Personaggi/` (41 schede) + `Meta/Character-Template.md` | ESTENDI | **già fatto** — 4 gemelle su 4 eroi v0.1 |
| Fazioni e lore | `Fazioni/` (4 pagine) | ESTENDI | no — ma il lore non ratificato resta fuori (§8) |
| Porte / ponti / collisioni / obiettivi | `Meccaniche/` | ESTENDI | no — pagine di regola singola |
| **Rubble / debris** | *nessuna* | CREA — verificare prima i 5 doc correnti in main | da valutare dopo |
| **Auxiliary Units** | *nessuna* | CREA — verificare prima i 7 doc correnti in main | da valutare dopo |

Le pagine nuove nascono **in italiano, kebab-case, nella cartella di dominio**, conformi a
`Meta/Page-Template.md`. Le immagini vanno in `images/` seguendo `images/README.md`.

## 4-bis. Pagine gemelle — regole operative

**Il taglio è per domanda, non per argomento.** È questo che impedisce alle gemelle di diventare due
fonti per la stessa regola — il difetto che il §1.4 vieta.

| | Pagina del giocatore | Gemella |
|---|---|---|
| Risponde a | «come funziona per me, e cosa decido in partita» | «qual è il modello, quali sono gli id, chi ne è owner, cosa è ancora aperto» |
| Lingua | «copertura bassa» | «cover direzionale su edge» |
| Contiene | regole giocabili, esempi, consigli | id feature, id scenario, ADR e decisioni, termini del codice, stato `SPECIFIED` vs implementato |
| Non contiene | mai un id, un ADR o un nome di classe | mai una riscrittura della regola in lingua giocatore |

**Invariante.** Se le due pagine direbbero la stessa frase, la frase sta in **una sola** delle due —
e l'altra la linka. Una gemella che spiega di nuovo la regola è un errore, non un approfondimento.

**Nome e posizione.** Suffisso `-scheda-dati`, stessa cartella, stesso slug:
`Guida/azioni-e-movimento.md` → `Guida/azioni-e-movimento-scheda-dati.md`. È la convenzione già
deployata: non se ne apre una seconda. *(Piccola incoerenza ereditata: il filename dice «scheda
dati», la prosa di `gadget.md:176` dice «scheda tecnica». Uniformare la prosa, non i filename.)*

**Quando una gemella non va creata.** Il test è una domanda sola: *esiste qualcosa che la pagina del
giocatore non deve dire?* Se la risposta è no, la gemella sarebbe un doppione più povero
dell'originale. Pagine di regola singola — `porte`, `ponti`, `collisioni` — non ne hanno bisogno.

**Navigazione.** La gemella si raggiunge **dal fondo della pagina del giocatore**, sotto
`## Per sviluppatori`, come fa `gadget.md:175`.

> 🔄 **Regola emendata dall'autore il 2026-08-17.** Diceva: *«le gemelle non entrano nella Sidebar»*,
> ed era stata dedotta dal fatto che le quattro schede personaggio non c'erano. La deduzione era
> troppo larga: la Sidebar ha **già** una `## 🛠️ Developer Zone`, quindi una vista non-giocatore
> esiste e le gemelle di sistema le appartengono.
>
> Forma adottata: una sotto-sezione `### 📄 Schede dati` dentro la Developer Zone — **non** sette voci
> in fondo a una lista che ne aveva già nove. Le etichette sono quelle della pagina del giocatore,
> perché il titolo della sezione dice già che sono schede dati.
>
> **Le schede dei personaggi restano fuori**, e non è un'incoerenza: sono per-eroe, si raggiungono
> dalla scheda dell'eroe, e quattro voci in più direbbero al lettore della Sidebar una cosa che nella
> pagina del personaggio è già evidente.

**Le decisioni aperte si linkano, non si copiano.** Una gemella punta a
`docs/OPEN_DECISIONS.md` e `docs/DOC_CONFLICT_MATRIX.md` del repo principale. Copiarne il contenuto
crea il secondo Decision Log vietato dal §1.4.

**Conseguenza fuori dal repo Wiki, da non dimenticare.** I blocchi `RT_FEATURE_STATUS` arrivano da
`wiki_refs: wiki:<PageName>` in `docs/roadmap/feature-registry.yaml` del **repo principale**, e il
riferimento risolve **per nome di pagina**. Una gemella nuova non riceve alcun blocco finché quel
file non la nomina. Ogni gemella creata qui implica quindi una modifica là, e le due cose vanno
committate insieme o il gate del §10 le segnala.

## 5. Action economy — la correzione più importante

Il documento originale dava come baseline tre slot. L'owner corrente
(`docs/gameplay/spec-economia-del-turno.md`) dice che i budget sono **quattro**:

1. **gli slot** — un movimento, un'azione principale, una reazione;
2. **i Movement Point** — budget proprio del movimento;
3. **il budget di pivot** — in step (D-060, ADR-0008);
4. **cooldown e risorsa firma** — ogni quanto un'abilità è ripetibile.

Il pezzo che serve al giocatore è la *forma*, non l'elenco: **non è un sistema di Action Point.**
La legalità è strutturale — `Guard` e `BasicAttack` non si sommano perché occupano la stessa cosa,
non perché il totale sfori. La proposta di sostituire gli slot con una capacità numerica è stata
**respinta** (D-114, 2026-08-12, issue #604): il peso di un'azione forte si paga in **drawback
dichiarato**, non in costo.

Precisazioni da non perdere:
- **Overwatch** occupa il **Main slot**, non il Reaction slot. Prepara un comportamento reattivo e
  genera `ReactionOpportunity`. Il suo ciclo di vita è quello di una Prepared Reaction, l'economia
  resta Main.
- **Brace** occupa il Main slot **ed è l'accesso al Reaction Profile** (D-047): prepara a reagire,
  *come* reagisce lo dice il profilo. Descriverlo solo come «Main Action» è corretto e inutile.
- **Charge** non è una Main Action: è special movement / famiglia Dash.
- **Fast Reaction non è un quarto slot.**

## 6. Reaction system — le quattro distinzioni

La parte concettualmente più solida del documento originale, conservata intatta:

- **`ReactionOpportunity`** — evento runtime deterministico. La grammatica esatta (0 risposte legali
  → nessuna scelta; 1 → policy; 2+ → Decision Boundary) va letta su ADR-0004, non riscritta.
- **Fast Reaction** — risposta live *dentro* la Resolution. Non è Planning, non è uno slot, non è
  una macro-fase. `FastReactionDuration = 3.0 s`, timeout `HOLD` (ADR-0004 §8): è **baseline di
  sistema per ogni Fast Reaction, non solo per l'Overwatch**.
- **Predictive Action** — dichiarata interamente nel Planning, trigger deterministico, hit/whiff
  automatico, **zero input live**. Usa il normale action framework.
- **Conditional Intent / Delayed** — da non confondere con le precedenti.

Da chiarire prima di scrivere: `FastSelect`, «preferred response» e `PreferredResponse / Quick
Confirm` sono lo stesso meccanismo o tre cose diverse? Se sono lo stesso, un nome solo.

## 7. Stato verificato su `51b5d911` — non ri-verificare

Escluso `docs/archive/`. Questa tabella sostituisce le esitazioni del documento originale.

| Concetto | Stato | Owner |
|---|---|---|
| Macro-fasi `Prep → Dash → Blast → Move → Cleanup` | deciso | ADR-0003 |
| `FastReactionDuration = 3.0 s`, timeout `HOLD` | deciso | ADR-0004 §8 |
| Decision Time Bank | recepito (14 doc) | — |
| Reaction Clash / contested opportunity | **deciso, non implementato** (`SPECIFIED`) | `spec-reaction-clash-e14.md`, D-047/048/049 · «E14 non parte prima di E13» |
| Map Editor · Scenario Composer · Tactical Designer | recepiti (7 · 5 · 7 doc) | — |
| Skill Workbench | recepito (4 doc) | — |
| Auxiliary Units · rubble/debris | recepiti (7 · 5 doc) | — |
| Harmonic Factor / Harmonic Coupling | **assente (0 occorrenze)** | — |
| The Refactor / The Revision (lore) | **assente (0 occorrenze)** | — |
| «Balance Ground» (il nome) | **assente (0 occorrenze)** | — |

## 8. Registro input d'autore non recepiti dal repo

`OWNER CHAT INPUT — NOT YET RECEIVED IN MAIN`. Sono il motivo per cui il documento originale è
stato conservato in forma ridotta invece che semplicemente cancellato. Vanno trattati come
`PROPOSED`, mai come canone, e la loro sede naturale è un owner doc nel repo principale — non una
pagina Wiki.

**8.1 Harmonic Factor (HF)** — non tutti i reagenti ambientali contribuiscono allo stesso modo a
una reazione. Obiettivo dichiarato: evitare che l'ambiente sostituisca del tutto uno specialista
della squadra. `HF` rappresenta il peso del reagente. Categorie discusse: elemento prodotto
attivamente dal player · elemento persistente/preparato · elemento già presente nell'ambiente.
**Nessun coefficiente numerico è stato deciso.**

**8.2 Worldbuilding — «The Harmonic Discovery» (opzione B, preferita dall'autore)** —
`Harmonic Coupling` come fenomeno fisico; `Refactor` come riconfigurazione macroscopica risultante;
`The Refactor` come primo grande evento storico riconosciuto. Esplorazioni collegate, non ratificate:
verità frammentata fra le fazioni; possibile organizzazione ombra «The Revision»; «The Refactor non
è stato il primo».

**8.3 Arcane** — direzione discussa: non trattarlo come un elemento equivalente ad acqua/fuoco/
elettricità, ma come asse armonico / stato / operazione, con `Dissonance`, `Decoupled`, anomalie
ARC. Nessuna decisione nel repo.

**8.4 «Balance Ground»** — 🔴 **corretto il 2026-08-17: questa voce era sbagliata.**

Era registrata come input d'autore non recepito, sulla base di un `grep` della **frase** «Balance
Ground» — che in effetti non compare in prosa. Ma `RT-FEAT-TOOL-BALANCE-GROUND` **esiste**: feature
`v0.1`, roadmap `E1.2`, «Banco di prova del bilanciamento», stato `IMPLEMENTING 3/6`, presente in
Decision Log, registry e featuremap.

Non è una proposta da ratificare: è lavoro iniziato. E il competence gate dei bot — *un risultato
bot-contro-bot non è evidenza di bilanciamento finché non si sa che il bot sa usare la capability
misurata* — è già scritto in `Tecnica/tactical-designer.md` §5.

**Lezione di metodo, che vale per le altre voci del §8**: cercare un concetto per frase in linguaggio
naturale non basta quando il progetto lo nomina con un id. Il `grep` va ripetuto sulla forma
`RT-FEAT-*` e sul kebab-case prima di dichiarare qualcosa «non recepito».

**8.5 Dettagli minori da confrontare con l'owner doc corrente prima dell'uso** — la finestra di
reaction collegata visivamente alla cella dell'evento con linea/callout (solo leggibilità: non
cambia resolver, privacy o timeout) · i cilindri graybox giudicati «troppo grandi» rispetto alla
cella, senza un rapporto misurato · la roadmap rubble v0.1→v1.0 · la customizzazione delle
auxiliary equipaggiabili come direzione vicina alla v1.0.

## 9. Invarianti che non si negoziano

- **Privacy**: un client nemico non deve ricevere pacchetti contenenti il planning avversario.
  Niente intenti completi su Actor globalmente replicati. Nessun workaround, nemmeno suggerito.
- **Determinismo**: stesso snapshot + stesse regole/versioni + stesso seed = stesso risultato. Le
  animazioni non decidono l'esito.
- **Quattro cose distinte**: cell, edge, volume/occupancy, render/mesh. Il runtime non interroga la
  mesh come autorità.
- **Bot**: dichiarare capability e blind spot; nessun risultato di un bot incompetente vale come
  evidenza di balance.

## 10. Definition of Done — comandi, non opinioni

**Gate automatici.** Tutti e tre devono passare; il primo è il rischio operativo principale, perché
spostare o riscrivere pagine rompe i blocchi generati — e perché **oggi non passa**.

> **Misura del 2026-08-17**, Wiki `6d4694c` contro main `51b5d911`: `pagine da aggiornare: 5` —
> `Meccaniche/griglia-e-geometria.md`, `Meccaniche/porte.md`, `Meccaniche/topologia-dinamica.md`,
> `Stato-delle-feature.md`, `Stato-del-progetto.md`. È il drift del §11.1: va azzerato **prima** di
> iniziare, altrimenti non si distingue il disallineamento pregresso da quello introdotto dal lavoro.

```bash
# 1. dal repo principale — deve rispondere: pagine da aggiornare: 0
python scripts/feature_registry.py deploy --wiki-root <clone-wiki> --check

# 2. dal repo Wiki — aderenza al template (Meta/Page-Template.md)
for s in "## In breve" "## Esempio" "## Cosa deve ricordare il giocatore" \
         "## Stato di sviluppo" "## Fonti normative"; do
  printf "%-40s %3d\n" "$s" $(grep -rl "^$s" --include=*.md Guida Meccaniche Tecnica Fazioni | wc -l)
done

# 3. link interni [[...]] senza pagina corrispondente
```

**Tabella prima/dopo**, con numeri: pagine `.md` · blocchi `RT_FEATURE_STATUS` · link rotti ·
immagini pubblicate · immagini orfane in `images/`.

**Giudizio dell'autore** (senza checkbox — non sono criteri, sono opinioni, e vanno lette come tali):
la Sidebar è leggibile? nessuna coppia di pagine definisce la stessa regola? nessun roster legacy è
presentato come corrente?

## 11. Fase 1 — un taglio verticale, con condizione di uscita

Non dieci fasi. Una, su un solo dominio, per dimostrare che il metodo regge:

1. **azzerare il drift**: rigenerare le viste del registry (`--write`), verificare che
   `pagine da aggiornare` sia `0`, registrare i due HEAD. Le viste dichiarano `2094b86`, main è a
   `51b5d911`, e il check ne trova 5 disallineate;
2. scegliere **un** dominio — raccomandato: **reaction system**. Ha owner doc solidi (ADR-0004,
   `spec-reaction-clash-e14.md`), una pagina giocatore esistente
   (`Guida/reazioni-overwatch-e-previsioni.md`), ed è l'unico caso dove la gemella ha subito
   qualcosa di vero da dire che il giocatore non deve leggere: E14 è **decisa e non implementata**;
3. estendere la pagina del giocatore secondo `Meta/Page-Template.md`, con `## Fonti normative` verso
   gli owner doc;
4. creare **una** gemella, `Guida/reazioni-overwatch-e-previsioni-scheda-dati.md`, secondo il §4-bis,
   e aggiungere il suo `wiki_refs` in `docs/roadmap/feature-registry.yaml` nel repo principale;
5. eseguire i tre gate del §10;
6. **condizione di uscita**: i tre gate passano, la gemella riceve i suoi blocchi generati, e nessuna
   frase compare in entrambe le pagine.

Solo dopo si decide se e come proseguire sugli altri domini. Il modello gemellare si valuta su
**una** coppia prima di applicarlo a nove.

### Esito — Fase 1 chiusa il 2026-08-17

| Gate | Prima | Dopo |
|---|---|---|
| `deploy --check` | `5` pagine da aggiornare | **`0`** |
| Aderenza al template (`In breve` / `Esempio` / `Cosa ricordare`) | 8 / 5 / 8 | **9 / 6 / 9** |
| Link interni non risolti | 5, di cui 3 falsi positivi di case e 2 nodi Mermaid | **invariato, zero introdotti** |
| Prosa condivisa fra le due gemelle | — | **0 righe** (5 comuni: path delle fonti e boilerplate del template) |

Commit — nessun push, nessun merge:

- Wiki, branch `docs/wiki-consolidation-fase1`: `3bce93f` (riallineamento), `80f9ac6` (coppia gemella)
- Gioco, branch `docs/wiki-twin-reactions`: `fe5bd62e` (10 `wiki_refs`)

**Ordine di merge obbligato.** `wiki:<PageName>` risolve per nome nel clone: se il commit del registry
arriva prima che la pagina sia pubblicata, il ref non si risolve. La Wiki va merciata su `master`
**prima o insieme**, mai dopo.

**Lezione per le prossime otto gemelle.** Il generatore inserisce i blocchi di una pagina nuova **in
cima**; vanno spostati sotto `## Stato di sviluppo` e il gate deve tornare `0` dopo lo spostamento —
è la verifica che `insert_block` sostituisce sul posto invece di reinserire. Ha funzionato su 10
blocchi al primo tentativo.

### Fase 2 — economia del turno e percezione, 2026-08-17

Tre coppie gemelle su nove. Gate: `deploy --check` = `0`; template 8/5/8 → **11/8/11**; zero link
introdotti; prosa condivisa fra gemelle = **0** su tutte e tre le coppie (le righe comuni sono i path
delle fonti e il boilerplate del template).

Commit Wiki `887c25d`, `571af4e` · registry `dddfc071`.

**Due difetti trovati e corretti** in `visibilita-rumore-e-informazione.md`: «Tre livelli di
conoscenza» seguito da quattro voci — il titolo era giusto, `UltimoContatto` è **memoria**, non un
quarto stato (D3, persistenza 1 turno) — e una sezione `## Stato reale nella v0.1` scritta a mano,
che `Meta/Page-Template.md` §2 dichiara **sostituita** dal blocco generato.

**Due gap segnalati, non risolti** — richiedono una decisione dell'autore:

| | |
|---|---|
| `GAP-1` | `Tecnica/turnlog-e-determinismo.md` ha **0 `wiki_refs`**: una pagina su un pilastro senza alcuna copertura di stato. Quali feature la mappano è una decisione, non un'inferenza |
| `GAP-2` | Due blocchi generati **si contraddicono**: `RT-FEAT-ACTION-GENERIC` (verificato 2026-08-08) dice «`Overwatch` non esiste ancora», `RT-FEAT-REACTION-OVERWATCH` (verificato 2026-08-16) dice che apre la finestra e la registra nel TurnLog dal 2026-08-14. Non è un difetto della Wiki: è una nota del registry rimasta indietro |

### Fase 3 — planning e facing, 2026-08-17

Cinque coppie gemelle su nove. Gate: `deploy --check` = `0`; template → **13/10/12**; zero link
introdotti; **zero** duplicati non-citazione su tutte e cinque le coppie.

Commit Wiki `37eb71b`, `1e0b3a0` · registry `178bbea1`.

`facing-e-direzionalita.md` è il caso che ha validato il modello: conteneva **tre** sezioni da
gemella. Le domande aperte e la fotografia datata degli scenari sono passate di là; la sezione
scritta a mano *«che cosa il gioco esegue già»* è stata **rimossa e non spostata**, perché il blocco
generato la dice meglio — e perché aveva già invecchiato in silenzio una volta, dichiarando la
meccanica non implementata fino al 2026-08-13 mentre `E16` era chiusa dal 09.

**La regola che ne esce:** lo stato non si scrive a mano da **nessuna** delle due parti della coppia.
La gemella non è il posto dove parcheggiare lo stato scritto a mano — è il posto dove sta ciò che il
registry non sa dire: owner, tipi, decisioni chiuse e aperte, trappole.

### Fase 4 — mappa tattica e turno, 2026-08-17

**Sette domini su nove.** Gate: `deploy --check` = `0`; template → **13/10/13**, `Fonti normative`
29 → **32**; zero link introdotti; **zero** duplicati non-citazione su tutte le coppie.

Commit Wiki `6793bad`, `8a9f176` · registry `e20fe552` (griglia), `aa6e814d` (turno).

> 🔴 Fino al 2026-08-17 questa riga citava un `9c1a…` **che non esiste in nessuno dei due repository**,
> affiancato da `RT-FEAT-CORE-TURN` — un feature id al posto di un hash. Era un segnaposto mai
> sostituito, e un segnaposto non fallisce mai: `git show 9c1a` esce 128, ma nessuno lo lancia su una
> riga di prosa. Gli hash reali sono misurati con `git log --oneline origin/main..HEAD`.

**Il turno non ha prodotto una scheda dati, ed è il risultato più importante della fase.** La coppia
esisteva già: `struttura-del-round` si dichiara «Pagina Developer Zone» e rimanda a
`il-turno-simultaneo`. Creare una terza pagina avrebbe rispettato la convenzione di nome violando la
regola anti-duplicazione — il contrario del punto. È stata riconosciuta e normalizzata: contratto
gemellare dichiarato, link di ritorno aggiunto, `RT-FEAT-CORE-TURN` mappata anche sulla pagina del
giocatore, che non aveva **alcuna** copertura di stato.

**Il pattern è ormai confermato.** Quattro pagine su sette avevano una sezione di stato **scritta a
mano** — `Stato reale nella v0.1`, `Lo stato di questa pagina`, `Stato nel gioco` — e in due casi era
già **falsa**: la griglia diceva «previsto per la v0.2» per due feature passate a `v0.1`, il facing
diceva «non implementata» con `E16` chiusa da quattro giorni.

### Cosa resta

| | |
|---|---|
| Domini | **Tactical Designer** · **determinismo** (bloccato da `GAP-1`) |
| `Meccaniche/coperture.md` | probabilmente **nessuna gemella**: pagina di regola singola, ha già `In breve` e `Cosa deve ricordare` |
| `GAP-3` *(nuovo)* | Altre **sei** pagine con stato scritto a mano: `che-cose-refactortactics`, `la-tua-prima-partita` e le quattro schede personaggio. Su queste ultime i blocchi generati stanno anche **in cima** invece che in fondo |

### Fase 5 — GAP-1 chiuso, 2026-08-17

**Otto coppie su nove.** Gate: `deploy --check` = `0`; template → **14/10/13**; `Fonti normative`
**33**; zero link introdotti; **zero** duplicati non-citazione su tutte e otto le coppie.

Commit Wiki `9dbf931`, `49dc7d2`.

**GAP-1 non era una svista di mappatura: era una destinazione sbagliata.** Le due feature che si
chiamano letteralmente come la pagina — *«Snapshot e resolver deterministico»* e *«TurnLog, reason
code, hash e replay»* — puntavano a `regole-fondamentali`. Cinque feature ora mappano
`turnlog-e-determinismo`, ognuna giustificata da una sezione della pagina.

I blocchi hanno **smentito la riga che stava al loro posto**: la pagina dichiarava a mano
«implementato e verificato», e `RT-FEAT-TEST-GOLDEN` è `IMPLEMENTING 3/8`. Quinta sezione di stato
scritta a mano, terza che era falsa.

### `GAP-4` — la copertura wiki del registry, misurata

**45 feature su 120 non hanno alcun `wiki_refs`. 24 sono `v0.1`.** GAP-1 era un caso di questo, non
un caso a sé. L'elenco `v0.1` include aree intere senza pagina: frontend (`SHELL`, `MAIN-MENU`,
`MATCH-FLOW`, `PAUSE`), dati (`DATA-HASH`, `DATA-STABLE-IDS`, `DATA-ASSET-PIPELINE`), produzione
(`PROD-PACKAGED`, `PROD-PERFORMANCE`, `STRESS-4V4`), formato partita (`MATCH-FORMAT`,
`MATCH-PACING`, `MATCH-AUTOBATTLE`).

Non tutte meritano una pagina Wiki — ma la decisione va presa, non ereditata dal silenzio. È il
candidato naturale per il `Wiki-Issue-Gap-Report` del §12.

### Registry non committato — richiede l'autore

`docs/roadmap/feature-registry.yaml` contiene **due** modifiche non committate:

1. i miei `wiki_refs` per la coppia del determinismo (10 righe);
2. la **correzione di `GAP-2` scritta dall'autore**: `wiki_note` di `RT-FEAT-ACTION-GENERIC`
   rimisurato su `a3affe04`, con la scoperta che le clausole false erano **due**, non una.

Non l'ho committato per non firmare la seconda. Va committato dall'autore, e **prima o insieme** al
branch della Wiki.

### Ripresa del 2026-08-17 — due difetti che le quattro fasi avevano lasciato aperti

Sessione interrotta e ripresa. Rimisurato tutto invece di fidarsi dell'esito scritto sopra, e i gate
del §10 non erano dove il documento li dichiarava.

**`generate --check` era rosso, e nessuna fase se n'era accorta.** Il §11 ricorda che una gemella
implica una modifica in `feature-registry.yaml`; non dice che quel file ha una **vista generata**,
`docs/roadmap/feature-registry.json`, che va rigenerata nello stesso commit. Le cinque commit del
registry l'hanno lasciata indietro. Baseline misurata sostituendo il YAML con quello di `origin/main`:
`generate` verde prima, rosso dopo — quindi il rosso era **del lavoro**, non pregresso. Rigenerata
con `python scripts/feature_registry.py generate`: 31 aggiunte nette, **esattamente** quante le righe
del YAML, e nient'altro nel diff. `wiki --check` è rosso anche sulla baseline — `roadmap-v0.1.md`,
pregresso e fuori da questo write-set.

**Il gate dei link diceva «invariato» perché il totale non si muoveva.** `13` prima e `13` dopo, ma
gli insiemi non coincidevano: il path immagine relativo di `23_facing-scenario-coverage-snapshot.png`
era **migrato** dalla pagina madre alla gemella insieme alla sezione spostata in Fase 3. Un difetto
che cambia file a totale fermo è invisibile a un conteggio, e va cercato con `comm` sui due insiemi.
Corretto in `facing-e-direzionalita-scheda-dati.md:65` (`../images/` → `images/`, la base della Wiki
è la radice): ora **12**, zero introdotti, uno risolto.

> ⚠️ **Trappola di misura, per chi rifà questi gate.** L'output di `check-docs-links.py` contiene un
> `—` in cp1252: `grep` lo classifica come binario, stampa `Binary file (standard input) matches` e
> **smette di emettere righe**. Il primo confronto è tornato «insiemi identici» per questo, non
> perché lo fossero. Serve `grep -a` con `PYTHONIOENCODING=utf-8`.

Stato dei gate del §10 alla ripresa: `deploy --check` = **0** · template **13/10/13**, `Fonti
normative` **32** · link **12** (zero introdotti dal lavoro).

## 12. Referti — fuori dalla Wiki pubblicata

`Wiki-Consolidation-Audit`, `Wiki-Visual-Manifest`, `Wiki-Issue-Gap-Report`: in `claudedocs/`
(non tracciato) o nel repo principale sotto `docs/`. Mai come pagine Wiki: la Wiki del giocatore
non ospita il referto della propria manutenzione.

L'Issue Gap Report resta una tabella di **candidati**, e nessuna issue viene creata.

## 13. Git

Branch dedicato per lo staging, per esempio `docs/wiki-consolidation-fase1`. Commit piccoli.

**Vincolo del wiki repo**: GitHub pubblica **solo il branch di default** e non supporta pull
request sui wiki. Finché il lavoro resta sul branch non è visibile a nessuno; la pubblicazione
richiede il merge su `master`. Nessun push o merge automatico senza istruzione esplicita.

---

## 14. Fase 6 — Tactical Designer, 2026-08-17

**I nove domini sono chiusi.** Otto coppie gemelle, e il nono deliberatamente **senza**.

Gate: `deploy --check` = `0`; template **14/10/13**; `Fonti normative` **34**; zero link introdotti;
zero duplicati non-citazione. Commit Wiki `f3aefdb`.

`Tecnica/tactical-designer.md` **non produce una scheda dati**, ed è la risposta corretta al test del
§4-bis: è uno strumento d'authoring, non esiste una pagina giocatore corrispondente e non deve
esistere. Una gemella sarebbe stata una pagina senza l'altra metà. Il caso completa quello del turno:
là la coppia esisteva già sotto un altro nome, qui non ne serve una.

Il problema era la **copertura**: cinque sezioni — cinque workspace — e una sola feature mappata. Ora
cinque, una per sezione. E i blocchi hanno smentito le etichette scritte nei titoli, **in due
direzioni opposte sulla stessa pagina**:

| Sezione | Diceva | Stato reale |
|---|---|---|
| §2 Costruire una situazione | *parziale* | `SCENARIO-COMPOSER` `DESIGNED 0/7`, release `future` |
| §3 Farla girare e leggerla | *esiste* | `DEBUG-CONSOLE` `IMPLEMENTING 3/6` |
| §5 Provare un bilanciamento | *non esiste* | `BALANCE-GROUND` `IMPLEMENTING 3/6` |

«Non esiste» è la più costosa delle tre: dice di non cercare una cosa che c'è a metà.

### Sesta e ultima forma dello stesso difetto

Le sezioni di stato scritte a mano trovate in sei posti diversi — `Stato reale nella v0.1`,
`Lo stato di questa pagina`, `Stato nel gioco` (due volte), la riga `implementato e verificato`, e le
etichette dentro i titoli. **Quattro su sei erano false.** Nessuna era stata scritta in malafede:
erano tutte vere quando qualcuno le ha scritte.

### `GAP-4` aggiornato

Feature `v0.1` senza alcun `wiki_refs`: **24 → 19**. Le cinque recuperate sono quelle del Tactical
Designer e del determinismo, tutte assegnate su evidenza di sezione, mai per assonanza di nome.

### Cosa resta

| | |
|---|---|
| `GAP-3` | Sei pagine con stato scritto a mano: `che-cose-refactortactics`, `la-tua-prima-partita`, e le quattro schede personaggio — dove i blocchi stanno anche **in cima** |
| `GAP-4` | 19 feature `v0.1` senza pagina. Non tutte ne meritano una: è la decisione che alimenta il `Wiki-Issue-Gap-Report` |
| Registry | Non committato: contiene i miei `wiki_refs` **e** la correzione di `GAP-2` scritta dall'autore |
