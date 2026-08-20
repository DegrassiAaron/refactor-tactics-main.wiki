# Obiettivi e fine partita

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## Come si vince

Il modello di partita supporta tre vie di conclusione:

1. **Eliminazione** della squadra avversaria.
2. **Obiettivo** completato o punteggio/condizione obiettivo soddisfatta dal ruleset dello scenario.
3. **RoundLimit** raggiunto.

Il gioco non è quindi progettato per ridursi sempre a «uccidi tutti».

## RoundLimit

Il numero massimo di round è un parametro del formato, non una costante universale.

Per il **2v2 vertical slice** la banda di playtest è circa **10–14 round**; la v0.1 usa **12** come valore iniziale del proprio `RoundLimit`.

Per una futura baseline 3v3 sono stati ipotizzati più round, ma il formato competitivo principale non è ancora deciso.

## Durata desiderata

Il principio è mantenere il gioco **compatto nel tempo**, anche se la mappa può avere spazio tattico significativo.

Per il 2v2 la misura reale e il playtest contano più di un numero teorico. Per una futura baseline 3v3 il target di lavoro è circa 25–30 minuti, con 45 minuti come limite superiore da evitare nella maggioranza delle partite.

### Una mappa non si misura in celle

La domanda giusta su una mappa non è *quanto è grande*, ma:

> **quanti round servono per arrivare dove conta?**

Il nome di lavoro è **dimensione temporale**, e non è un tecnicismo: due mappe con lo **stesso numero
di celle** possono richiedere tempi completamente diversi, perché costo del terreno, piani, porte,
ponti, strettoie, scorciatoie e hazard cambiano quanto costa attraversarle.

Da qui una decisione che chiude una domanda rimasta a lungo aperta:

> **Il numero di celle non determina il `RoundLimit`.** È una taratura da misurare, non una formula.

Il numero di celle resta una metrica utile per confrontare mappe. Non è un vincolo, e un controllo
automatico del tipo «una mappa Standard deve avere almeno 150 celle» sarebbe sbagliato.

### Le tre classi di mappa

Una buona mappa, in qualunque classe, dovrebbe offrire una decisione interessante già al primo round,
un contatto significativo presto, più rotte con compromessi diversi, e un attraversamento completo
**sensibilmente più caro** del primo contatto.

| Classe | Attraversamento | Primo contatto | Round attesi |
|---|---|---|---|
| **Skirmish** — è la v0.1 | ~3–4 movimenti | ~1 round | ~10–14 |
| **Standard** — 3v3 futuro | ~5–7 movimenti | ~1–2 round | ~16–20 |
| **Operations** — v0.4 | mappe molto più grandi, più obiettivi, nebbia di guerra decisiva | | 45–60+ minuti |

> ⏳ I numeri di `Standard` e `Operations` sono **baseline di playtest**, non un formato competitivo
> bloccato.

Vale la pena dire anche che cosa il gioco **non** eredita da *Atlas Reactor*, che pure resta il
riferimento per la pianificazione simultanea e la tensione predittiva: la scala spaziale. Dimensione
della mappa, distanza fra le squadre, numero di round e durata non sono vincolati da quel modello.

> **Compatto nel tempo, non necessariamente piccolo nello spazio.**

## Perché esistono gli obiettivi

Gli obiettivi obbligano le squadre a muoversi, contestare spazio e prendere rischi. Senza di essi una strategia puramente passiva potrebbe diventare troppo efficiente, soprattutto con Overwatch e coperture.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-OBJECTIVE-SYSTEM -->

> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-OBJECTIVE-SYSTEM` · Release: `v0.1` · Roadmap: `E10.1, E10.2`  
> Stato: **IMPLEMENTING** · Gate: `2/9`  
> Scenario: `Spec.Objective.PointSurvivesKO`  
> La partita **puo' finire** per obiettivo, ma in mappa **non esiste ancora un oggetto da attivare**: manca il consumatore, non la regola.  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-OBJECTIVE-SYSTEM -->

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-MATCH-END-CONDITIONS -->

> **Stato di sviluppo** — generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-MATCH-END-CONDITIONS` · Release: `v0.1` · Roadmap: `E10.3`  
> Stato: **RELEASE_READY** · Gate: `7/9`  
> Scenario: `Visual.Combat.Defeat`  
> Verificato il `2026-08-08` su `2094b86`

<!-- RT_FEATURE_STATUS:END RT-FEAT-MATCH-END-CONDITIONS -->

## Fonti normative

- `docs/product/piano-canonico-mvp.md`
- `docs/gameplay/spec-durata-partita-e-scala-mappe.md`
- `docs/roadmap/roadmap-v0.1.md`
