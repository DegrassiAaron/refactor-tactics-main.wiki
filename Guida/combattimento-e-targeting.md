# Combattimento e targeting

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## Il combattimento è legato alla fase

Un attacco non avviene quando lo selezioni: avviene nella **fase di Resolution dichiarata dall'azione**. La maggior parte degli attacchi offensivi della v0.1 risolve nel Blast.

## Forme di attacco

Le azioni possono usare forme diverse, per esempio:

- bersaglio singolo;
- linea;
- area circolare;
- direzione;
- self.

La forma decide quali celle o unità possono essere coinvolte.

## Il fuoco amico esiste

E non è un'eccezione da evitare: è una conseguenza del fatto che le aree colpiscono **celle**, non
squadre. Due scenari lo verificano già in partita — uno di essi si chiama, per esteso, *lo splash
colpisce gli alleati ma non chi lo lancia*.

La regola generale non è «puoi sparare a un compagno». È più precisa:

| | Che cosa vuol dire |
|---|---|
| **Nessuno** | gli alleati non vengono toccati, mai |
| **Collaterale** | non puoi **scegliere** un alleato come bersaglio, ma può finire dentro l'effetto |
| **Pieno** | l'abilità può coinvolgere gli alleati deliberatamente, secondo le proprie regole |

Per gli attacchi offensivi la baseline è **collaterale**, e la tabella di quando si applica è la parte
che cambia le decisioni:

| Situazione | Un alleato può prendersela? |
|---|---|
| attacco a bersaglio singolo | **no** — non puoi selezionarlo |
| linea, cono, area, perforante, esplosione | **sì**, se è dentro |
| fuoco, acqua, elettricità dell'ambiente | **sì** — l'ambiente non guarda la squadra |
| spinte e trazioni | dipende dall'abilità |
| collisione durante un movimento | **no**, nessun danno |
| un alleato che entra nella zona di Overwatch | **non** fa scattare il colpo |
| ma un colpo di Overwatch già partito | **sì**, può prenderlo di striscio |

> ⚠️ **Il danno collaterale è pieno.** Un alleato colpito prende il **100%** dell'effetto dichiarato,
> non una versione dimezzata. Se un'abilità vuole essere più gentile con la propria squadra deve
> dichiararlo lei.

### Il gioco ti avverte, e ti lascia farlo lo stesso

Se in pianificazione un tuo compagno risulta dentro l'area, ricevi un avviso — **non un blocco**.
A volte colpirlo è la scelta giusta, e il gioco non è nella posizione di saperlo.

L'avviso porta con sé la propria certezza, con le stesse tre gradazioni del resto della
pianificazione: **confermato** se discende dallo stato e dalle regole; **previsto** se dipende dai
piani della tua squadra; **incerto** se dipende da eventi futuri o da conflitti non ancora risolti.

E non diventa mai più preciso di così: usare il piano avversario per raffinare l'avviso
significherebbe leggerlo.

> Durante la risoluzione l'impatto guarda **dove sono le cose in quel momento**. Se qualcuno spinge un
> tuo alleato dentro la traiettoria di un tuo colpo già partito, quel colpo lo prende — e il registro
> del turno spiega la catena, spinta inclusa.

## Linea di vista e coperture

La mappa può bloccare visione e tiro. Le coperture sono **direzionali**: conta da quale lato arriva l'attacco.

La copertura alta può bloccare passaggio, linea di vista e proiettili attraverso il relativo bordo. La copertura bassa protegge senza trasformarsi automaticamente in occultamento completo.

## Target che cambia posizione

Un'azione deve avere una politica chiara quando il bersaglio non si trova più dove previsto. Il sistema usa fallback espliciti invece di inventare una correzione nascosta all'ultimo momento.

Esempi di risultato possibile:

- l'azione colpisce la cella pianificata;
- l'azione viene cancellata;
- il percorso viene fermato all'ultima cella valida;
- una specifica ability può seguire un target se le sue regole lo dichiarano.

## Ordine dentro una fase

Le azioni sono ordinate in modo deterministico usando macro-fase, priorità intera, ID dell'azione, unità sorgente e sequenza evento. Il risultato non deve dipendere dall'ordine casuale di un container.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-LOS` · Release: `v0.1` · Roadmap: `E2.4`  
> Stato: **RELEASE_READY** · Gate: `6/7`  
> Scenario: `Combat.BlockedByWall`  
> Vista e targeting esistono; la **percezione** completa (chi sa cosa, E13) e' un altro sistema e non c'e' ancora.  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-WARNINGS` · Release: `v0.1` · Roadmap: `E11.1, E11.2`  
> Stato: **IMPLEMENTING** · Gate: `3/7`  
> Scenario: `Combat.FriendlyFire`  
> I pezzi che mancano li porta: `RT-FEAT-UI-CERTAINTY`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/gameplay/spec-sequenza-turno.md`
- `docs/balance/RT_ActionCatalog_v0.1.md`
- `docs/gameplay/spec-copertura-cp91.md`
- `docs/gameplay/spec-copertura-alta-cp92.md`
