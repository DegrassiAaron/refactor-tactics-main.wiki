# Acqua ed elettricità

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## Due meccaniche collegate ma diverse

RefactorTactics distingue:

1. **Wet sull'unità** — uno stato che può modificare abilità specifiche;
2. **conduttività della cella** — ciò che permette all'elettricità di propagarsi sulla mappa.

Non sono la stessa cosa.

## Wet

`ShallowWater` applica `Wet` finché l'unità resta sostenuta dalla cella. Phase può applicare Wet anche lontano dall'acqua con le proprie abilità; in quel caso la durata adottata è **1 turno**.

Wet ha due interazioni importanti nella v0.1:

- rimuove `Burning`;
- `Hero.Gadget.LinearDischarge` ottiene **+8 danni** contro un bersaglio Wet.

## Conduttività

Le celle `ShallowWater` e `Conductive` dichiarano che conducono elettricità.

La propagazione segue **il grafo delle celle conduttive**, non un semplice raggio geometrico e non una catena di personaggi bagnati.

> Un'unità Wet su terreno asciutto **non diventa un ponte elettrico**.

## Propagazione

L'azione core `Action.Electrify` usa:

- **20 danni** sul bersaglio iniziale;
- **12 danni** sulle unità raggiunte dalla propagazione;
- massimo **3 passi** nel grafo conduttivo;
- ogni cella viene visitata una sola volta per evento.

La sorgente della propagazione è la cella sotto il bersaglio iniziale.

## Ponti conduttivi

Un arco/ponte può dichiarare `bConductsElectricity`. La propagazione può quindi salire o scendere di layer attraverso un ponte attivo e conduttivo.

Un ponte spento o distrutto interrompe la catena.

## Stato reale del roster

Dal **2026-08-09** la scarica ha un owner nel roster: `Hero.Gadget.ConductiveNode` **è** `Action.Electrify`
(**D-046**). Fino a quel giorno il motore era implementato, verificato e **non innescabile in partita** —
nessun eroe possedeva l'azione, quindi la propagazione arrivava solo dall'ambiente.

L'altra via resta e non è cambiata: **`Wet → Hero.Gadget.LinearDischarge`**, che ottiene `+8` contro un bersaglio
bagnato. Phase è una possibile sorgente di `Wet`, ma il bonus dipende dallo **stato della cella**, non
dall'identità di chi l'ha applicato — è la proprietà registrata da **D-029**.

> 🔵 **Dal 2026-08-20 il roster non ha più un produttore innato di superficie acqua**, e vale la pena
> sapere che cosa cambia e che cosa no. Il riallineamento delle competenze elementali (`#995` /
> `#1006`) ha riportato Phase a un **accesso** all'acqua invece che a una produzione:
> `Circular Tide` non applica più `Wet`, `Fluid Trail` non lascia più acqua dietro di sé.
>
> **La combinazione bagnato → scarica non è morta.** `Pressure Jet` resta la capacità acquatica
> innata di Phase e continua ad applicare `Wet` al bersaglio: la sinergia con `Linear Discharge`
> funziona esattamente come prima.
>
> Quello che si è perso è la possibilità di **creare pozze dove non ce n'erano**. Oggi la superficie
> acqua arriva dalla mappa, o da un accesso esterno tipo equipaggiamento. È un costo di gameplay
> accettato consapevolmente, non una regressione.

## Cosa deve ricordare il giocatore

- Wet ≠ conduttività.
- L'elettricità segue **l'acqua collegata**, non la distanza in linea d'aria.
- Un ponte conduttivo può trasformare una scorciatoia in un rischio.
- Gadget premia il setup Wet anche senza usare la propagazione ambientale.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ENV-WATER` · Release: `v0.1` · Roadmap: `E8.1, E8.4`  
> Stato: **INTEGRATED** · Gate: `6/9`  
> Scenario: `Visual.Environment.WetExtinguishesFire`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ENV-ELECTRIC` · Release: `v0.1` · Roadmap: `E8.3`  
> Stato: **INTEGRATED** · Gate: `6/9`  
> Scenario: `Visual.Combat.WaterElectric`  
> Dal 2026-08-09 la scarica ha un **owner nel roster**: `Hero.Gadget.ConductiveNode` **e'** `Action.Electrify` (D-046, nata come D-039). Prima nessun eroe la possedeva e il motore era verde ma non innescabile in partita.  
> Verificato il `2026-08-09` su `f1f85b1`


## Fonti normative

- `docs/gameplay/spec-propagazione-elettrica-cp83.md`
- `docs/gameplay/spec-stati-temporanei-cp82.md`
- `docs/gameplay/spec-ponti-cp94.md`
- `docs/balance/RT_HeroCatalog_v0.1.md`

## Approfondimento

- [[Sinergie e combinazioni|sinergie-e-combinazioni]]
