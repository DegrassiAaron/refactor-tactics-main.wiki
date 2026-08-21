# Titolo pagina

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

Due-quattro frasi. Rispondono alla domanda che ha portato qui il lettore, senza rimandare
ad altre pagine. Se servono più di quattro frasi, la pagina copre due argomenti.

## Corpo

Una intestazione per ogni cosa che il giocatore deve decidere, con il nome che userebbe lui.
«Copertura bassa» e «Copertura alta», non «Modello direzionale del bordo».

Numeri, tabelle e diagrammi `text` quando chiariscono; il gergo del codice — id feature,
nomi di scenario, checkpoint di roadmap — resta fuori dal corpo.

## Esempio

Un caso concreto, con posizioni e risultato. Se la regola ha uno scenario di test associato
(lo trovi nel blocco in fondo), l'esempio racconta **quello**: è l'unico esempio che non può
divergere dal gioco.

## Cosa deve ricordare il giocatore

- Tre punti al massimo.
- Quelli che cambiano una decisione in partita, non quelli che riassumono la pagina.

## Stato di sviluppo

Dice quanto di questa pagina il gioco esegue davvero: id feature, release, epic, stato, gate e lo
scenario che la dimostra.

> ⛔ **Dal 2026-08-21 si scrive a mano.** Questa sezione era **generata** dal Feature Registry, che
> è stato rimosso dal repository: non ci sono più marcatori `RT_FEATURE_STATUS` da inserire, e
> nessun deploy che li riempia. ⚠️ **Chi la scrive si assume che invecchi**: metti sempre la data a
> cui la stai verificando, come fanno i 168 blocchi già pubblicati.

## Fonti normative

- `docs/...`

---

## Il contratto, e come si verifica

Questa pagina non è un suggerimento: è la forma che le pagine hanno. Le due regole nuove
rispetto alla versione precedente del template nascono da una misura, non da un gusto.

### 1. Il giocatore legge dall'alto, lo sviluppatore dal fondo

Lo stato di sviluppo **sta in fondo**, sotto `## Stato di sviluppo`, e in cima resta una riga sola
che ci rimanda. *(Fino al 2026-08-21 erano blocchi `RT_FEATURE_STATUS` generati; la regola di
posizione vale uguale per il testo scritto a mano che li ha sostituiti.)*

Prima di questa regola i blocchi si impilavano dopo il titolo, dove il generatore li mette
la prima volta. Su `Guida/mappa-terreni-e-ambiente.md` occupavano **metà pagina** prima della
prima frase; su `azioni-e-movimento.md` la prima riga di prosa era la 107 di 325.
Nessuna informazione è stata tolta: 95 blocchi su 39 pagine sono stati spostati, non ridotti.

**Perché lo spostamento regge al deploy.** `insert_block` inserisce un blocco solo quando
**manca**; quando esiste, l'aggiornamento è una sostituzione sul blocco dov'è
(`scripts/feature_registry.py`). Un blocco spostato a mano resta dove l'hai messo, e continua
ad aggiornarsi.

**L'eccezione, che vale più della regola.** Se un blocco riguarda **un solo paragrafo** e non
l'intera pagina, va lasciato accanto a quel paragrafo con una riga che dica cosa copre —
come `RT-FEAT-UI-SCREEN-HUD` in [[Come si gioca|come-si-gioca]]. Un blocco in fondo dice
«questa pagina»; un blocco inline dice «questo pezzo». Sono due affermazioni diverse.

**Quando arriva una feature nuova** mappata su una pagina, il generatore la inserisce in cima,
perché lì non c'era. Spostala sotto `## Stato di sviluppo` alla prima occasione.

### 2. Le sezioni si contano

Un template che nessuno segue non è un template. Alla revisione precedente, sulle 32 pagine
di manuale: `In breve` 6, `Come funziona` **0**, `Esempio` 4, `Cosa deve ricordare il
giocatore` 9, `Stato nella v0.1` **0**. Le due sezioni a zero sono sparite da qui — le pagine
avevano già deciso che non servivano — e `Stato nella v0.1` è stata sostituita dal blocco
generato, che dice la stessa cosa e non invecchia in silenzio.

Per misurare l'aderenza di oggi:

```bash
for s in "## In breve" "## Esempio" "## Cosa deve ricordare il giocatore" \
         "## Stato di sviluppo" "## Fonti normative"; do
  printf "%-40s %3d\n" "$s" $(grep -rl "^$s" --include=*.md Guida Meccaniche Tecnica Fazioni | wc -l)
done
```

Se un numero resta a zero per due revisioni, si toglie la sezione o si cambia il template.

### 3. Il gate

Dopo qualunque modifica strutturale, dal repository del gioco:

```bash
python scripts/feature_registry.py deploy --wiki-root <clone> --check
```

Deve dire `pagine da aggiornare: 0`. Se dice altro, un blocco è stato rotto nello spostamento.
