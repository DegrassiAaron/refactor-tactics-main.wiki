# Mappa, terreni e ambiente

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).


> ⛔ **Fotografia ferma al 2026-08-16** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-BOARD-GRAMMAR` · Release: `v0.1` · Roadmap: `E47.3`  
> Stato: **IMPLEMENTING** · Gate: `0/7`  
> Scenario: `—`  
> Verificato il `2026-08-16` su `80d967ee`


![La mappa è un'arma: superfici, oggetti, coperture e transizioni su una scena esagonale isometrica](images/wiki/core/05_mappa-e-un-arma.png)

## La mappa è un grafo tattico

Ogni esagono è una posizione logica e i collegamenti determinano dove un'unità può andare. I livelli permettono di rappresentare terreno, ponti, quote e altri percorsi sovrapposti.

Porte e ponti non sono soltanto mesh decorative: possono cambiare la **topologia** del percorso.

![Mappa tattica esagonale: legenda dei tipi di cella, percorso a tappe e costo di movimento](images/wiki/gameplay/11_mappa-grafo-movimento.png)

## Gli 8 terreni della v0.1

| Terreno | Costo Move | Effetto principale |
|---|---:|---|
| **Floor** | 1 | terreno normale |
| **Rough** | 2 | rallenta e blocca Dash/Charge passo-passo |
| **Shallow Water** | 2 | applica `Wet` ed è conduttivo |
| **Fire** | 2 | all'ingresso: 10 danni + `Burning` per 2 turni |
| **Conductive** | 1 | conduce elettricità senza applicare `Wet` |
| **Smoke** | 1 | applica `Obscured`; targeting attraverso il fumo limitato a 2 celle |
| **Ice** | 1 | può aggiungere scivolamento al Move normale |
| **High Ground** | 1 | valore da geometria/LOS/copertura; nessun `+1 Vision` automatico |

> ⚠️ **Otto terreni non sono otto elementi.** È l'equivoco più facile, e vale la pena disinnescarlo:
> questa è la lista delle **superfici** che la mappa può avere, non un catalogo di elementi primari.
> `Rough` **non è** «Terra» e `Smoke` **non è** «Aria»: sono associazioni che un contenuto futuro
> potrebbe fare, non identità del dato. Il vocabolario degli elementi e il catalogo delle superfici
> sono due assi diversi, e collassarli produce contenuti che sembrano già supportati e non lo sono.

![Environment / Surface Reaction System: gli 8 terreni canonici con i loro valori, i tre livelli da non confondere, la catena superficie-effetto-status, superfici dinamiche e matrice anti-confusione](images/wiki/technical/49_environment-surface-reaction.png)

> 📌 **La figura dice la stessa cosa di questa sezione, e la dice per prima**: in cima, in rosso, il
> divieto di leggere gli otto terreni come `Fire · Water · Air · Earth · Acid · Arcane`. `VIS-7` ·
> v1.0 · 23 agosto 2026 · UE 5.8.1, `CURRENT RUNTIME`.
>
> **Verificata contro il catalogo in `Source/`, riga per riga, e coincide su tutti e otto**: costi di
> movimento, `bBlocksDashCharge` su Rough, `bConductsElectricity` su acqua bassa e superficie
> conduttiva, `Damage 10 + Burning 2` all'ingresso nel fuoco, `MaxTargetingRangeThrough = 2` nel fumo,
> `SlideCells = 1` sul ghiaccio, e nessun bonus numerico di vista sull'altura.
>
> ℹ️ **Una nota che questa pagina non dava.** L'enum `ERTHexSurface` ha un nono valore, `Void`, che la
> figura isola come *«valore dell'enum, non terreno canonico»*. Non è un terreno mancante dalla
> tabella qui sopra: è l'assenza di cella, e tenerlo fuori dagli otto è corretto.

### Superficie e stato non sono la stessa cosa

Sono due domini separati, e il fuoco lo mostra meglio di tutti:

```text
Fire   è una SUPERFICIE, sta sulla cella
Burning è uno STATO, sta sull'unità

Smoke    è una SUPERFICIE
Obscured è uno STATO
```

La superficie **produce** lo stato quando qualcuno la attraversa; non sono la stessa entità con due
nomi. Lo stesso vale per il resto: acqua bassa è una superficie, `Wet` è uno stato dell'unità, un ponte
conduttivo è una proprietà del **bordo**, una porta chiusa è lo stato di una struttura.

Le superfici temporanee ricordano anche **che cosa c'era prima** e per quanto durano: quando scadono, il
terreno torna quello di partenza invece di restare com'è.

![Environment / Surface Reaction — UML: dato della cella, catalogo dei terreni, vocabolario condiviso degli effetti, consumatori di movimento e targeting, superfici dinamiche e confini di dominio](images/wiki/technical/50_environment-surface-uml.png)

> 📌 **La vista tecnica della separazione appena descritta.** `VIS-8` · v1.0 · 23 agosto 2026 ·
> UE 5.8.1, `CURRENT RUNTIME`. In fondo c'è la riga che vale la pena portarsi via: **dominio della
> cella → dominio dell'effetto → dominio dell'unità**, senza ereditarietà e senza equivalenza fra i
> tre. La cella *sostiene* lo status; l'unità lo *possiede*.
>
> **Tutti i tipi esistono**: `FRTHexCellData` 96 file, `ERTHexSurface` 47, `URTTerrainLibrary` 33,
> `URTHexPathLibrary` 23, `URTHexSimLibrary` 25, `URTHexCombatLibrary` 24, `URTMovementActionLibrary`
> 13, `FRTTerrainDef` 11.
>
> 🎯 **Il principio che la figura enuncia e che questa pagina dava per scontato**: terreno e azioni
> condividono **lo stesso vocabolario di effetti**. Non esiste un sistema di effetti ambientali
> separato — il fuoco applica `Damage` e `Status` con la stessa struttura con cui li applica
> un'abilità, ed è la ragione per cui una superficie nuova non richiede una riga nel motore.
>
> ⚠️ **Un limite corrente, dichiarato nella figura**: lo scivolamento del ghiaccio vale per il Move
> normale, e le mobilità lineari — Dash, Charge, Leap, Pass — non lo condividono. Non è una scelta di
> design chiusa: è scritto come `CURRENT LIMIT`.

### Se il terreno cambia sotto i tuoi piedi

Vale una regola sola, ed è più forte di quanto sembri:

> **Una superficie che nasce sotto una cella occupata agisce su chi ci sta**, esattamente come se ci
> fosse appena entrato.

Non c'è un elenco di casi speciali — «se è acqua allora…, se è fuoco allora…». È il catalogo delle
superfici a dire che cosa succede. La conseguenza sta a monte: **una superficie nuova non deve
richiedere una riga apposta nel motore per essere viva.**

## Acqua ed elettricità

L'acqua bassa rende l'unità `Wet` e crea una superficie conduttiva. Il sistema ambientale può quindi trasformare una scelta di percorso in una vulnerabilità o in un setup di interazione sistemica.

## Fuoco

Entrare o attraversare il fuoco può infliggere danno e applicare Burning. Acqua e stati ambientali possono interagire secondo le regole del sistema.

## Ghiaccio

Nel Move normale il ghiaccio può prolungare il percorso di una cella nella direzione d'ingresso quando le condizioni previste sono soddisfatte. La mobilità lineare speciale non usa automaticamente lo stesso scivolamento.

## Quota

La quota non dà un bonus numerico universale alla vista nella v0.1. È già importante perché cambia geometria, LOS, coperture e topologia.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-HEXGRAPH` · Release: `v0.1` · Roadmap: `E2.1`  
> Stato: **RELEASE_READY** · Gate: `8/9`  
> Scenario: `Visual.Map.MultiLevel`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MAP-HIGH-GROUND` · Release: `v0.1` · Roadmap: `E9.1`  
> Stato: **INTEGRATED** · Gate: `6/8`  
> Scenario: `Visual.Map.HighGroundNoBonus`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ENV-TERRAIN` · Release: `v0.1` · Roadmap: `E8.1`  
> Stato: **INTEGRATED** · Gate: `6/9`  
> Scenario: `Visual.Movement.RoughRefusesCharge`  
> Gli otto terreni sono implementati e testati; strutture e interazioni continuano a essere estese.  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ENV-STEAM` · Release: `v0.1` · Roadmap: `E8.1`  
> Stato: **INTEGRATED** · Gate: `6/9`  
> Scenario: `Visual.Combat.SmokeCapsTargeting`  
> Verificato il `2026-08-09` su `4c50c07`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ENV-ICE` · Release: `v0.1` · Roadmap: `E8.1`  
> Stato: **INTEGRATED** · Gate: `6/9`  
> Scenario: `Visual.Environment.IceSlide`  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/gameplay/spec-terreni-e8.md`
- `docs/balance/RT_TerrainCatalog_v0.1.md`
- `docs/technical/architecture/spec-mappa-multilivello.md`

## Approfondimenti

- [[Coperture|coperture]]
- [[Porte|porte]]
- [[Ponti|ponti]]
- [[Acqua ed elettricità|acqua-e-elettricita]]
- [[Fuoco e stati|fuoco-e-stati]]
- [[Topologia dinamica|topologia-dinamica]]

## Sinergie

Le interazioni ambientali sono regole del sistema, non abilità di una coppia specifica. Vedi [[Sinergie e combinazioni|sinergie-e-combinazioni]].
