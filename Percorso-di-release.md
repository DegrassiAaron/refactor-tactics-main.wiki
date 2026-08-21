# Percorso di release — dalla v0.1 alla 1.0

> **Cosa è**: l'ordine in cui RefactorTactics diventa un gioco competitivo completo, raccontato dal
> lato di chi ci gioca. Per ogni release: **cosa cambia per te**, **cosa dimostra**, **cosa NON
> include**.
>
> **Cosa non è**: un calendario. **Nessuna di queste release ha una data**, e non è una reticenza —
> è che l'ordine è dettato dalle dipendenze, non dal tempo. Una release esce quando i suoi gate sono
> verdi.
>
> La fonte tecnica è [`docs/roadmap/roadmap-post-v0.1.md`](https://github.com/DegrassiAaron/refactor-tactics-main/blob/main/docs/roadmap/roadmap-post-v0.1.md)
> nel repository del gioco. ⛔ **Lo stato feature-per-feature non esiste più**: era in
> [[Stato delle feature|Stato-delle-feature]] e [[Stato del progetto|Stato-del-progetto]], due pagine
> **generate** da un registro rimosso il 2026-08-21. Erano generate proprio perché non potessero
> raccontare una storia diversa da quella del codice; oggi quella garanzia non c'è, e lo stato si legge
> nel repository.

---

## Le dieci release, in ordine

```text
v0.1  Vertical Slice        →  il turno simultaneo funziona e si vede
v0.2  Struttura e finestre  →  il campo diventa manipolabile; roster 8
v0.3  Informazione          →  quello che non sai vale quanto quello che fai
v0.4  Operations            →  partite lunghe su mappe grandi
v0.5  Online Foundation     →  il turno simultaneo regge la rete
v0.6  Ability Runtime       →  le abilità hanno un runtime
v0.7  Competitive Alpha     →  si gioca su un server dedicato
v0.8  Beta / Balance        →  le partite si misurano a lotti
v0.9  Release Candidate     →  niente di nuovo: quello che c'è deve reggere
v1.0  Launch                →  gate di produzione, non una release di feature
```

Le release sono **ordinate**; il lavoro può sovrapporsi quando le dipendenze reali sono soddisfatte.

---

## v0.1 — Vertical Slice

**Cosa cambia per te.** Puoi giocare una partita **2v2 contro il bot**, offline, su una mappa
esagonale a più livelli. Pianifichi entrambe le unità, confermi, e guardi la risoluzione simultanea.

**Cosa dimostra.** Che il turno simultaneo *funziona ed è leggibile*: due squadre decidono senza
vedersi, il resolver applica tutto insieme, e quello che è successo si può rileggere.

**Cosa NON include.** Multiplayer. 3v3. Più di quattro eroi. Mappe grandi.

---

## v0.2 — Struttura e finestre

**Cosa cambia per te.** Il roster passa a **8 eroi**. Il campo smette di essere uno sfondo: muri,
porte e coperture diventano cose che si aprono, si chiudono e si distruggono. Arriva il formato
**Standard 3v3** e un bot che gioca di squadra invece che unità per unità.

**Cosa dimostra.** Che il sistema regge densità maggiore — più unità, più interazioni, più modi di
usare lo spazio — senza che il turno diventi illeggibile.

**Cosa NON include.** Rete. Percezione completa: il bot e tu vedete ancora le stesse cose.

---

## v0.3 — Informazione

**Cosa cambia per te.** Quello che *non* sai comincia a contare. Vista, udito e memoria del contatto
diventano meccaniche vere: puoi ingannare, nasconderti, dedurre. Il bot impara a ragionare su ciò
che crede, non su ciò che è.

**Cosa dimostra.** L'invariante che regge tutta questa release:

```text
belief ≠ knowledge
```

Un'unità agisce su ciò che crede. Se la credenza è sbagliata, l'azione è sbagliata — ed è giusto così.

**Cosa NON include.** Rete. Mappe di classe Operations.

---

## v0.4 — Operations

**Cosa cambia per te.** Mappe grandi, partite da **45–60+ minuti**, più obiettivi contemporanei,
logistica e riposizionamento strategico. Il 4v4 diventa un formato vero — **se** il playtest del 3v3
dice che il sistema regge la densità.

**Cosa dimostra.** Che il gioco funziona anche su una scala dove la mappa non si vede tutta insieme.

**Cosa NON include.** Rete. Il formato competitivo finale **non è deciso**: il 3v3 resta la baseline.

---

## v0.5 — Online Foundation

**Cosa cambia per te.** **Giochi contro una persona.** Lobby privata, due squadre, una partita che
comincia e finisce. Il tuo piano resta tuo: il server è l'unico che lo vede per intero.

**Cosa dimostra.** Che la privacy dell'intento — l'invariante su cui poggia tutto il gioco — regge
quando c'è una rete di mezzo. Oggi quella privacy è vera *perché il gioco è offline*, che non è la
stessa cosa che essere vera.

Il gate è misurabile e severo: **zero byte** del piano avversario devono raggiungere il tuo client
prima del reveal, e un test automatico lo verifica su una partita completa.

**Cosa NON include.** Matchmaking. Ranked. Server dedicato — si gioca ancora su un client che fa
anche da host. **Riconnessione**: se cade la connessione, la partita è persa.

---

## v0.6 — Ability Runtime

**Cosa cambia per te.** Poco, e di proposito: le abilità acquistano un runtime proprio, quindi
effetti, durate e presentazione diventano più ricchi e più consistenti. **Le regole non cambiano.**

**Cosa dimostra.** Che si può aggiungere un motore di abilità (Gameplay Ability System) **senza** che
diventi l'autorità di ciò che accade. Il resolver decide; il runtime esegue e presenta.

Il modo in cui si dimostra è l'unico che conta: si riprende una partita registrata prima e la si
riproduce dopo. **Se il replay diverge, il motore ha deciso qualcosa** — e va corretto.

**Cosa NON include.** Contenuto nuovo. Non è una release di feature.

---

## v0.7 — Competitive Alpha

**Cosa cambia per te.** Si gioca su un **server dedicato**: nessuno dei due giocatori ospita la
partita, quindi nessuno ha il vantaggio di essere in casa. E se cade la connessione, **rientri**.

**Cosa dimostra.** Il loop completo, dall'avvio alla fine, su infrastruttura reale:

```text
avvii il gioco → lobby → entri o crei → giochi → cadi → rientri → finisci
```

**Cosa NON include.** Matchmaking pubblico e ranked: la lobby è ancora privata, ci si trova per
invito.

---

## v0.8 — Beta / Balance

**Cosa cambia per te.** Il bilanciamento smette di essere un'opinione. Le partite si giocano a
**lotti**, e i numeri che ne escono dicono da dove vengono.

**Cosa dimostra.** Un principio che vale la pena leggere due volte:

> Un dato bot-contro-bot **non è evidenza di bilanciamento** finché non sappiamo che il bot sa usare
> la capacità che stiamo misurando.

Un bot che non sa usare `Overwatch` produce numeri in cui `Overwatch` sembra debole. Il numero è
vero, la conclusione è falsa, e niente nel numero lo segnala. Per questo ogni capacità del bot porta
uno stato dichiarato — `PASS`, `PARTIAL`, `FAIL` o `UNTESTED` — sostenuto da uno scenario che
chiunque può rieseguire.

⚠️ **Un win-rate sbilanciato non blocca una release.** Informa il design. Quello che blocca è un
crash, un replay che diverge, un leak di informazione o uno stato invalido: sono cose di natura
diversa, non solo di gravità diversa.

**Cosa NON include.** Feature nuove.

---

## v0.9 — Release Candidate

**Cosa cambia per te.** Niente di nuovo — ed è il punto. Il contenuto si chiude, e da qui in avanti
si corregge soltanto. Arrivano ranked e rating, che hanno senso **solo** quando le regole smettono di
muoversi sotto i piedi di chi ci gioca.

**Cosa dimostra.** Che quello che c'è regge: sicurezza, abusi, e la garanzia che una partita
registrata oggi si possa ancora guardare dopo un aggiornamento.

**Cosa NON include.** Progressione e modding sono dichiarati **tagliabili** fin da ora: se il core
competitivo è pronto, non devono trattenere la 1.0. Dirlo in anticipo costa meno che negoziarlo
sotto scadenza.

---

## v1.0 — Launch

**Cosa cambia per te.** Il gioco è pubblico: lo trovi, lo giochi, lo riguardi.

**Cosa dimostra.** Una frase sola, che è anche il gate finale:

> Una partita competitiva completa può essere **trovata, giocata, risolta, spiegata, registrata e
> riprodotta** su infrastruttura di produzione — senza che il replay diverga, senza che un'informazione
> privata trapeli, e senza che serva l'editor per farla funzionare.

**Cosa NON include.** La 1.0 **non aggiunge feature**. È un gate di produzione: verifica che tutto il
resto esista davvero fuori dalla macchina di chi sviluppa.

---

## Le domande che questa pagina risponde

| Domanda | Risposta |
|---|---|
| Quando entra il multiplayer? | **v0.5**, e in forma privata. Il server dedicato è la **v0.7** |
| Quando si può riconnettere? | **v0.7**. Prima, una disconnessione è una partita persa |
| Quando entra il ranked? | **v0.9**, dopo il feature freeze |
| Perché il bilanciamento è così tardi? | Perché prima serve un bot di cui si sappia *cosa sa fare*: un numero senza quel contesto non è evidenza |
| Cosa manca davvero alla 1.0? | Rete, runtime delle abilità, dedicated, misura del bilanciamento, freeze e gate di produzione — in quest'ordine |

---

> **Nota sulla provenienza.** Le release da **v0.5** a **v1.0** sono state aggiunte alla roadmap il
> **2026-08-13**. Prima non erano *rifiutate*: erano **inesprimibili** — il modello di release del
> progetto si fermava alla v0.4, quindi la rete non poteva avere una release e quindi non poteva
> avere un piano. Le sei nuove non sono una promessa: sono l'ordine di dipendenza, scritto.
