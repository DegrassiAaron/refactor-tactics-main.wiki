# Personaggi basati sugli asset Paragon

Questa sezione raccoglie **tutti i 38 hero asset slot** presenti nel Character Master Matrix di RefactorTactics.

> **Attenzione:** soltanto **Steel, Aurora, Murdock e Kwang** sono attualmente assegnati alla **v0.2**. Gli altri **34** sono candidati `SIGNATURE_DEFINED` con release `UNASSIGNED`. Le quattro pagine v0.1 di Gadget, Phase, Riktor e Wraith sono personaggi RefactorTactics separati: hanno un asset Paragon come **base visuale** (tabella qui sotto), non un'identità Paragon.

I nomi Paragon identificano la **base asset / slot di roster**. CharacterId, nome finale, lore, kit e bilanciamento RefactorTactics restano originali/TBD quando non già definiti.

## Mapping visuale del roster

Decisione **D-037** (2026-08-08). **Questa tabella è l'unica fonte del mapping**: le altre pagine la referenziano, non la copiano.

> 🔵 **Per il roster v0.1 la prima e la terza colonna dicono ora lo stesso nome, e non è un errore di
> copia.** Fino a D-120 l'identità RefactorTactics e lo slot Paragon erano nomi diversi — `Flux` contro
> `Gadget` — e questa tabella esisteva per tenerli insieme. D-120 ha adottato i nomi Paragon come identità
> del roster, e D-130 ha rimosso i precedenti da tutto il repository: le due colonne coincidono **perché
> la decisione è stata eseguita**. Le righe v0.2 mostrano che la tabella non è per questo ridondante — lì
> i nomi di lavoro e gli slot sono ancora distinti, ed è il caso che la colonna centrale serve a
> disambiguare.

| Identità RefactorTactics | `RT Character ID` | Slot asset Paragon | Release |
|---|---|---|---|
| [[Gadget\|gadget]] | `Hero.Gadget` | [[Gadget\|gadget]] | v0.1 |
| [[Phase\|phase]] | `Hero.Phase` | [[Phase\|phase]] | v0.1 |
| [[Riktor\|riktor]] | `Hero.Riktor` | [[Riktor\|riktor]] | v0.1 |
| [[Wraith\|wraith]] | `Hero.Wraith` | [[Wraith\|wraith]] | v0.1 |
| Steel *(nome di lavoro)* | `TBD` | [[Steel\|steel]] | v0.2 |
| Aurora *(nome di lavoro)* | `TBD` | [[Aurora\|aurora]] | v0.2 |
| Murdock *(nome di lavoro)* | `TBD` | [[Murdock\|murdock]] | v0.2 |
| Kwang *(nome di lavoro)* | `TBD` | [[Kwang\|kwang]] | v0.2 |

Tre concetti, tre colonne, e restano separati:

- **identità RefactorTactics** — nome, `CharacterId`, kit, lore, fazione;
- **slot asset Paragon** — mesh, scheletro e animazioni usati come base visuale del prototipo;
- **release** — quando l'eroe entra nel roster operativo.

Per i quattro slot v0.2 il nome coincide con quello di lavoro. **Coincidere non è essere deciso**: il nome retail resta soggetto alla governance del roster.

> **Si scrive `Paragon.Gadget`, mai `Gadget` nudo.** Nel progetto `Gadget` è già una categoria di equipaggiamento (voci `Gadget.Medkit`, `Gadget.Sensor` dei cataloghi): un mapping scritto senza qualificatore produrrebbe due significati per la stessa parola nella stessa pagina.

Il mapping **non rinomina niente nel gameplay**: `Hero.Gadget` resta `Hero.Gadget`, e uno slot Paragon usato come base visuale non diventa un personaggio RefactorTactics.

## Immagini

Ogni pagina contiene una card grafica locale in `images/paragon/`. È un placeholder informativo generato dai dati. Può essere sostituito con uno screenshot in-engine dell'asset corrispondente senza modificare il Markdown.

## Indice completo

| Asset base | Macro ruolo RT | Signature | Complessità tecnica | Stato roster |
| --- | --- | --- | ---: | --- |
| [[Steel\|steel]] | Guardian / Vanguard | Guard Meter | 3/5 | v0.2 |
| [[Aurora\|aurora]] | Controller | Frozen Domain | 4/5 | v0.2 |
| [[Murdock\|murdock]] | Marksman | Focus + Fire Sector | 3/5 | v0.2 |
| [[Kwang\|kwang]] | Fighter / Controller | Electric Anchor | 4/5 | v0.2 |
| [[Terra\|terra]] | Guardian | Fortress | 3/5 | Candidate |
| [[Greystone\|greystone]] | Vanguard | Resolve | 3/5 | Candidate |
| [[Grux\|grux]] | Bruiser | Battle Momentum | 3/5 | Candidate |
| [[Rampage\|rampage]] | Bruiser / Tank | Fury | 3/5 | Candidate |
| [[Sevarog\|sevarog]] | Tank / Controller | Essence Harvest | 4/5 | Candidate |
| [[Riktor\|riktor]] | Controller | Tether | 4/5 | **Base visuale di Riktor** (v0.1) |
| [[Crunch\|crunch]] | Combo Fighter | Combo State Machine | 5/5 | Candidate |
| [[Boris\|boris]] | Bruiser | Overdrive / Heat | 3/5 | Candidate |
| [[TwinBlast\|twinblast]] | Skirmisher | Alternating Rhythm | 4/5 | Candidate |
| [[Drongo\|drongo]] | Striker / Controller | Payload Mix | 4/5 | Candidate |
| [[Wraith\|wraith]] | Recon / Predicter | Insight | 5/5 | **Base visuale di Wraith** (v0.1) |
| [[Lt. Belica\|lt-belica]] | Counter / Control | Suppression Charge | 4/5 | Candidate |
| [[GRIM.exe\|grim-exe]] | Ranged / Utility | Core Modes | 4/5 | Candidate |
| [[Gadget\|gadget]] | Engineer | Device Network | 5/5 | **Base visuale di Gadget** (v0.1) |
| [[Howitzer\|howitzer]] | Artillery | Artillery Heat | 4/5 | Candidate |
| [[Zinx\|zinx]] | Sustain / Controller | Energy Debt | 5/5 | Candidate |
| [[Muriel\|muriel]] | Support | Guardian Link | 4/5 | Candidate |
| [[Dekker\|dekker]] | Controller | Control Geometry | 4/5 | Candidate |
| [[Kallari\|kallari]] | Infiltrator | Hunt / Trace | 5/5 | Candidate |
| [[Feng Mao\|feng-mao]] | Skirmisher | Flow | 3/5 | Candidate |
| [[Khaimera\|khaimera]] | Pursuer | Predator / Pursuit | 4/5 | Candidate |
| [[Serath\|serath]] | Duelist | Dual State | 4/5 | Candidate |
| [[Yin\|yin]] | Reaction Duelist | Deflection | 5/5 | Candidate |
| [[Wukong\|wukong]] | Trickster / Mobility | Echo Paths | 5/5 | Candidate |
| [[Countess\|countess]] | Assassin | Blood Contract | 4/5 | Candidate |
| [[Shinbi\|shinbi]] | Duelist / Setup | Resonance | 4/5 | Candidate |
| [[Gideon\|gideon]] | Controller / Mobility | Rift Network | 5/5 | Candidate |
| [[The Fey\|the-fey]] | Terrain Controller | Growth | 5/5 | Candidate |
| [[Morigesh\|morigesh]] | Hexer / Hunter | Hex | 4/5 | Candidate |
| [[Phase\|phase]] | Support / Mobility | Phase Link | 5/5 | **Base visuale di Phase** (v0.1) |
| [[Narbash\|narbash]] | Support / Rhythm | Beat | 4/5 | Candidate |
| [[Iggy & Scorch\|iggy-and-scorch]] | Terrain Controller / Duo | Combustion Field | 5/5 | Candidate |
| [[Sparrow\|sparrow]] | Marksman | Precision Chain | 3/5 | Candidate |
| [[Revenant\|revenant]] | Execution Marksman | Chamber | 5/5 | Candidate |

## Nota sul conteggio degli asset Epic

Il Character Master Matrix traccia **38 hero nominati**. Le liste ufficiali Epic del 2018 riportano 19 hero nel primo gruppo e 19 nel gruppo finale. La pagina generale degli asset parla anche di “39 characters”; nel primo elenco era presente separatamente il pack **Minions and Jungle Creeps**, che qui non viene trattato come hero con una pagina personaggio.

## Fonti

- `RefactorTactics_Character_Master_Matrix.md`
- `RefactorTactics_Characters_Wiki_Data_v0.4.xlsx`
- Epic Games, Paragon asset release (March/September 2018)

## Governance del kit

Le future abilità restano proprietà del singolo personaggio. Una Signature può suggerire affinità con stati o sistemi, ma non crea automaticamente un kit di coppia o di fazione.
