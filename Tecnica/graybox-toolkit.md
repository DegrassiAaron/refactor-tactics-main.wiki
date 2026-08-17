# Graybox Toolkit

> **Tipo:** pagina tecnica · **Audience:** chi costruisce mappe e asset

Il **Graybox Toolkit** è il linguaggio con cui si costruiscono e si validano le mappe **prima** dell'arte finale. Non è arte provvisoria: è un **contratto**, e quel contratto sopravvive all'arte che lo sostituirà.

![Il kit graybox: scala di riferimento, kit base, regole e roadmap](../images/wiki/core/24_graybox-toolkit-overview.png)

## Perché esiste

- **Iterare in minuti**, non in settimane: una mappa si prova appena è disegnata.
- **Testare la leggibilità** quando è ancora economico cambiarla.
- **Fissare le proporzioni** una volta sola, così che due persone che modellano separatamente ottengano pezzi che combaciano.
- **Separare logica e presentazione**, che è l'invariante su cui poggia tutto il resto.

## I quattro canali

```text
GEOMETRIA 3D      che cosa è          silhouette, ingombro, famiglia
COLORE / ACCENT   in che stato è      mai da solo
TRASFORMAZIONE    cosa è successo     una porta aperta ha il pannello spostato
OVERLAY           stato ambientale    acqua, ghiaccio, fumo
```

La regola che li tiene insieme: **niente si distingue dal solo colore.** Se due cose differiscono solo per tinta, in scala di grigi — o per chi non distingue quei due colori — l'informazione non degrada: **sparisce**.

## La scala

| Parametro | Valore |
|---|---:|
| 1 unità Unreal | 1 cm |
| Lato dell'esagono | 1,50 m |
| Larghezza della cella (lato a lato) | ~2,60 m |
| Da vertice a vertice | 3,00 m |
| Raggio interno | ~1,30 m |

> ⚠️ **È una scala d'arte, non di design.** Serve a dimensionare mesh e proporzioni — *quanto è grande questo modello*. **Non** si usa per dimensionare mappe: quelle si misurano contando i **Move** necessari ad attraversarle, non i metri.

## Quello che l'immagine dice e il progetto no

L'infografica qui sopra è una vista d'insieme, e su **tre** punti semplifica in modo che contraddice le regole del gioco. Vale la pena saperlo prima di usarla come riferimento.

| L'immagine dice | La regola è |
|---|---|
| «Snap alla griglia esagonale — allineamento perfetto, sempre» | **Un muro non deve seguire il perimetro dell'esagono.** Un edificio ha angoli a 90° e stanze rettangolari; la griglia si sovrappone alla geometria, non viceversa — vedi [[Griglia e geometria|griglia-e-geometria]] |
| «Pivot centrato» | Il pivot è **in basso al centro** per gli oggetti che stanno *dentro* una cella, e al **centro del bordo** per quelli che stanno *fra* due celle |
| «Niente sbordo oltre il volume cella» | Vale solo per gli oggetti legati a una cella. Una **copertura o una porta stanno sul bordo**, che appartiene a due celle: sporgono da entrambe, ed è corretto |

E l'**ingombro dell'unità** indicato — `1,10–1,20 m` — è la misura del cilindro **di oggi**, non un obiettivo: occupa quasi la metà della larghezza della cella, e lasciare spazio leggibile a coperture, percorsi e superfici richiederebbe di ridurlo. È una domanda ancora aperta.

## Architettura — una proposta, non il codice di oggi

![Proposta di architettura per il toolkit graybox](../images/wiki/technical/25_graybox-toolkit-architettura-proposta.png)

> 🔴 **Questo diagramma descrive un'architettura che non esiste ancora.** Delle classi che nomina, **una sola** è reale (`FRTCellId`); due esistono con un altro nome, e le altre nove — validator, catalogo prototipi, assembler, asset contract — **non sono in `Source/`**.
>
> È pubblicato perché è una proposta leggibile e utile a discutere la forma che il toolkit potrebbe prendere. **Non** va usato per cercare simboli nel codice, né citato come documentazione di struttura.

## Dove vivono le regole vere

Questa pagina racconta il toolkit. Le regole normative stanno nel repository del gioco:

- **contratto di ingombro, pivot e presentazione** → `spec-graybox-placement-contract.md`
- **geometria e authoring** → `spec-hex-geometry-authoring.md`
- **percorsi, naming e scala d'arte** → `convenzioni-contenuti-ue.md`
- **stadi di maturità degli asset** (`C0–C6`, `E0–E5`) → `spec-asset-pipeline.md`

## Pagine collegate

- [[Griglia e geometria|griglia-e-geometria]]
- [[Coperture|coperture]]
- [[Porte|porte]]
- [[Collisioni|collisioni]]
