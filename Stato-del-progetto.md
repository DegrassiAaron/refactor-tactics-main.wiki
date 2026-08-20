# Stato del progetto

> `GENERATO` · Vista d'insieme sopra gli artefatti del Feature Registry.
> Non modificare a mano: si rigenera con `python scripts/feature_registry.py deploy --wiki-root <clone> --write`.
> E' la stessa cosa che il **Project Control Center** mostra nel repository, per chi legge
> la Wiki e non ha un checkout: la pagina locale e' interattiva, questa e' leggibile.

## Quanto manca alla v0.1

**0 gate di release verdi su 15**. Il progresso si legge `N/M`, mai in
percentuale: un gate `na` esce dal denominatore invece di gonfiare la frazione.

| Gate | Cosa chiede | Stato |
|---|---|:--:|
| **G1** | Build **Editor** + **Game Development** + **Game Shipping** senza warning nuovi | ⏳ |
| **G2** | Suite automation completa verde | ⏳ |
| **G3** | I 10 test nominati dal catalogo esistono — **nove con quei nomi, uno rinominato di proposito** | ⏳ |
| **G4** | Determinismo: 100 ripetizioni, checksum identico | ⏳ |
| **G5** | Nessun gameplay quadrato residuo | ⏳ |
| **G6** | ID stabili e unici per azioni, terreni, equipaggiamento, eroi | ⏳ |
| **G7** | Nessun float in costi, priorità, danni | ⏳ |
| **G8** | Nessun intento avversario replicato | ⏳ |
| **G9** | Il **subset `RELEASE-V01`** delle verifiche manuali è eseguito | ⏳ **2 verdi · 7 parziali · 8 aperte** (2026-08-09) |
| **G10** | Partita completa 2v2 su mappa multilivello, dall'avvio alla vittoria | ⏳ |
| **G11** | KPI misurati e registrati (anche fuori target) | ⏳ |
| **G12** | Packaging Windows Development **e** Shipping | ✅ **2026-08-16** (#923): `BUILD SUCCESSFUL`, un cook e due binari · Development 336 MB · Shipping 167 MB · `.pak` 10,8 MB |
| **G13** | Partita giocabile **senza editor** dalla build packaged | 🟡 **2026-08-10**: partita completa fino alla vittoria sul pacchetto Development (`round 6/12`, per eliminazione, zero crash) — ma sull'**arena di test**. Riserva sotto |
| **G14** | Documentazione allineata | ⏳ |
| **G15** | Tracciabilità delle feature verificabile | ⏳ |

## Le feature, in due tagli

**120 feature** · v0.1 **87** · v0.2 **14** · v0.3 **5** · v0.4 **4** · v0.5 **1** · v0.6 **1** · v0.7 **1** · v0.8 **1** · future **6**.

| Stato | Quante |
|---|--:|
| `IDEA` | 7 |
| `DESIGNED` | 21 |
| `SPECIFIED` | 13 |
| `IMPLEMENTING` | 27 |
| `TESTABLE` | 9 |
| `INTEGRATED` | 22 |
| `RELEASE_READY` | 16 |
| `DONE` | 4 |
| `DEFERRED` (fuori scala) | 1 |

L'elenco per release e area sta in [Stato delle feature](Stato-delle-feature).

## Il lavoro che aspetta una persona

Le sedute in editor, nell'ordine in cui la coda le mette. `ASSET` significa che l'uscita e'
un asset da costruire e committare, `PIE` che e' un verdetto da dare guardando il gioco:
e' il **tipo di lavoro**, non l'evidenza — `U7` e' `ASSET` e verifica anche due voci `PIE-*`.


### BLOCKING — Blocca la v0.1 e si puo' fare adesso (10)

| Seduta | Lane | Stato | Produce |
|---|:--:|:--:|---|
| **U1** Mappa-arena hex | `ASSET` | 🟡 | `DA_HexMap_Arena` e `L_HexArena`, committati |
| **U2** Partita hex, primo giro | `PIE` | 🟡 | verdetto su allestimento e movimento |
| **U3** Input e pianificazione | `PIE` | 🟡 | verdetto su selezione, budget e anteprima del percorso |
| **U4** Combat e linea di tiro | `PIE` | ⏳ | verdetto su forme d'attacco, LOS esagonale e knockback |
| **U5** Bot e HUD | `PIE` | 🟡 | verdetto sul bot su hex e i pesi utility ritarati sulla scala esagonale |
| **U6** Multilivello e partita completa | `PIE` | 🟡 | chiusura di M6 / E2 — sessione D verde |
| **U7** Personaggi Paragon | `ASSET` | 🟡 | i quattro Blueprint-unita' del roster v0.1, committati |
| **U8** Animazioni | `ASSET` | ⏳ | gli anim BP dei quattro personaggi e i montaggi Cast/Hit/Death |
| **U9** Leggibilita' e riferimento visivo | `PIE` | 🟡 | il video (o gli screenshot) di riferimento — DoD di milestone di M8 |
| **U15** HUD, intenti, log e comandi debug | `PIE` | 🟡 | verdetto su leggibilita' e osservabilita' |

### READY — Si puo' fare (3)

| Seduta | Lane | Stato | Produce |
|---|:--:|:--:|---|
| **U18** Verifiche senza prerequisiti | `PIE` | 🟡 | verdetto su quindici voci che non attendono nulla |
| **U20** Confine fra Guard e Brace | `PIE` | ⏳ | verdetto di leggibilita' — un dato per `BAL-1`, non un difetto da correggere |
| **U22** Il gesto dell'autore — ghost, snap e Undo del tool Geometry | `PIE` | ⏳ | verdetto su leggibilita' del ghost, percepibilita' dello snap e granularita' dell'Undo |

### WAITING — Aspetta qualcosa (5)

| Seduta | Lane | Stato | Produce |
|---|:--:|:--:|---|
| **U11** I 4 eroi | `PIE` | 🟡 | i data asset di Gadget, Phase, Riktor e Wraith, e lo spawn 2v2 che li usa |
| **U13** Arena v0.1 | `PIE` | ⏳ | l'arena estesa con quanto serve alle verifiche di contenuto |
| **U14** Ambiente in partita | `PIE` | 🟡 | verdetto sulle regole ambientali e strutturali |
| **U19** Durata, ritmo e scala | `PIE` | ⏳ | numeri di playtest — non difetti |
| **U16** Misura dei KPI | `PIE` | 🟡 | numeri reali nella tabella KPI |

### DONE — Chiuse (3)

| Seduta | Lane | Stato | Produce |
|---|:--:|:--:|---|
| **U21** Luci del graybox e inquadratura della mappa | `PIE` | ✅ | verdetto su leggibilita' della scena e inquadratura, piu' il livello illuminato committato |
| **U24** I `WBP_RT_*` del frontend — banner, modale d'errore, loading e root | `PIE` | ✅ | i primi cinque widget del frontend, sotto `/Game/RT/UI/Framework/` |
| **U27** Il pulsante BACK del modale d'errore, collegato al navigatore | `PIE` | ✅ | il `BACK` di `WBP_RT_ErrorModal` che chiama `BackFromError` invece di essere disegnato e inerte |

## Cosa blocca cosa

La fetta «THIN_SLICE» dell'execution graph: **29 nodi**, **16 dipendenze dure**, **10 relazioni molli** (ordine consigliato o navigazione, che non bloccano).

| Readiness | Quanti | Significa |
|---|--:|---|
| `READY` | 16 | nessun prerequisito duro lo trattiene |
| `BLOCKED` | 3 | un prerequisito duro non e' risolto |
| `DONE` | 3 | fatto |
| `UNKNOWN` | 7 | stato non misurabile senza rete |

> ⚠️ Di **17** nodi su 29 non si conosce lo **stato**: il
> generatore non parla con GitHub, e il checkpoint di quei nodi non dichiara il glifo
> nell'owner. Non e' la stessa cosa della riga `UNKNOWN` qui sopra, che ne conta **7**: quella e' la *readiness* — i nodi che non si sa se
> siano liberi perche' **dipendono** da uno di stato ignoto. Chi non ha prerequisiti
> resta `READY` anche senza stato proprio, perche' nulla lo trattiene comunque.

```mermaid
flowchart LR
  issue_164["✅ #164<br/>DONE"]
  i_issue_164((.)) -.- issue_164
  issue_165["#165<br/>READY"]
  issue_166["#166<br/>UNKNOWN"]
  issue_166 -.- o_issue_166((.))
  issue_314["#314<br/>UNKNOWN"]
  issue_314 -.- o_issue_314((.))
  issue_319["#319<br/>READY"]
  i_issue_319((.)) -.- issue_319
  issue_319 -.- o_issue_319((.))
  issue_512["🟡 #512<br/>UNKNOWN"]
  issue_66["✅ #66<br/>DONE"]
  i_issue_66((.)) -.- issue_66
  issue_75["#75<br/>READY"]
  i_issue_75((.)) -.- issue_75
  issue_170["#170<br/>BLOCKED"]
  issue_171(["#171<br/>UNKNOWN"])
  issue_171 -.- o_issue_171((.))
  issue_625["#625<br/>READY"]
  i_issue_625((.)) -.- issue_625
  issue_625 -.- o_issue_625((.))
  issue_649["#649<br/>READY"]
  i_issue_649((.)) -.- issue_649
  issue_649 -.- o_issue_649((.))
  issue_687["#687<br/>READY"]
  i_issue_687((.)) -.- issue_687
  issue_687 -.- o_issue_687((.))
  issue_287["#287<br/>READY"]
  i_issue_287((.)) -.- issue_287
  issue_288["#288<br/>UNKNOWN"]
  issue_288 -.- o_issue_288((.))
  issue_289["#289<br/>UNKNOWN"]
  issue_289 -.- o_issue_289((.))
  issue_593["#593<br/>READY"]
  i_issue_593((.)) -.- issue_593
  issue_593 -.- o_issue_593((.))
  issue_954["⏳ #954<br/>READY"]
  i_issue_954((.)) -.- issue_954
  issue_955["✅ #955<br/>DONE"]
  i_issue_955((.)) -.- issue_955
  issue_956["⏳ #956<br/>READY"]
  i_issue_956((.)) -.- issue_956
  issue_957["⏳ #957<br/>READY"]
  i_issue_957((.)) -.- issue_957
  issue_542["#542<br/>READY"]
  i_issue_542((.)) -.- issue_542
  issue_542 -.- o_issue_542((.))
  issue_958["⏳ #958<br/>BLOCKED"]
  issue_958 -.- o_issue_958((.))
  issue_959["⏳ #959<br/>BLOCKED"]
  issue_959 -.- o_issue_959((.))
  issue_833["#833<br/>READY"]
  i_issue_833((.)) -.- issue_833
  issue_74["#74<br/>UNKNOWN"]
  issue_74 -.- o_issue_74((.))
  session_U7[["🟡 U7<br/>READY"]]
  i_session_U7((.)) -.- session_U7
  session_U7 -.- o_session_U7((.))
  session_U8[["⏳ U8<br/>READY"]]
  i_session_U8((.)) -.- session_U8
  session_U8 -.- o_session_U8((.))
  session_U9(["🟡 U9<br/>READY"])
  i_session_U9((.)) -.- session_U9
  session_U9 -.- o_session_U9((.))
  issue_164 ==> issue_165
  issue_165 ==> issue_166
  issue_165 ==> issue_314
  issue_165 ==> issue_512
  issue_512 ==> issue_170
  issue_66 ==> issue_170
  issue_75 ==> issue_170
  issue_170 ==> issue_171
  issue_287 ==> issue_288
  issue_287 ==> issue_289
  issue_954 ==> issue_959
  issue_956 ==> issue_959
  issue_955 ==> issue_958
  issue_957 ==> issue_958
  issue_166 -. follows .-> issue_314
  issue_314 -. follows .-> issue_319
  issue_625 -. follows .-> issue_170
  issue_542 -. follows .-> issue_957
  issue_954 -. follows .-> issue_955
  issue_954 -. follows .-> issue_956
  issue_593 -. related .-> session_U7
  issue_593 -. related .-> session_U9
  issue_649 -. related .-> issue_170
  issue_687 -. related .-> issue_170
  issue_833 ==> issue_74
  session_U7 -. implements .-> issue_287
  session_U8 -. implements .-> issue_288
  session_U9 -. verifies .-> issue_289
  classDef ready fill:#173a2a,stroke:#4ec98a,color:#e6e9ef;
  classDef blocked fill:#3a1f22,stroke:#e06c75,color:#e6e9ef;
  classDef waiting fill:#3a3320,stroke:#e0b050,color:#e6e9ef;
  classDef done fill:#1e2b24,stroke:#4ec98a,color:#99a1b3;
  classDef unknown fill:#22262f,stroke:#4a5162,color:#99a1b3;
  classDef stub fill:#0f1115,stroke:#5a6273;
  class issue_164,issue_66,issue_955 done;
  class issue_165,issue_319,issue_75,issue_625,issue_649,issue_687,issue_287,issue_593,issue_954,issue_956,issue_957,issue_542,issue_833,session_U7,session_U8,session_U9 ready;
  class issue_166,issue_314,issue_512,issue_171,issue_288,issue_289,issue_74 unknown;
  class issue_170,issue_958,issue_959 blocked;
  class i_issue_164,o_issue_166,o_issue_314,i_issue_319,o_issue_319,i_issue_66,i_issue_75,o_issue_171,i_issue_625,o_issue_625,i_issue_649,o_issue_649,i_issue_687,o_issue_687,i_issue_287,o_issue_288,o_issue_289,i_issue_593,o_issue_593,i_issue_954,i_issue_955,i_issue_956,i_issue_957,i_issue_542,o_issue_542,o_issue_958,o_issue_959,i_issue_833,o_issue_74,i_session_U7,o_session_U7,i_session_U8,o_session_U8,i_session_U9,o_session_U9 stub;
```

**Come si legge.** Freccia piena `==>` una dipendenza dura: finche' l'origine non e' fatta,
la destinazione non puo' cominciare. Freccia tratteggiata un legame che **non blocca** —
`follows` e' ordine consigliato, `related` navigazione, `implements`/`verifies` dicono chi
realizza e chi giudica. Il cerchietto attaccato a un nodo e' un **lato libero**: a sinistra
vuol dire che niente lo trattiene, a destra che non sblocca niente di dichiarato.

La **forma** dice chi deve intervenire: rettangolo `CODE` (repository), rettangolo doppio
`ASSET` (un asset da costruire e committare), rettangolo arrotondato `PIE` (un verdetto
davanti all'editor). Il colore ripete la readiness, che e' scritta dentro ogni nodo: serve
a scorrere la figura, non a decodificarla.

### Le stesse dipendenze, in tabella

| Nodo | Lane | Dominio | Readiness | Dipende da | Abilita |
|---|:--:|---|:--:|---|---|
| **#164** | `CODE` | actions_reactions | `DONE` | — | #165 |
| **#165** | `CODE` | actions_reactions | `READY` | #164 | #166, #314, #512 |
| **#166** | `CODE` | actions_reactions | `UNKNOWN` | #165 | — |
| **#314** | `CODE` | actions_reactions | `UNKNOWN` | #165 | — |
| **#319** | `CODE` | core_simulation | `READY` | — | — |
| **#512** | `CODE` | core_simulation | `UNKNOWN` | `DecisionBoundary`, #165 | #170 |
| **#66** | `CODE` | map_environment | `DONE` | — | #170 |
| **#75** | `CODE` | objectives_match | `READY` | — | #170 |
| **#170** | `CODE` | tooling_data_qa | `BLOCKED` | #512, #66, #75 | #171 |
| **#171** | `PIE` | tooling_data_qa | `UNKNOWN` | #170 | — |
| **#625** | `CODE` | map_environment | `READY` | — | — |
| **#649** | `CODE` | tooling_data_qa | `READY` | — | — |
| **#687** | `CODE` | map_environment | `READY` | — | — |
| **#287** | `CODE` | characters_content | `READY` | — | #288, #289 |
| **#288** | `CODE` | characters_content | `UNKNOWN` | #287 | — |
| **#289** | `CODE` | characters_content | `UNKNOWN` | #287 | — |
| **#593** | `CODE` | characters_content | `READY` | — | — |
| **#954** | `CODE` | objectives_match | `READY` | — | #959 |
| **#955** | `CODE` | core_simulation | `DONE` | — | #958 |
| **#956** | `CODE` | ui_presentation | `READY` | — | #959 |
| **#957** | `CODE` | tooling_data_qa | `READY` | — | #958 |
| **#542** | `CODE` | tooling_data_qa | `READY` | — | — |
| **#958** | `CODE` | core_simulation | `BLOCKED` | #955, #957 | — |
| **#959** | `CODE` | tooling_data_qa | `BLOCKED` | #954, #956 | — |
| **#833** | `CODE` | map_environment | `READY` | — | #74 |
| **#74** | `CODE` | objectives_match | `UNKNOWN` | #833 | — |
| **U7** | `ASSET` | characters_content | `READY` | — | — |
| **U8** | `ASSET` | characters_content | `READY` | — | — |
| **U9** | `PIE` | characters_content | `READY` | — | — |

Un `—` non e' un dato mancante: a sinistra significa che **niente lo trattiene**, a
destra che **non sblocca niente di dichiarato**. Nella pagina locale gli stessi due casi
si vedono come un collegamento staccato.

### Capability

Una capacita' che gli scenari chiedono e che il gioco non ha ancora. Finche' manca,
gli scenari che la dichiarano restano `BLOCKED` — e questa tabella dice **chi la
portera'**, che e' l'unica cosa che nessun'altra fonte sapeva.

| Capability | Disponibile | La fornisce | Scenari in attesa |
|---|:--:|---|--:|
| `DecisionBoundary` | sì | #165 | 6 |

## Diagnostica

**0 errori** · **44 warning** dal validator del registry. Un errore fa fallire il gate e blocca la consegna; un warning e' una lacuna dichiarata.

---

Le viste di dettaglio vivono nel repository e non sulla Wiki, perche' citano file e righe:
`docs/roadmap/*.shortlist.md` per epic, feature, scenari, milestone e sedute.
