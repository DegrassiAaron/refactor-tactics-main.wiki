# Deploy della GitHub Wiki

Questo repository è l'**artefatto pubblicato**, non la sorgente. La sorgente vive nel repository
principale, in `docs/wiki/` e `docs/characters/`.

## Come si aggiorna

Non si edita una pagina qui: si edita la sorgente e si esegue il deploy.

```bash
python scripts/feature_registry.py deploy --wiki-root <path-del-clone>          # elenca
python scripts/feature_registry.py deploy --wiki-root <path-del-clone> --check  # gate: esce 1
python scripts/feature_registry.py deploy --wiki-root <path-del-clone> --write  # scrive
```

Il deploy trasporta i **blocchi di stato generati** (`RT_FEATURE_STATUS`) e la pagina
`Stato-delle-feature`; la prosa si copia a mano sul file corrispondente. Una modifica fatta solo qui
non torna a monte: rimane finché nessuno la nota.

## Struttura

| Cartella | Contenuto | Sorgente |
|---|---|---|
| `Guida/` | pagine di gioco | `docs/wiki/game/` |
| `Meccaniche/` | manuale delle meccaniche | `docs/wiki/meccaniche/` |
| `Fazioni/` | pagine fazione | `docs/wiki/fazioni/` |
| `Personaggi/` | schede eroe e roster Paragon | `docs/characters/` |
| `Tecnica/` | pagine tecniche | *solo clone* |
| `Meta/` | template, guide di redazione, manifest | *solo clone* |
| `images/` | asset pubblicati | |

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
