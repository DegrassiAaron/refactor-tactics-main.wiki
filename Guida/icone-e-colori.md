# Icone e colori — come si legge lo schermo

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

Lo schermo ti dice le cose **due volte**: con la forma e con il colore. La forma è il canale
principale, il colore è il rinforzo — mai il contrario.

È una scelta di progetto con una conseguenza pratica per te: **non devi mai dedurre niente dal solo
colore.** Se ti sembra di doverlo fare, o è un difetto da segnalare, o stai guardando la cosa
sbagliata.

## La regola che governa tutte le altre

> **Il colore è il secondo canale. La silhouette è il primo.**

Ogni icona deve restare distinguibile **in scala di grigi**, e non è un modo di dire: il grayscale è
il *test di accettazione*. Un'icona che funziona solo a colori **non viene accettata**.

Le quattro icone delle fasi sono l'esempio più puro — una barra che si sposta lungo quattro punti, e
niente altro:

![Le icone delle quattro fasi a 96, 48, 24 e 16 pixel, su fondo scuro e su fondo chiaro](images/wiki/core/36_icone-fasi-calibrazione.png)

Funzionano a **16 pixel**, su chiaro e su scuro, senza un solo colore. E `Dash` resta distinto da
`Move` per disegno — frecce contro percorso con nodi — non per tinta.

## Le famiglie che vedrai

| Famiglia | Che cosa dice |
|---|---|
| **Phase** | in quale fase del turno si risolve qualcosa — sono **4**, e resteranno quattro |
| **Action** | che tipo di azione stai guardando |
| **Status** | in che stato è un'unità o una cella |
| **Certainty** | quanto ti puoi fidare di ciò che l'anteprima mostra — sono **3** |
| **Identity** | chi è: gli eroi del roster, più alleato e nemico |

> 🔵 **Aggiornato il 2026-08-20, e questa tabella portava due numeri sbagliati.** Elencava quattro
> famiglie invece di cinque — `Identity` mancava — e dava `Action: 9`, che era una fotografia vecchia:
> una misura del 2026-08-19 ne contava **37**. Il numero non è stato sostituito con un altro numero di
> proposito: **si conta, non si scrive**. La fonte è `URTIconLibrary::RequiredIconIds()`, e un
> conteggio copiato in una pagina invecchia senza che nessuno se ne accorga.

**Il runtime dichiara dodici categorie**, non cinque: alle cinque qui sopra si aggiungono ambiente,
interazione con la mappa, informazione, reazione, coordinazione, avvisi e obiettivi. Sono
**dichiarate e volutamente vuote** nella v0.1, e non vanno riempite perché esistono immagini
disponibili.

> ⚠️ **Una categoria vuota è legale. Una chiave dichiarata con un'immagine mancante no.** La prima è
> una scelta; la seconda è una copertura che sembra esserci e non c'è.

## Le tre certezze non usano il colore

È il caso in cui la regola si vede meglio. `Confermato`, `Previsto` e `Incerto` — le tre certezze del
piano, spiegate in [[Planning e coordinazione|planning-e-coordinazione]] — si distinguono **per come
sono disegnate**:

| Certezza | Come appare |
|---|---|
| **Confermato** | linea **piena** |
| **Previsto** | linea **tratteggiata**, più l'icona della squadra da cui dipende |
| **Incerto** | linea **dissolta**, con un `?` |

Nessuna delle tre ha un colore proprio. Puoi leggere il tuo piano in bianco e nero.

> ⚙️ **Le certezze sono tre, e non diventano quattro.** Il tipo interno che le rappresenta ha anche un
> valore `Unknown`, che **non è un livello da disegnare**: significa che la classificazione non è
> stata prodotta, non che il giocatore stia guardando qualcosa di ancora più incerto. Le tre chiavi
> sono elencate a mano proprio per questo — derivarle automaticamente dall'enum ne produrrebbe una
> quarta, semanticamente sbagliata. **La mancata derivazione automatica è voluta.**

## Cosa il colore *non* ti dice

Tre errori facili, e tutti e tre costano una decisione sbagliata:

- **Gli elementi non cambiano squadra.** Un fuoco alleato è dello stesso colore di un fuoco nemico. A
  cambiare è *chi lo ha causato*, non *che cosa è*.
- **Il colore di fazione non indica mai amico o nemico.** Sono due assi distinti: la fazione è
  identità, l'appartenenza è un'altra cosa.
- **Alleato e nemico si distinguono per forma**, anche in monocromia. Non fidarti della tinta per
  quella lettura: è la lettura che il colore rinforza, non quella che decide.

### Squadra e fazione, in quest'ordine

La squadra dipende dalla **partita** — alleato o nemico, e cambia da un match all'altro. La fazione è
**narrativa**, e resta la stessa anche in uno specchio in cui le due squadre appartengono alla stessa
organizzazione. Non esiste nessun «fazione A = squadra blu».

L'ordine in cui lo schermo vuole essere letto è questo, e non è casuale:

```text
1.  chi è          il personaggio
2.  con chi sta    la squadra
3.  come sta       lo stato tattico
4.  da dove viene  la fazione
```

Le prime tre cambiano una decisione in partita. La quarta racconta chi è: sta in fondo perché è
l'unica che puoi ignorare senza sbagliare una mossa.

## Perché il movimento non è verde e l'attacco non è rosso

Lo sono *quasi*. L'associazione è mantenuta, la tinta no: il verde è virato al blu (`#009E73`) e il
rosso all'arancio (`#D55E00`).

La ragione è concreta. Un verde puro e un rosso puro **convergono** sotto deuteranopia e protanopia —
e Movimento e Attacco sono adiacenti nella stessa barra delle azioni, cioè esattamente il punto in cui
confonderli costa di più.

E anche così, la tinta non basta da sola: le due restano distinte soprattutto per **forma**, un
percorso con nodi contro un reticolo con impatto.

## Cosa deve ricordare il giocatore

- **Se stai deducendo qualcosa dal solo colore, fermati.** Nessuna informazione del gioco vive solo
  lì: cerca la forma che la porta.
- **Una linea tratteggiata è una dipendenza, non un'incertezza.** Vuol dire che quel pezzo del piano
  dipende da un alleato — e con un alleato si parla.
- **Un elemento sulla mappa non ha squadra.** Il fuoco che vedi non è «tuo» o «suo»: è fuoco.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-12** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-UI-ICON-LANGUAGE` · Release: `v0.1` · Roadmap: `E20.1, E20.2, E20.3`  
> Stato: **IMPLEMENTING** · Gate: `1/7`  
> Scenario: `—`  
> Verificato il `2026-08-12` su `2471a37`


## Fonti normative

- `docs/technical/tooling/brief-icone-v01.md` — owner di *quali icone servono, come si chiamano, di che colore sono*
- `docs/technical/systems/progettazione-hud.md` — i token chrome e il rosso critico
- `docs/decisions/RT_PDR_00_Decision_Log.md` — `D-031`

---

## Per sviluppatori

Questa pagina **non ha una scheda dati**, e la ragione è il test del modello gemellare: quello che il
giocatore non deve leggere sono tre righe, non una pagina.

Eccole:

- **`D-031` — nessun widget referenzia una texture.** Il gameplay produce una **chiave**, la UI la
  risolve nel catalogo: `UI.Icon.<Categoria>.<Nome>`. Il prefisso `UI.Icon.` non è decorazione — senza,
  `Status.Wet` come icona e `Status.Wet` come Gameplay Tag sarebbero la stessa stringa in un log.
- **L'elenco delle chiavi non si scrive a mano.** Lo deriva `URTIconLibrary::RequiredIconIds()` dai
  dati di gioco — catalogo azioni, tag di stato, fasi, roster. Se il brief e il codice divergono, ha
  ragione **il codice**: l'elenco nel brief è una fotografia.
- **Il colore è provvisorio, e il brief lo dichiara.** I token semantici `RT_Sem_*` vengono da un
  sorgente **non versionato**, e un sorgente non versionato «non può essere citato come specifica». I
  valori si rileggono quando la issue di riconciliazione chiude. I numeri qui sopra sono quelli di
  oggi, non quelli definitivi.

Restano volutamente **senza token**: le quattro `Phase.*`, `Action.Wait`, `Status.Reveal`,
`Status.Obscured` e i quattro eroi di `Identity`. Per la prima passata sono neutre e si distinguono per
silhouette — che è comunque il primo canale.
