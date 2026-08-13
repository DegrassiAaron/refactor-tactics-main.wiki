# La tua prima partita

> Otto passi dall'apertura del gioco alla fine del primo round. Bastano per giocare.

## In breve

Una partita è una sequenza di **round**. In ogni round pianifichi per tutte le tue unità, confermi, e
guardi la risoluzione. L'avversario fa la stessa cosa nello stesso momento, e non vedi il suo piano
finché non parte.

Se ti perdi, la domanda giusta è sempre la stessa: **cosa avrà fatto lui, mentre io facevo questo?**

---

## 1. Scegli la squadra

Nella v0.1 porti in campo **due unità** contro due avversari controllati dal gioco. I personaggi
disponibili sono quattro, e hanno modi di stare in campo molto diversi: chi apre spazio, chi lo nega,
chi colpisce da lontano, chi regge in mezzo.

Non devi conoscerli tutti per iniziare. Scegline uno che ti incuriosisce e uno che ti sembra il suo
opposto: imparerai più in fretta.

📖 [[Personaggi|Personaggi]]

## 2. Seleziona un'unità

Clicca su una tua unità. Il campo ti risponde subito: si accendono le celle che può raggiungere in
questo round.

Quello che vedi acceso **è quello che puoi fare adesso** — non quello che potresti fare avendo più
movimento o un'altra fase.

## 3. Guarda dove può andare

Passa il puntatore su una cella raggiungibile: il gioco ti mostra il percorso che l'unità farebbe per
arrivarci.

Il percorso conta più della destinazione. Passare **davanti** a un nemico non è come arrivare nello
stesso punto passandogli **dietro**, e attraversare l'acqua non è come costeggiarla.

📖 [[Azioni e movimento|azioni-e-movimento]] · [[Griglia e geometria|griglia-e-geometria]]

## 4. Pianifica un'azione

Ogni unità dichiara cosa fa in questo round: attaccare, spostarsi, difendersi, preparare una reazione,
interagire con qualcosa sulla mappa.

Mentre scegli il bersaglio, il gioco ti mostra se lo raggiungi davvero: una copertura in mezzo, un
muro, un dislivello cambiano la risposta. **Quello che vedi è una previsione, non una promessa**: si
basa su dove sta il bersaglio *adesso*, e lui si sta muovendo anche lui.

📖 [[Combattimento e targeting|combattimento-e-targeting]]

## 5. Guarda anche l'altra tua unità

Le due unità agiscono nello stesso round. Se una apre una linea di tiro e l'altra spara, funziona solo
se **l'ordine delle fasi** lo permette — e l'ordine è fisso, uguale per tutti.

È la parte del gioco che ripaga di più: due piani che si incastrano valgono più di due piani buoni
separati.

📖 [[Planning e coordinazione|planning-e-coordinazione]]

## 6. Conferma

Quando il piano ti convince, dai Ready. Da quel momento non si riscrive.

Anche l'avversario conferma il suo, e nessuno dei due ha visto quello dell'altro.

## 7. Guarda la Resolution

I piani partono insieme e vengono risolti in un ordine di fasi che vale per tutti:

```text
Prep → Dash → Blast → Move → Cleanup
```

Chi si prepara agisce prima di chi scatta; chi scatta arriva prima di chi spara; **il movimento
normale viene dopo gli attacchi**. È la regola che spiega la maggior parte delle sorprese del primo
round: sei arrivato dove volevi, ma ci sei arrivato *dopo* che il colpo era già partito.

Se avevi preparato una reazione, è qui che può scattare — e in certi casi il gioco ti chiede una
decisione al volo.

📖 [[Il turno simultaneo|il-turno-simultaneo]]

## 8. Leggi perché è andata così

A fine round hai il registro di quello che è successo, in ordine. Serve a rispondere alla domanda che
ti farai spesso all'inizio: *perché quel colpo non è arrivato?*

Le risposte più comuni sono tre: il bersaglio si era mosso in una fase precedente, qualcosa si è
frapposto, oppure la tua azione è arrivata dopo la sua.

---

## Cosa aspettarti dai primi round

- **Perderai colpi per un esagono.** Non è sfortuna: è che stavi mirando a dove l'avversario *era*.
- **Le prime vittorie vengono dal terreno**, non dal danno. Chiudere un passaggio vale spesso più di
  un attacco riuscito.
- **Il bot non bara**: vede quello che vedresti tu al suo posto. Se ti ha sorpreso, l'informazione per
  prevederlo c'era.

## Errori comuni

| Errore | Cosa succede |
|---|---|
| Mirare a dove il nemico è adesso | Nel Blast lui potrebbe non esserci ancora, o non esserci più |
| Muovere per «avvicinarsi» e basta | Arrivi dopo gli attacchi, spesso allo scoperto |
| Usare le due unità come se giocassero due partite | Si sprecano metà delle occasioni del round |

---

## Stato nel gioco

**Giocabile.** La v0.1 è una partita 2v2 contro avversari controllati dal gioco, su mappa esagonale
multilivello.

## Vedi anche

- [[Come si gioca|come-si-gioca]]
- [[Il turno simultaneo|il-turno-simultaneo]]
- [[Esempio di un round|esempio-di-round]]
