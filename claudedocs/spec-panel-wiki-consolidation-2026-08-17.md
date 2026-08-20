# Spec Panel — `RefactorTactics_Claude_Wiki_Master_Consolidation_2026-08-17.md`

> **Modalità**: critique · **Iterazioni**: 1 · **Formato**: detailed
> **Data review**: 2026-08-17 · **Wiki HEAD**: `6d4694c` (master) · **Main repo HEAD**: `51b5d911` (main)
> **Documento in review**: handoff operativo, 1645 righe, 43 sezioni, non tracciato in git.
> **Esito**: il documento è stato cancellato dopo la review su richiesta dell'autore. Il contenuto
> durevole è stato trasferito in [`handoff-wiki-consolidation-v2.md`](handoff-wiki-consolidation-v2.md).
>
> **Aggiornamento 2026-08-17** — C1 (attore primario) è stato **risolto dall'autore**: manuale del
> giocatore **e** reference del proprietario, in **pagine gemelle**. La convenzione esisteva già
> (`Personaggi/*-scheda-dati.md`, 4 coppie); le regole per estenderla ai sistemi sono al §4-bis
> della v2. C2, C3 e C4 restano aperti e non sono toccati dalla decisione.

## Panel

| Esperto | Lente | Perché è qui |
|---|---|---|
| **Alistair Cockburn** | attore primario, goal | Il documento non dice per chi è la Wiki |
| **Karl Wiegers** | qualità dei requisiti, DoD | 27 checkbox, quasi nessuno verificabile |
| **Gojko Adzic** | criteri eseguibili | Il gate automatico esistente non è citato |
| **Martin Fowler** | duplicazione, single source | Il documento propone di ricostruire ciò che esiste |
| **Michael Nygard** | failure mode, drift | Un solo fallimento previsto, quello meno probabile |
| **Lisa Crispin** | validazione | Come si dimostra che il lavoro è finito? |

---

## Sintesi in una riga

Il documento è **metodologicamente forte e fattualmente disallineato**: le regole di ingaggio
(§1, §3, §38, §43) sono di qualità professionale, ma sono state scritte senza leggere la Wiki
che pretendono di governare — che ha già struttura, template, vocabolario di stato e un gate
automatico. Applicato alla lettera, il documento viola tre delle proprie regole.

**Punteggi del panel** (giudizio motivato, non metrica calcolata):

| Criterio | Voto | Motivazione |
|---|---|---|
| Chiarezza del linguaggio | 8/10 | Prosa precisa, distinzioni concettuali nette (§3, §8.1) |
| Completezza del dominio | 8/10 | Copre 20+ sistemi; pochi buchi tematici |
| **Allineamento allo stato reale** | **3/10** | Ignora template, registry, sidebar e naming già in produzione |
| **Verificabilità (DoD)** | **2/10** | 27 checkbox, 1 misurabile, e non è quello che esiste già |
| Coerenza interna | 5/10 | §4/§5/§36 contraddicono §38; audience non risolta |
| Fattibilità dello scope | 3/10 | 10 fasi, ~30 pagine, 68+ immagini, nessuna regola di arresto |

---

## Findings — critici

### C1 · L'attore primario non è deciso, e i due candidati vogliono due Wiki diverse
**COCKBURN** · §0, §4, §36 · gravità: **critica** · categoria: requisiti

> «Ogni caso d'uso comincia con un attore e un goal. Qui l'attore cambia fra il §0 e il §4, e
> nessuno se ne accorge perché non è mai stato scritto.»

Il §0 dichiara l'obiettivo: *«reference umana per il proprietario del progetto»*. Il §36 chiede
una Home che parli di governance, ADR e provenance. Il §4 elenca `Technical-Architecture-Overview`,
`Determinism-Snapshot-TurnLog-Replay`, `Skill-Workbench`, `Balance-Ground`: pagine da sviluppatore.

La Wiki in produzione ha già deciso il contrario, per iscritto:

- `Meta/Wiki-Guide.md:3` — *«documentazione orientata al **giocatore**»*
- `Meta/Page-Template.md:48` — *«Il giocatore legge dall'alto, lo sviluppatore dal fondo»*
- `Meta/Page-Template.md:14` — *«il nome che userebbe lui. "Copertura bassa", non "Modello direzionale del bordo"»*

Sono due prodotti diversi. Un manuale del giocatore che spiega il Reaction Clash con i codici
D-047/D-048/D-049 ha fallito come manuale; una reference del proprietario che dice «copertura bassa»
invece di «cover direzionale su edge» ha fallito come reference.

**Raccomandazione** — decidere prima di toccare qualsiasi pagina. Il panel raccomanda:
**mantenere la Wiki player-facing** (è il contratto già deployato, con 39 pagine che lo rispettano)
e servire il bisogno del proprietario con **una sola pagina indice** che linka gli owner doc del
repo principale, senza riscriverli. La reference del proprietario esiste già e si chiama
`docs/` del repo principale: `CONTEXT_INDEX.md`, `OPEN_DECISIONS.md`, `DOC_CONFLICT_MATRIX.md`.

---

### C2 · Il documento chiede di costruire un secondo Feature Registry, dopo aver vietato di farlo
**FOWLER** · §3, §5, §32, §38 · gravità: **critica** · categoria: duplicazione

> «La regola al §38 è giusta: "non creare un secondo Feature Registry". Il §3 ne crea uno.»

Il §3 introduce un vocabolario di stato manuale a 7 valori: `CURRENT RULE`, `IMPLEMENTED`,
`DESIGN TARGET`, `PROPOSED`, `EXPERIMENTAL`, `POST-v0.1`, `LEGACY`.

La Wiki ne ha già uno, **a 8 valori, generato, con conteggio dei gate**
(`Stato-delle-feature.md:13-25`): `IDEA` → `DESIGNED` → `SPECIFIED` → `IMPLEMENTING` →
`TESTABLE` → `INTEGRATED` → `RELEASE_READY` → `DONE`, alimentato da
`docs/roadmap/feature-registry.yaml` su 120 feature, iniettato in ogni pagina come blocco
`RT_FEATURE_STATUS` sotto `## Stato di sviluppo`, rigenerabile con
`python scripts/feature_registry.py wiki`.

Il vocabolario proposto è **meno espressivo** di quello esistente e **scritto a mano**, cioè
destinato a divergere. Peggio: il §3 dice *«mai dedurre IMPLEMENTED da una vecchia pagina Wiki»*
— giusto — ma non nota che la deduzione non serve, perché la risposta è generata.

Lo stesso vale per il §32 («Roadmap Lens»), che propone di *«generarla automaticamente, se esiste
già un meccanismo derivato»*: il meccanismo esiste, e ha già prodotto `Stato-delle-feature.md`,
`Roadmap-Map.md` e `Stato-del-progetto.md`.

**Raccomandazione** — il vocabolario manuale si riduce a **un solo asse** che il registry non
copre: l'autorità di design (`CURRENT` / `PROPOSED` / `LEGACY`). E anche quello esiste già, nei
header degli owner doc del repo principale (`docs/gameplay/spec-economia-del-turno.md:3`:
`> CURRENT · Owner della domanda...`). Si copia quello, non se ne inventa un terzo.

---

### C3 · La struttura target ignora quella in produzione — e la sostituirebbe in una lingua diversa
**FOWLER** · §4, §34, §36 · gravità: **critica** · categoria: architettura

Il §4 propone 30 file flat in inglese PascalCase (`Turn-Anatomy.md`, `Action-Economy.md`,
`Reaction-Tactic-System.md`). La Wiki in produzione ha **91 pagine markdown** in italiano
kebab-case, organizzate in gerarchia per dominio: `Guida/`, `Meccaniche/`, `Personaggi/` (41 schede),
`Fazioni/`, `Tecnica/`, `Meta/`.

Le sovrapposizioni sono quasi tutte 1:1 e nessuna è dichiarata:

| §4 propone | Esiste già |
|---|---|
| `Turn-Anatomy.md` | `Guida/struttura-del-round.md` + `Guida/il-turno-simultaneo.md` |
| `Action-Economy.md` | `Guida/azioni-e-movimento.md` |
| `Reaction-Tactic-System.md` | `Guida/reazioni-overwatch-e-previsioni.md` + `Meccaniche/overwatch.md` |
| `Movement-Facing-Cover-LOS.md` | `Meccaniche/facing-e-direzionalita.md` + `Meccaniche/coperture.md` |
| `Team-Knowledge-Perception-Noise.md` | `Guida/visibilita-rumore-e-informazione.md` |
| `Tactical-Map-System.md` | `Meccaniche/griglia-e-geometria.md` + `Meccaniche/topologia-dinamica.md` |
| `Environment-System.md` | `Guida/mappa-terreni-e-ambiente.md` + `Meccaniche/acqua-e-elettricita.md`, `fuoco-e-stati.md` |
| `Determinism-…-Replay.md` | `Tecnica/turnlog-e-determinismo.md` |
| `Tactical-Designer.md` | `Tecnica/tactical-designer.md` |
| `Planning-and-Team-Coordination.md` | `Guida/planning-e-coordinazione.md` |

Il §38 impone `git grep` del concetto **prima** di creare una pagina. Il §4 elenca le pagine
**prima** del §38, e chi legge in ordine le crea prima di cercarle.

Stesso difetto sugli asset: il §34 propone `assets/wiki/RT_Wiki_*.png`; la Wiki usa `images/`
con 68 file e un `images/README.md` che ne definisce le convenzioni.

**Raccomandazione** — il §4 diventa una **tabella di mappatura concetto → pagina esistente**, con
tre sole azioni ammesse: `ESTENDI` (pagina esistente), `CREA` (nessuna pagina copre il concetto),
`RINOMINA` (mai, in questo giro). E le pagine nuove nascono in italiano kebab-case dentro la
cartella di dominio giusta, come le altre 91.

---

### C4 · L'unico gate automatico esistente non compare nella Definition of Done
**ADZIC + CRISPIN** · §40 · gravità: **critica** · categoria: testing

> **ADZIC**: «Ventisette caselle. Quante posso eseguire? "Sidebar è coerente" non è un criterio,
> è un'opinione con una casella davanti.»
>
> **CRISPIN**: «E il team di test non c'è. Chi verifica "immagini legacy non appaiono come current"
> su 68 immagini, e con che procedura?»

Il §40 elenca 27 criteri. Verificabili automaticamente: **uno** (link interni). Il resto richiede
giudizio umano non specificato.

Nel frattempo il gate che *esiste* non è citato (`Meta/Page-Template.md:90-98`):

```bash
python scripts/feature_registry.py deploy --wiki-root <clone> --check
# deve rispondere: pagine da aggiornare: 0
```

E nemmeno il conteggio di aderenza al template (`Meta/Page-Template.md:81-86`), che misura quante
pagine hanno `## In breve`, `## Esempio`, `## Cosa deve ricordare il giocatore`,
`## Stato di sviluppo`, `## Fonti normative`.

Un consolidamento che sposta o riscrive pagine **rompe i blocchi `RT_FEATURE_STATUS`**: è il
rischio operativo numero uno del lavoro, e il documento non lo nomina.

**Raccomandazione** — la DoD si riscrive come script. Tre comandi che devono passare, più una
tabella prima/dopo con numeri (pagine, blocchi registry, link rotti, immagini pubblicate). Le
caselle di opinione diventano una sezione «giudizio dell'autore», separata, senza checkbox.

---

## Findings — maggiori

### M1 · L'Action Economy descritta al §7 è incompleta: mancano tre dei quattro budget
**WIEGERS** · §7 · gravità: **maggiore** · categoria: correttezza

Il §7 dà come baseline `1 Movement Slot / 1 Main Slot / 1 Reaction Slot`.

L'owner doc corrente (`docs/gameplay/spec-economia-del-turno.md:18-20`) dice che i limiti al turno
sono **quattro**, e che gli slot sono solo il primo:

> «Il progetto ha **quattro** limiti diversi al turno di un'unità — gli slot, i punti movimento, il
> budget di pivot, cooldown e risorsa — e li ha decisi in quattro momenti diversi.»

E avverte esattamente contro ciò che il §7 produrrebbe: *«Rispondere caso per caso è il modo in cui
nascono cinque economie parallele.»* Una pagina Wiki costruita sul §7 sarebbe la sesta.

Manca anche la ragione della forma, che è il pezzo che un giocatore usa
(`spec-economia-del-turno.md:38-40`): non è un sistema di Action Point, la legalità è **strutturale**
— `Guard` e `BasicAttack` non si sommano perché occupano la stessa cosa, non perché il totale sfori.
E `D-114` (2026-08-12, issue #604) ha **respinto** la capacità numerica: è una decisione chiusa, non
un «da verificare».

**Raccomandazione** — sostituire il §7 con un rimando a `spec-economia-del-turno.md` come owner, e
citare i quattro budget. Nessuna riscrittura della regola dentro l'handoff.

---

### M2 · Il documento esita dove il repo ha già deciso, e decide dove il repo tace
**NYGARD** · §6, §9, §10, §11, §25 · gravità: **maggiore** · categoria: requisiti

Verifica su HEAD `51b5d911`, escludendo `docs/archive/`:

| Concetto | Trattamento nell'handoff | Stato reale |
|---|---|---|
| Macro-fasi `Prep → Dash → Blast → Move → Cleanup` | §18 «verificare l'ADR corrente» | **Deciso** — ADR-0003, citato in 8 doc correnti |
| `FastReactionDuration = 3.0 s`, timeout `HOLD` | §9 «da verificare», §10 «da verificare» | **Deciso** — ADR-0004 §8, confermato da `spec-durata-partita-e-scala-mappe.md:265` |
| Decision Time Bank | §10 «verificare cosa è v0.1 / P3» | **Presente in 14 doc correnti** |
| Reaction Clash | §11 «se non esiste, PROPOSED / POST-v0.1» | **Spec completa** — `spec-reaction-clash-e14.md`, D-047/048/049 del 2026-08-09 |
| Map Editor / Scenario Composer / Tactical Designer | §6.1–6.3 esposti come input di chat | **Presenti** — 7 / 5 / 7 doc correnti |
| Harmonic Factor / Harmonic Coupling | §25 «verificare se recepito» | **Assente — 0 occorrenze** |
| The Refactor / The Revision (lore) | §26 «non automaticamente canonico» | **Assente — 0 occorrenze** |
| «Balance Ground» (il nome) | §6.4 dato per acquisito | **Assente — 0 occorrenze** (`Skill Workbench` invece c'è, in 4 doc) |

Circa i due terzi del documento riportano come «da verificare» materiale di cui il repo è già
owner. I tre elementi realmente non recepiti ricevono il trattamento meno preciso.

Il caso Reaction Clash mostra perché il vocabolario del §3 non basta: la spec E14 è **decisa e non
implementata** (*«Nessun runtime: E14 non parte prima di E13»*). Il §11 offre solo «esiste → documenta»
o «non esiste → PROPOSED», e nessuna delle due è vera. Il registry ha la parola giusta: `SPECIFIED`.

**Raccomandazione** — l'handoff porta la tabella qui sopra come stato verificato, non come compito.
Il tempo risparmiato va sui tre elementi davvero aperti.

---

### M3 · Un solo failure mode previsto, e non è quello che sta già accadendo
**NYGARD** · §1.2 · gravità: **maggiore** · categoria: operazioni

Il §1.2 prevede un fallimento: *«repository principale non disponibile → BLOCKED»*. È il caso meno
probabile — il repo è lì, in `../refactor-tactics-main`.

Il fallimento reale è il **drift**, ed è già in corso: `Stato-delle-feature.md:4` dichiara
*«Ultimo audit completo: 2026-08-08 su `2094b86`»*, mentre main è a `51b5d911`. Le viste generate
della Wiki descrivono un commit più vecchio di HEAD, e il documento non ha una regola per questo.

Mancano anche: che fare se `main` è avanti rispetto all'ultimo deploy del registry; che fare se una
pagina Wiki e un owner doc si contraddicono (chi vince, e chi lo registra); come si torna indietro
se il consolidamento rompe i blocchi generati.

**Raccomandazione** — tre righe operative: (a) rigenerare le viste **prima** di iniziare e
registrare i due HEAD; (b) in caso di conflitto vince l'owner doc, e il conflitto va in
`DOC_CONFLICT_MATRIX.md` del repo principale, non in una pagina Wiki nuova; (c) branch dedicato
+ `--check` come punto di ritorno.

---

### M4 · Lo scope non è eseguibile e non ha regola di arresto
**WIEGERS + COCKBURN** · §41, §37 · gravità: **maggiore** · categoria: pianificazione

Il §41 elenca 10 fasi (A–J) che includono: audit di 91 pagine, ~30 pagine da creare o riscrivere,
manifest di 68+ immagini con dedup per hash e 5 gate di QA semantica ciascuna, 3 documenti di audit.
Nessuna priorità, nessuna stima, nessun criterio di «abbastanza».

Il §37 chiede tre file (`Wiki-Consolidation-Audit`, `Wiki-Visual-Manifest`, `Wiki-Issue-Gap-Report`)
senza dire dove vivono. Creati come pagine Wiki, diventano pagine pubblicate: la Wiki del giocatore
si ritrova con dentro il referto della propria manutenzione. È lo stesso errore che il §0 vieta —
*«la Wiki non deve diventare un tracker parallelo»* — commesso dal §37.

**Raccomandazione** — un solo taglio verticale come Fase 1, con condizione di uscita esplicita, e
i tre referti fuori dalla Wiki pubblicata (in `claudedocs/`, non tracciati, oppure nel repo
principale sotto `docs/`).

---

## Findings — minori

**m1 · Tre nomi per una cosa sola** (FOWLER) · §8.1 `FastSelect`, §9 «preselezione/preferred
response», §10 `PreferredResponse / Quick Confirm`. Il documento non dice se sono lo stesso
meccanismo. Un glossario che introduce sinonimi non dichiarati produce due pagine Wiki.

**m2 · `Brace` descritto solo dal lato dello slot** (WIEGERS) · §7 dice «Guard e Brace sono Main
Action, non rinominarle Reaction» — vero sull'economia. Ma `spec-reaction-clash-e14.md:20` dice che
*«`Brace` prepara il personaggio a reagire; come reagisce lo dice il suo Reaction Profile»*: è
l'accesso al Reaction Profile (D-047). Una pagina che dice solo «è una Main Action» è corretta e
inutile.

**m3 · `3.0 s` presentato come parametro dell'Overwatch** (WIEGERS) · §9 lo introduce dentro il
caso Overwatch. ADR-0004 §8 dice che è *«baseline di sistema per **ogni** Fast Reaction, non solo
per l'Overwatch»*. La pagina Wiki erediterebbe lo scope sbagliato.

**m4 · Un giudizio quantitativo senza misura** (ADZIC) · §21: i cilindri graybox sono «troppo
grandi». Rispetto a quale rapporto cella/unità? Senza il numero non è verificabile né implementabile.

**m5 · Strategia git incompleta per un wiki repo** (NYGARD) · §39 propone un branch dedicato. Le
wiki GitHub pubblicano **solo il branch di default** e non supportano le pull request: il branch è
utile come staging, ma va detto che la pubblicazione richiede il merge su `master`, e che finché
resta sul branch nessuno vede il risultato.

**m6 · `Meta/` non è mappato** (COCKBURN) · Il §4 non nomina `Meta/Wiki-Guide.md`,
`Meta/Page-Template.md`, `Meta/Character-Template.md`, `Meta/DEPLOY.md`. Il §36 riscriverebbe la
governance in `Home.md` mentre la governance vive in `Meta/Wiki-Guide.md:5`, con un ordine di
precedenza già scritto (piano canonico → ADR → roadmap → cataloghi di bilanciamento).

---

## Cosa il documento fa bene, e va conservato

Il panel è unanime su questi punti; sopravvivono nella v2 senza modifiche sostanziali.

- **§3 · la distinzione `CURRENT` vs `IMPLEMENTED`** — è il concetto portante, ed è corretto: una
  regola decisa non è una regola eseguita. Va solo agganciato al registry invece che riscritto.
- **§8.1 · le quattro distinzioni del Reaction System** — `ReactionOpportunity` (evento runtime),
  `Fast Reaction` (risposta live, non uno slot, non una fase), `Predictive Action` (dichiarata nel
  planning, zero input live), `Conditional/Delayed` (da non confondere). È la parte concettualmente
  più solida del documento e regge il confronto con ADR-0004.
- **§29 · l'invariante di privacy** — *«un client nemico non deve ricevere pacchetti contenenti il
  planning avversario»* — e il divieto di suggerire workaround. Va tenuta letterale.
- **§14 · cell / edge / volume / render come quattro cose distinte**, e «il runtime non interroga la
  mesh come autorità».
- **§30 · i competence gate dei bot** prima di usarne i risultati come evidenza di balance.
- **§38 · le regole anti-duplicazione** — corrette; vanno solo applicate anche al documento stesso.
- **§43 · «misurare → confrontare → classificare → consolidare»** e il divieto di promuovere una
  proposta a canone durante un consolidamento.

---

## Consenso del panel

1. **Il documento è stato scritto senza leggere la Wiki.** Non è un difetto di stile: è la causa
   comune di C1, C2, C3, C4 e m6. Il §1.1 impone «prima misura, poi modifica» e il documento non
   ha misurato sé stesso.
2. **La Wiki è più matura di quanto il documento supponga.** 91 pagine, un template con contratto
   verificabile, 120 feature tracciate, tre viste generate, un gate di deploy. Il consolidamento
   che serve è **incrementale e mirato**, non una ricostruzione.
3. **Il valore residuo del documento è concentrato in tre punti**: gli input d'autore non ancora
   recepiti dal repo (Harmonic Factor, lore del Refactor, il nome «Balance Ground»), le distinzioni
   concettuali del §8.1, e le regole di ingaggio §38/§43.

## Roadmap di miglioramento

| Quando | Azione |
|---|---|
| **Bloccante** | Decidere l'attore primario della Wiki (C1). Nessun lavoro di pagina prima. |
| **Immediato** | Sostituire il vocabolario del §3 con registry + asse `CURRENT/PROPOSED/LEGACY` (C2); trasformare il §4 in mappatura sulle pagine esistenti (C3); riscrivere la DoD come tre comandi (C4) |
| **Breve** | Correggere il §7 con i quattro budget (M1); sostituire le esitazioni con la tabella di stato verificato (M2); aggiungere le regole di drift e rollback (M3) |
| **Successivo** | Definire il taglio verticale della Fase 1 e spostare i tre referti fuori dalla Wiki pubblicata (M4); risolvere i sinonimi (m1) |

## Nessuna issue è stata creata o modificata

Coerentemente con il §0 del documento in review. Le issue citate (`#604`) sono lette, non toccate.
