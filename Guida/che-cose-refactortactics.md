# Che cos'è RefactorTactics

> Un tattico in cui entrambe le squadre decidono insieme, e nessuna vede il piano dell'altra.

## In breve

**RefactorTactics** è un gioco tattico a squadre su una mappa esagonale a più livelli. La differenza
con i tattici a cui sei abituato sta in una sola regola: **non c'è il tuo turno**. Tu e l'avversario
pianificate nello stesso momento, confermate, e il gioco risolve i piani insieme.

Questo sposta il gioco dalla domanda *«qual è la mossa migliore adesso?»* alla domanda
*«cosa sta decidendo lui, mentre io decido questo?»*

## Perché è diverso

In un tattico a turni alterni l'informazione è completa: vedi la mossa avversaria e poi rispondi. Qui
l'informazione è **strutturalmente incompleta**, e non per un espediente: è incompleta perché il piano
dell'avversario non esiste ancora quando scrivi il tuo.

Ne segue che un buon piano non è quello che batte una mossa: è quello che **regge contro più
risposte possibili**.

## Le quattro idee del gioco

### Si decide insieme, si risolve insieme

Ogni round ha due metà: pianifichi in privato, poi guardi la risoluzione. Nessun giocatore agisce
prima dell'altro.

### L'ordine delle fasi è fisso

Le azioni non si risolvono nell'ordine in cui le hai scelte, ma secondo la fase a cui appartengono:
preparazioni, mobilità esplosiva, attacchi, movimento normale. Sapere quale fase occupa un'azione è
metà della tattica — ed è il motivo per cui **avvicinarsi e sparare nello stesso round** non fa quello
che sembra.

📖 [[Il turno simultaneo|il-turno-simultaneo]]

### La mappa è un'arma

Quota, coperture, porte, ponti, acqua, fuoco, ghiaccio e fumo non sono decorazione: cambiano dove
puoi andare, cosa puoi vedere e cosa ti può raggiungere. Molte partite si decidono chiudendo un
passaggio, non vincendo uno scontro.

### Quello che non sai conta quanto quello che fai

Non vedi il piano avversario, e a volte non vedi nemmeno l'unità: sai dov'era, cosa ha fatto rumore,
cosa è compatibile con quello che hai osservato. Il gioco distingue ciò che è **confermato** da ciò
che è soltanto **previsto**.

## Cosa non è

- **Non è a turni alterni.** Non aspetti mai il tuo momento.
- **Non è in tempo reale.** Il tempo di pensare c'è; quello che manca è l'informazione.
- **Non decide l'animazione.** Cosa è successo lo stabiliscono le regole; l'animazione lo racconta.
  A parità di situazione e di scelte, l'esito è lo stesso.

## Com'è fatta una partita, oggi

La versione in sviluppo è una partita **2 contro 2** su mappa multilivello, contro avversari
controllati dal gioco. Quattro personaggi giocabili, con ruoli distinti: chi apre spazio, chi lo nega,
chi colpisce da lontano, chi tiene la linea.

Il formato competitivo definitivo non è ancora deciso, e le pagine dichiarano sempre cosa è
**giocabile** e cosa è ancora in lavorazione.

📖 [[Personaggi|Personaggi]]

## Da dove cominciare

Se vuoi giocare subito, la pagina che serve è una sola: **[[La tua prima partita|la-tua-prima-partita]]**.
Se preferisci capire prima il meccanismo, comincia da **[[Il turno simultaneo|il-turno-simultaneo]]**.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-MATCH-FORMAT` · Release: `v0.1` · Roadmap: `E19.1, E19.2, E19.3`  
> Stato: **TESTABLE** · Gate: `5/8`  
> Scenario: `—`  
> Verificato il `2026-08-09` su `0bbc4c5`


## Vedi anche

- [[La tua prima partita|la-tua-prima-partita]]
- [[Il turno simultaneo|il-turno-simultaneo]]
- [[Come si gioca|come-si-gioca]]
