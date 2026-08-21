# La showcase «Il Relè»

> **Tipo:** pagina tecnica, non normativa

> 🟡 **Perché questa pagina esiste.** `RT_Showcase_Relay_v01` compare come nome di scenario nei
> blocchi generati di **cinque** pagine della wiki — [[regole fondamentali|regole-fondamentali]],
> [[l'avversario bot|avversario-bot]], [[TurnLog e determinismo|turnlog-e-determinismo]] e la sua
> scheda — e nessuna spiegava che cosa fosse. Consolida due handoff del corpus vault del 19 e 20
> agosto 2026, archiviati in `refactor-tactics-main.vault/docs/_consumati/`.

## Che cos'è

Una partita **dimostrativa**: 2v2, otto turni, [[Gadget|gadget]] e [[Phase|phase]] contro
[[Riktor|riktor]] e [[Wraith|wraith]], su una mappa costruita apposta.

Fa quattro mestieri contemporaneamente, ed è il motivo per cui vale la pena averla una sola:

```text
fixture di integrazione    ·    scenario eseguibile senza interfaccia
replay di riferimento      ·    demo mostrabile
```

L'epic è `E15`.

## La regola che le impedisce di diventare un trucco

È la parte più importante, e vale per qualunque demo:

> **La showcase scopre il buco. Il sistema si costruisce nella propria epic, con i propri test. La
> showcase lo consuma.**

Da cui l'elenco di ciò che non può contenere, e il primo è quello che tutti sono tentati di scrivere:

```text
❌  se il turno è il quarto, allora…
❌  se l'eroe è Gadget, allora…
❌  una modalità di gioco dedicata alla demo
❌  un risolutore speciale per il Relè
❌  abilità che esistono solo qui
```

Una demo che contiene una riga di codice scritta per farla funzionare **non dimostra niente**: dimostra
sé stessa.

## Il bacino del Relè

Quarantacinque celle su un piano solo, con il relè al centro e le due squadre agli estremi opposti.

```text
r = −3          q = −1 … +1
r = −2          q = −2 … +2
r = −1          q = −3 … +3
r =  0          q = −4 … +4        ← relè in (0, 0)
r = +1          q = −4 … +4
r = +2          q = −3 … +3
r = +3          q = −2 … +2
```

Il terreno è scelto per costringere a decisioni diverse su ogni lato:

| Dove | Terreno | A che cosa serve |
|---|---|---|
| corridoio ovest | fumo | avvicinarsi senza farsi vedere, e senza vedere |
| corsia sud e centro | acqua bassa | applica bagnato, e conduce |
| prosecuzione est | conduttivo | conduce **senza** bagnare |
| strettoia est | accidentato | rallenta, e blocca gli scatti passo per passo |
| approccio nord | fuoco | il percorso più diretto è quello che brucia |
| cresta nord-est | quota | vale per la geometria, non per un bonus |

> ⚙️ **La geometria non è duplicata nello scenario.** Il file JSON *riferisce* la mappa; il tracciato
> vive nell'asset autorevole e ha test propri. Copiarlo nel JSON creerebbe due mappe che possono
> divergere.

## Gli otto turni, e che cosa ciascuno deve provare

| | Turno | Che cosa dimostra |
|---|---|---|
| **T1** | posizionamento | movimento, terreno accidentato e fumo, orientamento, coperture |
| **T2** | previsione e preparazione | l'azione predittiva di Wraith, **incluso il colpo a vuoto**; il setup acqua–elettricità |
| **T3** | pericoli e bersagli in movimento | attraversare il fuoco, gli status che ne derivano |
| **T4** | Overwatch dal vivo | prima occasione: **tieni**; occasione successiva: **spara** — e il colpo tronca il movimento rimasto |
| **T5** | fumo, interazione, apertura | avvicinamento coperto e apertura di un varco |
| **T6** | intercettazione e deviazione | l'attacco cambia bersaglio, e la geometria difensiva si **ricalcola sul bersaglio nuovo** |
| **T7** | pagamento ambientale | il fuoco si spegne, l'elettricità si propaga |
| **T8** | obiettivo | il controllo del relè decide la partita |

**T4 e T6 sono i due turni che valgono la demo**, e per ragioni opposte. Il primo mostra la scelta dal
vivo — tenere o sparare — che è il cuore del gioco. Il secondo mostra la cosa che si sbaglia più
spesso a implementare: quando `Interposition` redirige un colpo su Riktor, **copertura, linea di vista
e traiettoria vanno ricalcolate su Riktor**, non lasciate quelle di Wraith.

## Scritto, eseguito, asserito

È la distinzione che rende onesto misurare quanto la showcase copre davvero, ed è nata da un problema
concreto:

| | Che cosa significa |
|---|---|
| **scritto** | il turno esiste nel file |
| **eseguito** | il runner ci arriva davvero |
| **asserito** | esiste un controllo che potrebbe **fallire** |

> **Un turno scritto non è coperto.** Il runner si ferma al primo requisito non soddisfatto: tutto ciò
> che viene dopo un blocco è scritto e mai eseguito. E un turno eseguito senza un controllo capace di
> falsificarlo non prova niente.

Sei turni su otto hanno contenuto. Il collo di bottiglia non è il contenuto: è il **vocabolario delle
verifiche**.

Un esempio che lo mostra bene: il controllo su `Burning` in T3 non è abbastanza discriminante, perché
il filtro degli eventi guarda la categoria e l'esito ma **non l'azione** — così un evento di
combustione può risultare indistinguibile da un altro evento di combattimento. Il turno gira, e la
verifica non dimostra ciò che dice di dimostrare.

Lo stesso vale per T6: `una reazione si è attivata` **non basta**. La fixture deve avere un bersaglio
originale e uno effettivo **con coperture diverse**, altrimenti il ricalcolo può non essere avvenuto
senza che nessuno se ne accorga.

## Stato di sviluppo

L'epic `E15` è aperta, e i blocchi generati che citano questo scenario stanno nelle pagine elencate in
cima. ⛔ Gli stati aggiornati erano in *Stato delle feature*, ritirata il 2026-08-21 — qui non si copiano comunque, e oggi si leggono in [`roadmap-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-v0.1.md).

> ⚙️ **L'interfaccia non è un prerequisito.** Lo scenario gira **senza** interfaccia: il conto alla
> rovescia reale della finestra di reazione appartiene a un altro checkpoint, e la versione headless
> non deve aspettarlo.

## Fonti normative

Nessuna. Le sorgenti sono due handoff del corpus vault, archiviati in
`refactor-tactics-main.vault/docs/_consumati/`, insieme alla specifica dello scenario e alla sua bozza
JSON:

- `CLAUDE_Showcase_Relay_Chat_Consolidation_2026-08-20.md`
- `CLAUDE_HANDOFF_REFACTORTACTICS_DEMO_V01_2026-08-19.md`
- `RT_Showcase_Relay_v01_ScenarioSpec_Claude.md` · `RT_Showcase_Relay_v01_ScenarioDraft.json`

## Pagine collegate

[[Tactical Designer|tactical-designer]] · [[TurnLog e determinismo|turnlog-e-determinismo]] ·
[[Esempio di un round|esempio-di-round]] ·
[[Reazioni, Overwatch e predizione|reazioni-overwatch-e-previsioni]] ·
[[Mappa, terreni e ambiente|mappa-terreni-e-ambiente]]
