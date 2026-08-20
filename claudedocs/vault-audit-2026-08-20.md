# Audit del corpus `refactor-tactics-main.vault/docs` — 2026-08-20

> Misura preliminare all'inserimento in Wiki. **Nessun contenuto testuale della vault è stato
> pubblicato in questo giro**: sono state pubblicate due immagini, verificate una riga alla volta.

## Che cosa c'è

| | |
|---|---|
| Documenti `.md` in root | **91** |
| Immagini (tutto l'albero) | **167**, di cui **147 uniche** |
| File in sottocartelle | 130 — HUD Assets (59), HUD Package (30), TacticalDesigner Archive (41) |
| Repository git | **no** — nessuna cronologia, nessun undo |

⚠️ **La vault non è versionata.** Per questo i duplicati sono stati **spostati in `docs/_duplicati/`**
e non cancellati: una cancellazione qui è definitiva. Se vanno eliminati davvero, è un comando solo.

## Immagini duplicate — fatto

**20 file ridondanti** identificati per hash MD5 (identità byte a byte, non somiglianza di nome) e
messi in quarantena. Regola di scelta: vince il nome descrittivo sul nome generato, la copia meno
annidata, la non-numerata.

| Gruppo | Tenuto | In quarantena |
|---|---|---|
| systems-map | `refactortactics-systems-map(1)` | 4 copie identiche |
| systems-uml | `refactortactics-systems-uml(1)` | 4 copie identiche |
| tattiche | `tactical01…04` | 4 `ChatGPT Image … 07_26_56 (n)` |
| overview fazioni | `constrine-overview`, `resonance-overview` | 2 `ChatGPT Image … 07_39_21 (n)` |
| mappa relay | `mappa_tattica_del_bacino_relay` | 1 `ChatGPT Image … 08_08_46` |
| serie 07_27 / 07_44 | le prime | 5 ricopiate con timestamp successivo |

> 🔎 **Una trappola trovata**: `tactical03.png` è identico a `…07_26_56 **(4)**` e `tactical04.png` a
> `…07_26_56 **(3)**`. La numerazione è stata **invertita** nella ridenominazione: chi si fidasse
> dell'ordine dei nomi accoppierebbe le didascalie sbagliate.

## Immagini pubblicabili — le cinque coppie con nome parlante

Sono l'unico materiale visuale immediatamente utilizzabile: hanno un soggetto dichiarato e una
versione.

| Coppia | Destinazione naturale | Stato |
|---|---|---|
| `RT_Reaction_Tactic_System` v1.1 `VALIDATA` | gemella delle reazioni | ✅ **pubblicata** |
| `RT_LOS_Targeting_Trajectory` | `griglia-e-geometria` o la sua gemella | da verificare |
| `RT_Pathfinding_Traversal` | `griglia-e-geometria-scheda-dati` | da verificare |
| `RT_MapEditor_Page` + UML | `tactical-designer` §1 | da verificare |
| `RT_ScenarioComposer_Page` + UML | `tactical-designer` §2 | da verificare |

Le altre ~35 immagini in root sono `ChatGPT Image <data> (n).png`: **nessun soggetto dichiarato**.
Vanno identificate una per una prima di poter essere collocate, e non conviene farlo prima di sapere
quali pagine le ospiterebbero.

`IMAGE_MANIFEST.csv` classifica **27** immagini — solo quelle del pacchetto HUD — con stati
`CANONICAL_REFERENCE` / `SECONDARY_REFERENCE`. Non copre il resto del corpus.

## Il problema che decide tutto il resto

**Questi documenti non sono autorità.** Sono consolidamenti di chat, cioè esattamente la classe che
`docs/README.md` chiama *«sorgenti non normativi ancora da consumare»*. Nella precedenza della Wiki
— piano canonico → ADR → roadmap → cataloghi → Wiki — stanno **sotto tutto**.

Conseguenza operativa: **la Wiki non si scrive da qui.** Questi documenti servono a tre cose:

1. **rivelare buchi** — argomenti senza pagina;
2. **fornire immagini** — che restano da validare;
3. **segnalare decisioni non ancora recepite** dal repository.

Il contenuto va verificato sugli owner doc prima di pubblicarlo. È la stessa disciplina che ha retto
tutta la consolidazione, e qui serve di più, non di meno: **51 dei 91 documenti sono datati 19 o 20
agosto**, cioè più recenti di parte del canone su cui la Wiki è stata costruita. Alcuni potrebbero
contenere decisioni che superano quanto pubblicato — o proposte che non sono mai state ratificate.
Dall'esterno i due casi si somigliano.

## I 91 documenti, per argomento

Il corpus **si duplica al proprio interno**, ed è la ragione per cui non si può leggere in ordine
alfabetico.

| Argomento | Doc | Nota |
|---|---|---|
| Mappa / geometria / LOS | **15** | il gruppo più grande e più eterogeneo |
| Azioni / action economy | **8** | include Super e Profile Matrix |
| Overwatch / Brace | **7** | quattro si sovrappongono su Overwatch «current» |
| Personaggi / skill | 7 | |
| Roadmap / produzione | 7 | tre versioni di «Roadmap v1.0» |
| Reaction / Clash / TimeBank | 5 | due «current» a una settimana di distanza |
| Percezione / acustica | 5 | |
| Camera / lighting | 5 | **nessuna pagina Wiki corrispondente** |
| HUD / UI / icone | 5 | aggancio: `GAP-4` gruppo A e B |
| Contesto generale | 5 | «master context», «consolidato», «handoff consolidato» |
| Ambiente / elementi | 4 | |
| Lore / worldbuilding | 4 | **già consumato** → `Lore.md` |
| Movimento | 3 | |
| Auxiliary | 2 | pagina **mancante** in Wiki |
| Bot / AI / harness | 2 | |
| Non classificati | 6 | bonus temporanei, cover window, equipaggiamento, planning, timing |

### Cluster da riconciliare prima di leggere

Dove più documenti pretendono di essere «current» sullo stesso argomento, la data non basta: due
«CURRENT» a distanza di giorni possono essere due rami diversi della stessa chat.

- **Overwatch**: `2026-08-13` · `2026-08-17` · `2026-08-20` (×2, di cui uno «QuickContext»)
- **Reaction Clash / Time Bank**: `2026-08-13` e `2026-08-19`
- **Roadmap v1.0**: `2026-08-17` · `2026-08-19` (×2)
- **Auxiliary**: `2026-08-16` e `2026-08-17`
- **Camera**: `2026-08-14` · `2026-08-20` (×2) + uno senza data

## Piano proposto, per fasi

Ogni fase ha una condizione d'uscita e non ne apre un'altra da sola.

| Fase | Contenuto | Perché in quest'ordine |
|---|---|---|
| **1 — fatta** | dedup immagini + le due viste delle reazioni | meccanico e verificabile; nessun testo nuovo |
| **2** | le altre 4 coppie infografica/UML sulle pagine che **già esistono** | il testo è già verificato: si aggiunge solo il colpo d'occhio |
| **3** | i buchi veri: **Auxiliary Units**, **Camera**, **rubble/debris** | argomenti senza pagina — qui la vault aggiunge davvero |
| **4** | riconciliazione dei cluster «current» contro gli owner doc | il lavoro caro: 91 doc → poche affermazioni verificate |
| **5** | le ~35 immagini anonime | solo dopo che le pagine esistono |

**Fase 3 e 4 richiedono una decisione**: se un documento della vault contraddice un owner doc, vince
l'owner doc e il conflitto va in `DOC_CONFLICT_MATRIX.md`. Se invece contiene una decisione che il
repository non ha ancora, non va pubblicata come regola: va segnalata all'autore.

## Fase 1 — che cosa è stato pubblicato

`RT_Reaction_Tactic_System` v1.1, infografica e UML, sulla **gemella** delle reazioni — non sulla
pagina del giocatore: parla di slot, `AllowedResponses`, CP e `MaxPrompts`.

**Infografica**: contenuto verificato riga per riga contro ADR-0004, `spec-reaction-clash-e14`,
D-047, D-070, D-132 e D-021 — **coincide su tutto**. Ha però difetti di resa: in quattro riquadri il
testo si sovrappone. Pubblicata con l'elenco esatto di ciò che è illeggibile e il rimando al testo
valido, come già fa `Tecnica/turnlog-e-determinismo.md` per la sua figura tagliata.

**UML**: si autodichiara *«nomi concettuali dove non confermati da main»*, e la verifica su `Source/`
la conferma — `FRTReactionOpportunity` (15 file), `FRTReactionOpportunityKey` (7) e `DecisionProvider`
(4) esistono; `Opportunity Builder`, `Decision Boundary Orchestrator`, `Response Validator` e
`Response Committer` **no**. La didascalia distingue le due metà invece di marcare tutto `PROPOSED`.
