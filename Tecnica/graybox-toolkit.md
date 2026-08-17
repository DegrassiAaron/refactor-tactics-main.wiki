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
| **Altezza del volume-cella** | **2,50 m** |

> ⚠️ **È una scala d'arte, non di design.** Serve a dimensionare mesh e proporzioni — *quanto è grande questo modello*. **Non** si usa per dimensionare mappe: quelle si misurano contando i **Move** necessari ad attraversarle, non i metri.

> 🔑 **Una cella non è un pavimento esagonale: è un volume.** Un prisma di lato 1,50 m e alto 2,50 m, e i prismi si toccano anche in verticale — sopra il soffitto di una cella c'è il pavimento di quella del piano sopra, senza intercapedine.
>
> Le due dimensioni sono **indipendenti**: quando il lato è passato da 1,00 a 1,50 m, l'altezza è rimasta 2,50. Chi modella ha due riferimenti, la pianta e l'alzato, e non deriva l'uno dall'altro. **Le larghezze si misurano sulla larghezza, le altezze sull'altezza** — sembra ovvio detto così, ma il contratto ha misurato le altezze contro la larghezza fino al 2026-08-17, e il modo in cui l'errore si è mostrato vale la pena raccontarlo: la guida chiamata *«massima»* valeva il **69%** del volume con la scala vecchia e il **104%** con quella nuova. Una massima che sfora ciò che delimita, e che cambia segno quando cambia la scala, è la firma di un denominatore sbagliato.
>
> L'effetto della cella più larga a parità di altezza è che smette di sembrare un pozzo — era più alta che larga (rapporto `1,44`), ora è quasi quadrata in sezione (`0,96`) — e **tutto ciò che ci sta dentro si rimpicciolisce senza che nessuna misura cambi**: una copertura alta resta il 22% dell'altezza ma passa dal 32% al 21% della larghezza, e l'unità dal 69% al 46%. È metà di quello che il kit chiedeva, ottenuto non facendo nulla.

> ✅ **Ed è la scala che governa anche il mondo — deciso il 2026-08-17.** Per otto giorni non lo era: nessuna mappa impostava quel valore, giravano tutte al default di **1,00 m**, e le due scale divergevano di **1,5×**. La decisione (`D-163`) sceglie la scala d'arte, e le mappe si adeguano.
>
> ⏱️ **Il cambio non è ancora atterrato.** Finché la issue di migrazione è aperta il gioco gira ancora a `1,00 m`, quindi un asset modellato adesso è **corretto per il canone e 1,5× grande per la mappa di oggi**. Modella comunque a `2,60 m`: rifarlo alla scala vecchia significherebbe rifarlo due volte.
>
> Il costo è più piccolo di quanto sembri — **due righe di default e zero asset**, perché nessuna mappa serializza quel valore e cambiarlo le migra tutte insieme. C'è anche un test da aggiornare, e vale la pena saperlo: qualcuno aveva scritto una guardia che *pinna* quel default, con accanto la frase «non si cambia senza migrazione». Ha fatto esattamente il suo lavoro.
>
> La parte cara è un'altra: ciò che è posato a mano in coordinate mondo dentro i livelli **non scala**, e si vede solo aprendoli.

## Quello che l'immagine dice e il progetto no

L'infografica qui sopra è una vista d'insieme, e su **tre** punti semplifica in modo che contraddice le regole del gioco. Vale la pena saperlo prima di usarla come riferimento.

| L'immagine dice | La regola è |
|---|---|
| «Snap alla griglia esagonale — allineamento perfetto, sempre» | **Un muro non deve seguire il perimetro dell'esagono.** Un edificio ha angoli a 90° e stanze rettangolari; la griglia si sovrappone alla geometria, non viceversa — vedi [[Griglia e geometria|griglia-e-geometria]] |
| «Pivot centrato» | Il pivot è **in basso al centro** per gli oggetti che stanno *dentro* una cella, e al **centro del bordo** per quelli che stanno *fra* due celle |
| «Niente sbordo oltre il volume cella» | Vale solo per gli oggetti legati a una cella. Una **copertura o una porta stanno sul bordo**, che appartiene a due celle: sporgono da entrambe, ed è corretto |

E l'**ingombro dell'unità** indicato — `1,10–1,20 m` — è la misura del cilindro **di oggi**, non un obiettivo. Misurato nella scala a cui le mappe girano davvero, occupa il **69%** della larghezza della cella: lasciare spazio leggibile a coperture, percorsi e superfici richiederebbe di ridurlo a circa un terzo di quanto è. È una domanda ancora aperta.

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
