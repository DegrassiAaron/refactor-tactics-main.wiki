# Stato del progetto

> ⛔ **PAGINA RITIRATA — 2026-08-21.** Non è più aggiornata e non lo sarà.

Questa pagina era una vista **generata** sopra gli artefatti del Feature Registry — gate di release,
epic, checkpoint, sedute in editor, scenari — pensata per chi legge la Wiki e non ha un checkout del
repository. Il registro e la pagina locale che le facevano da sorgente sono stati **rimossi** il
2026-08-21.

## ⚠️ L'ultimo numero pubblicato qui era sbagliato, non solo vecchio

Questa pagina dichiarava **«0 gate di release verdi su 15»**. Era **falso**: i gate verdi erano
**uno** — `G12`, il packaging Windows, verificato il 2026-08-16.

Il difetto stava nel codice che generava la pagina: contava un gate come verde solo se la sua cella di
stato era **esattamente** `✅`, mentre le celle reali portano glifo, data ed evidenza
(`✅ **2026-08-16** (#923): BUILD SUCCESSFUL…`). Nessuna corrispondeva mai. Nel repository la stessa
misura era pubblicata come **1**, e per giorni le due viste si sono contraddette senza che nessun
controllo se ne accorgesse.

Il difetto è stato corretto nel repository il 2026-08-21, ma **questa pagina non ha mai ricevuto la
correzione**: lo strumento che la ripubblicava è stato rimosso poche ore dopo. È per questo che il
contenuto è stato tolto e non congelato — un numero fermo si può ancora leggere come vecchio, un
numero *sbagliato* fermo si legge come vero.

## Dove guardare adesso

| domanda | dove, nel repository |
|---|---|
| Quanti gate di release sono verdi | `docs/roadmap/v0.1-definition-of-done.md` §3 — è la fonte, e si legge a occhio |
| A che punto sono milestone e checkpoint | `docs/roadmap/roadmap-checkpoint.md` |
| Che cosa contiene la v0.1 | `docs/roadmap/roadmap-v0.1.md` |

Nessuna di queste è generata: sono scritte a mano, e nessuno strumento verifica più che concordino
fra loro.

## Perché è stata ritirata

Decisione **D-181** (il Feature Registry) e **D-182** (gli strumenti che lo servivano), entrambe del
2026-08-21 e registrate nel Decision Log del repository, con l'elenco esplicito di ciò che si perde.
La cronologia di questa pagina resta nella storia git di questa Wiki.

---

*Ritirata a mano il 2026-08-21.*
