# Deploy della GitHub Wiki

Questo repository è **la sorgente**, ed è anche l'artefatto che il giocatore legge: una copia sola
(**D-076**, 2026-08-10). Prima ce n'erano due e divergevano su 37 pagine su 43, perché il deploy
sincronizzava solo i blocchi di stato e mai il corpo.

> Fino al 2026-08-10 questa pagina diceva l'opposto — «la sorgente vive in `docs/wiki/game/`,
> `docs/wiki/meccaniche/`, `docs/wiki/fazioni/`». Quelle cartelle **non esistono più**: chi
> seguiva l'istruzione cercava una sorgente assente, o ne ricreava una.

## Come si aggiorna

**La prosa si edita qui.** Il deploy serve solo per i blocchi generati.

```bash
python scripts/feature_registry.py deploy --wiki-root <path-del-clone>          # elenca
python scripts/feature_registry.py deploy --wiki-root <path-del-clone> --check  # gate: esce 1
python scripts/feature_registry.py deploy --wiki-root <path-del-clone> --write  # scrive
```

⛔ **Il deploy non esiste più dal 2026-08-21.** Trasportava i **blocchi di stato generati**
(`RT_FEATURE_STATUS`) e la pagina `Stato-delle-feature`, e non toccava nient'altro; lo strumento che
lo eseguiva — `feature_registry.py deploy --wiki-root` — è stato rimosso dal repository insieme al
registro che lo alimentava. Da qui in poi **questa Wiki si modifica solo a mano**, e i 56 blocchi di
stato già pubblicati restano fermi al 2026-08-08.

**I blocchi vanno in fondo alla pagina**, sotto `## Stato di sviluppo` — vedi
[[Page-Template|Page-Template]]. Il deploy lo rispetta: inserisce in cima solo un blocco che
**manca**, mentre aggiorna sul posto quelli che esistono. Una feature appena mappata comparirà
quindi in cima: va spostata a mano una volta, e poi resta.

## L'altra cosa generata: il testo alternativo dei radar

L'`alt` delle immagini dei radar **non si scrive a mano**. Ripete il nome accessibile dell'SVG e i
sei valori disegnati sui raggi, e i valori si ricalcolano dai cataloghi di bilanciamento a ogni
generazione: scriverlo a mano significa che al primo rebalance il grafico dice una cosa e la
descrizione un'altra, senza che nessuno se ne accorga.

```bash
node tools/radar/wiki-alt.ts --wiki-root <path-del-clone> --check   # exit 1 se un alt e' rimasto indietro
node tools/radar/wiki-alt.ts --wiki-root <path-del-clone> --write   # lo riallinea
```

Vale per ogni pagina che incorpori un radar, oggi [[Personaggi|Personaggi]],
[[Profilo tattico|Profilo-tattico]] e le quattro schede del roster v0.1.

## Struttura

| Cartella | Contenuto |
|---|---|
| `Guida/` | pagine di gioco |
| `Meccaniche/` | manuale delle meccaniche |
| `Fazioni/` | pagine fazione |
| `Personaggi/` | schede eroe e roster Paragon |
| `Tecnica/` | pagine tecniche |
| `Meta/` | template, guide di redazione, manifest |
| `images/` | asset pubblicati |

Nel repository del gioco restano solo materiali che **non** sono pagine: gli asset in
`docs/wiki/` (infografiche v0.1, manifest) e in `docs/characters/` i dati, i radar generati e i
34 candidati Paragon. Questi ultimi esistono anche qui come `Personaggi/<slug>.md`: oggi il
testo coincide e differisce solo per l'adattamento dei link, ma **nessun gate lo verifica**.
Se ne modifichi uno, modifica l'altro.

In root restano solo gli **hub**: `Home`, `_Sidebar`, `_Footer`, `Meccaniche`, `Fazioni`,
`Personaggi`, `Stato-delle-feature`.

## Quello che le cartelle non fanno

**L'URL di una pagina è il suo nome file, senza il percorso.** `Meccaniche/coperture.md` si legge a
`/wiki/coperture`, non a `/wiki/Meccaniche/coperture`. Da qui tre regole che non si possono violare:

1. **I nomi sono globalmente unici.** Due pagine omonime in cartelle diverse collidono. È il motivo
   per cui le pagine indice stanno in root: tre `index.md` non possono coesistere.
2. **I link sono per nome**: `[[Coperture|coperture]]`. Un link markdown relativo a
   `Meccaniche/coperture.md` non è affidabile.
3. **Rinominare un file cambia l'URL pubblico** e rompe i segnalibri esterni. Spostarlo fra cartelle,
   no.

Le immagini con path relativo — quelle che puntano dentro `images/` — non risentono dello spostamento:
la base relativa è l'URL della pagina, che è piatto, non la posizione del file.
