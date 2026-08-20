# Meccaniche di RefactorTactics

Questa sezione è il **manuale di riferimento** della Wiki: una pagina per ogni sistema che cambia concretamente le decisioni del giocatore.

> Le pagine sono orientate al giocatore e **non sono normative**. Ogni pagina distingue ciò che è già implementato nella v0.1 da ciò che è deciso ma ancora in sviluppo.

## I sistemi, a colpo d'occhio

![Mappa dei sistemi principali: turno e risoluzione, mondo, informazione, personaggio, presentazione e tooling, con le relazioni chiave fra loro](images/wiki/technical/37_systems-map.png)

Dieci macro-sistemi di gameplay, sedici contando quelli di base, raggruppati in cinque famiglie. Le
frecce in fondo sono le dipendenze che contano: le reazioni poggiano su snapshot, movimento e stato;
il rumore alimenta percezione e conoscenza di squadra; la simulazione deterministica è ciò che rende
possibili replay e debug.

![Diagramma UML dei sistemi: componenti, package e dipendenze fra turno, mondo, informazione, personaggio e tooling](images/wiki/technical/38_systems-uml.png)

> ⚠️ **Due avvertenze sulle figure, entrambe di contenuto.**
>
> **«Fog of War» non è un sistema di questo gioco.** Compare in entrambe, ed è un nome che il progetto
> ha deciso di non usare: il concetto canonico è **conoscenza parziale di squadra**. La mappa statica
> la conosci tutta; quello che cambia è chi sa cosa sulle unità e sugli eventi — vedi
> [[Visibilità, rumore e informazione|visibilita-rumore-e-informazione]]. Nel codice `FogOfWar` non
> esiste, in nessun file.
>
> **Nell'UML alcuni nomi sono architettura e altri sono proposte.** Verificato su `Source/`:
>
> | Nel diagramma | In `Source/` |
> |---|---|
> | `TurnLog` | **esiste** — 127 file |
> | `Snapshot` | **esiste** — 35 file |
> | `Perception System` | **esiste** — 17 file |
> | `Team Knowledge System` | **esiste** — 11 file |
> | `Snapshot Builder` · `Action Resolver` · `Tactical Map / Graph System` · `Scenario System` · `Visual Language System` | **concettuali**, nessun simbolo corrispondente |
>
> Le prime quattro righe descrivono il codice. Le altre sono **una scomposizione proposta**, e vanno
> lette come tali finché il codice non le nomina.
>
> Entrambe si autodichiarano *«versione concettuale basata sulla documentazione corrente»*, e sono
> datate **16 agosto 2026**: precedono alcune decisioni pubblicate nelle pagine qui sotto. Dove
> divergono, ha ragione la pagina.

## Campo di battaglia

- [[Griglia esagonale e geometria del mondo|griglia-e-geometria]]
- [[Coperture|coperture]]
- [[Porte|porte]]
- [[Ponti e collegamenti tra layer|ponti]]
- [[Topologia dinamica|topologia-dinamica]]
- [[Collisioni e movimento simultaneo|collisioni]]
- [[Verticalità, layer e cadute|verticalita-e-cadute]]

## Ambiente

- [[Acqua ed elettricità|acqua-e-elettricita]]
- [[Fuoco, Burning e Wet|fuoco-e-stati]]

## Stati

- [[Status e controllo|status-e-controllo]]

## Azioni

- [[Super e ultimate|super-e-ultimate]]
- [[Unità ausiliarie, dispositivi e trappole|unita-ausiliarie]]
- [[Progressione e personalizzazione|progressione-e-personalizzazione]]

## Lettura e previsione

- [[Facing e direzionalità|facing-e-direzionalita]]
- [[Overwatch e Fast Reactions|overwatch]]

## Partita

- [[Obiettivi dinamici|obiettivi-dinamici]]
