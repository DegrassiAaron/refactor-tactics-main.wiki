# Roadmap Map

> Generata dal Feature Registry, non modificare a mano. Le corsie sono i `domain_groups` di `execution-graph.yaml`, le fasce sono le release, e ogni epic sta dove stanno le feature che la dichiarano.

![Roadmap Map — 37 epic su 8 corsie e 8 release](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/roadmap/charts/roadmap-map.svg)

Il **riempimento** dice lo stato dell'epic, il **bordo** la priorita', la barra i checkpoint chiusi. Un `+n` accanto al nome significa che l'epic ha feature anche in altre corsie: e' disegnata dove sta la maggioranza, non dove sta per intero.

## Epic che la figura non colloca

**10 epic** non compaiono nella griglia. Non e' un vuoto grafico: e' un dato mancante, ed e' scritto qui perche' una cella vuota e una cella assente si somigliano troppo.

| Epic | Titolo | Perche' non e' nella figura |
|---|---|---|
| `E22` | Cover Window: OPEN → FIRE → SEAL | nessuna feature del registry la dichiara |
| `E24` | Formato Standard 3v3 | nessuna feature del registry la dichiara |
| `E25` | Icon Language completo | nessuna feature del registry la dichiara |
| `E29` | Predictive avanzato | nessuna feature del registry la dichiara |
| `E3` | Dismissione del quadrato | nessuna feature del registry la dichiara |
| `E30` | Classe di mappa Operations | nessuna feature del registry la dichiara |
| `E31` | Obiettivi multipli e logistica | nessuna feature del registry la dichiara |
| `E32` | Formato 4v4 competitivo | nessuna feature del registry la dichiara |
| `E44` | Feature freeze, e ciò che regge | nessuna feature del registry la dichiara |
| `E45` | Un gate di produzione, non una release di feature | nessuna feature del registry la dichiara |

## Il grafo, per navigare

<details><summary>Le epic e i loro link, come diagramma</summary>

```mermaid
flowchart TB
  subgraph v0_1["v0.1"]
    E12["🟡 E12<br/>Determinismo, QA e release"]
    E16["✅ E16<br/>Orientamento e direzionalità"]
    E2["✅ E2<br/>Parità hex del substrato"]
    E8["✅ E8<br/>Terreni, stati e ambiente"]
    E9["✅ E9<br/>Coperture e strutture"]
    E14["🟡 E14<br/>Overwatch e reazioni interat"]
    E18["✅ E18<br/>Predictive Action, thin slic"]
    E4["✅ E4<br/>Motore delle azioni a priori"]
    E5["✅ E5<br/>Reazioni"]
    E7["🟡 E7<br/>Equipaggiamento e loadout"]
    E13["🟡 E13<br/>Conoscenza parziale: vista e"]
    E21["🟡 E21<br/>Presentazione e leggibilità"]
    E6["✅ E6<br/>Roster: 4 eroi"]
    E10["🟡 E10<br/>Obiettivi dinamici e fine pa"]
    E17["🟡 E17<br/>Validazione di stress 4v4"]
    E19["🟡 E19<br/>Classe di mappa e composizio"]
    E47["E47<br/>Mini v0.1 Autobattle: la par"]
    E11["🟡 E11<br/>HUD, log e debug"]
    E20["🟡 E20<br/>HUD Icon Language"]
    E46["🟡 E46<br/>Frontend shell e ciclo di pa"]
    E1["✅ E1<br/>Canone, cataloghi e modello "]
    E15["🟡 E15<br/>Showcase «Il Relè» e golden "]
  end
  subgraph v0_2["v0.2"]
    E23["E23<br/>Muri, porte e interaction gr"]
    E36["E36<br/>Framework degli status: capa"]
    E38["E38<br/>Economia del turno, accoppia"]
    E39["E39<br/>Spatial Transfer — teleport,"]
    E35["E35<br/>Roster 8: Sentinel Directora"]
    E26["E26<br/>Tactical Bot v1"]
  end
  subgraph v0_3["v0.3"]
    E33["E33<br/>Conditional Intent"]
    E27["E27<br/>Percezione completa: vista, "]
    E28["E28<br/>Expert Bot v2"]
  end
  subgraph v0_4["v0.4"]
    E34["E34<br/>Stati del personaggio e tras"]
    E37["E37<br/>Radar di personaggio e gener"]
  end
  subgraph v0_5["v0.5"]
    E40["E40<br/>Il turno simultaneo in rete"]
  end
  subgraph v0_6["v0.6"]
    E41["E41<br/>GAS come runtime delle abili"]
  end
  subgraph v0_7["v0.7"]
    E42["E42<br/>Dedicated server e loop onli"]
  end
  subgraph v0_8["v0.8"]
    E43["E43<br/>Misura a lotti, e il bot che"]
  end
  click E12 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/26"
  click E16 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/175"
  click E2 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/16"
  click E8 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/22"
  click E9 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/23"
  click E14 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/152"
  click E18 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/225"
  click E4 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/18"
  click E5 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/19"
  click E7 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/21"
  click E13 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/151"
  click E21 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/286"
  click E6 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/20"
  click E10 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/24"
  click E17 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/221"
  click E19 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/214"
  click E47 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/952"
  click E11 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/25"
  click E20 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/217"
  click E46 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/934"
  click E1 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/15"
  click E15 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/153"
  click E23 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/324"
  click E36 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/435"
  click E38 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/609"
  click E39 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/704"
  click E35 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/322"
  click E26 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/326"
  click E33 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/330"
  click E27 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/327"
  click E28 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/328"
  click E34 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/244"
  click E37 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/555"
  click E40 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/773"
  click E41 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/774"
  click E42 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/775"
  click E43 "https://github.com/DegrassiAaron/refactor-tactics-main/issues/776"
```

</details>
