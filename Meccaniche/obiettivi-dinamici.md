# Obiettivi dinamici

> **Tipo:** guida giocatore, non normativa

> **Già giocabile?** Lo stato di sviluppo dei sistemi citati qui è [in fondo alla pagina](#stato-di-sviluppo).

## Perché servono

Gli obiettivi danno alla partita un motivo per **muoversi e contestare spazio**. Sono particolarmente importanti in un gioco con coperture e Overwatch: senza una pressione esterna, aspettare potrebbe diventare troppo conveniente.

## Interact

Il design di E10.1 prevede che un'unità possa interagire con un oggetto **adiacente** durante il Blast.

Gli oggetti previsti includono:

- porte;
- console;
- ascensori;
- generatori;
- sprinkler;
- ponti;
- obiettivi.

Il fatto che `Action.Interact` esista nel catalogo non significa che tutti questi oggetti siano già giocabili: E10 è ancora assente dalla build corrente.

> **L'azione è una sola.** Fino al 2026-08-10 il catalogo ne spediva due, `Interact` e `Activate`, e questa pagina le nominava entrambe. `Action.Activate` è stata **ritirata**: «attivare un dispositivo» *è* un'interazione, e tenerle separate era una doppia verità senza differenza. Lo Stable ID vecchio non è più interpretabile: `D-134` ha rimosso anche la strategia di redirect (`ResolveLegacyActionId`), perché il gioco non è rilasciato e non esiste un corpus di replay versionati da preservare. Tenere in vita una traduzione che nessun dato usa sarebbe stata la seconda verità che il ritiro esisteva per togliere.

> ⚙️ **Che cosa `Interact` chiede davvero, sulle porte** — deciso il 2026-08-17. Universalmente, una
> sola cosa: `DoorState = Open`. Non `Toggle`, non `Close`, non `Unlock`. **Chiudere** una porta è una
> domanda separata e ancora aperta (`INT-7`), e finché resta aperta nessuna pagina dovrebbe prometterla.

## Obiettivo contestabile

La regola pianificata per E10.2:

- la verifica del controllo avviene nel **Cleanup**;
- anche una unità che usa `Wait` può contestare se soddisfa le condizioni di presenza;
- se le due squadre contestano in modo paritario, **nessuna ottiene progresso**.

Vale la pena aggiungere il resto del contratto, perché elimina tre domande ricorrenti: la verifica
avviene **dopo** gli effetti ambientali e i KO; le unità fuori combattimento **non** contribuiscono;
progresso e conteggi sono **interi**; e nessun esito dipende dal frame rate o da come la scena viene
mostrata.

> **Contendibile e posseduta non sono opposti.** Un'area può essere tua *e* contesa nello stesso
> momento: sono due informazioni distinte — chi la possiede, e se qualcuno la sta disputando — e
> schiacciarle in un unico stato perderebbe la prima.

## Che cosa dà controllare un'area

> 🟡 **Progettato, non in partita.** Questa sezione consolida il handoff *Contested Areas & Automatic
> Team / Environmental Advantage* del corpus vault del 2026-08-20, archiviato in
> `refactor-tactics-main.vault/docs/_consumati/`. La decisione di design è presa; il runtime no.

La domanda che il sistema vuole farti fare è una sola:

> **«Vale la pena conquistare, difendere o negare quell'area?»**

E non questa: *«a chi assegno il gettone?»*

### Niente gettoni, ed è una decisione esplicita

Non esiste — e non deve nascere — una valuta di squadra da amministrare: nessun inventario di cariche,
nessun premio da assegnare a un'unità, nessuna scelta di destinatario in pianificazione.

Il motivo è di carico, non di gusto: la pianificazione coordina già movimento, abilità, reazioni,
orientamento, intenti alleati, percorsi, aree, collisioni e risorse. Un secondo livello *«chi riceve
il bonus?»* sarebbe una seconda economia del turno sopra la prima.

> **Gli obiettivi cambiano temporaneamente le condizioni tattiche della squadra o della mappa. Non
> distribuiscono una valuta.**

### Tre cose che un'area può cambiare

| Dominio | Che cosa tocca | Esempi |
|---|---|---|
| **Condizione di squadra** | regole temporanee della tua squadra | mobilità, difesa, efficienza |
| **Conoscenza di squadra** | **solo** la qualità di ciò che sai già legalmente | un relè sensori |
| **Stato della mappa** | l'infrastruttura logica | alimentazione, acqua, ventilazione, controllo di un ponte |

> ⚠️ **Il vincolo assoluto sulla conoscenza.** Un bonus sensori **non** trasforma *ignoto* in
> *visibile*, non legge stato segreto e non legge i piani nemici. Può al più rendere meno incerta
> un'informazione che avevi già acquisita — un rumore, per esempio.

### Il vantaggio non arriva mai nel turno in cui conquisti

```text
Pianificazione R5   la tua squadra pianifica con le regole di sempre
Risoluzione R5      conquisti l'area
Cleanup R5          il controllo è acquisito
Pianificazione R6   il vantaggio può essere attivo
```

Non è un ritardo tecnico: **un vantaggio non modifica mai un piano già confermato.** Applicarlo a R5
cambierebbe l'esito di decisioni prese quando quella regola non esisteva.

### Tenere un'area non la rende una rendita

Due modi di attivarsi, e la differenza sta tutta in che cosa si sta modellando:

| | Come funziona | Per cosa |
|---|---|---|
| **A impulso** | scatta alla **conquista**, dura un round, poi scade | condizione di squadra, conoscenza |
| **Finché la controlli** | attivo mentre l'area è tua, si spegne quando la perdi | infrastruttura: un circuito, un ponte |

La regola che evita la palla di neve è nel primo:

> **Mantenere l'area non rinnova l'impulso.** Lo prende chi **cambia** il controllo, non chi lo
> conserva.

```text
R4 Cleanup   Blu conquista il relè      →  R5: bonus attivo  →  R5 Cleanup: scade
R6, R7…      Blu tiene il relè          →  nessun nuovo impulso
più avanti   Rosso lo conquista         →  Rosso prende il proprio impulso
```

Per l'infrastruttura vale il contrario, ed è giusto così: un ponte alimentato non si spegne dopo un
round solo per simmetria. Il senso della feature è «infrastruttura controllata».

### Un vantaggio non decide al posto tuo

Può cambiare condizioni, disponibilità o stato. **Non può aprire un menu.**

```text
✅  controlli il nodo di alimentazione  →  quel gruppo di porte è alimentato
✅  controlli il ponte                  →  la transizione diventa disponibile
❌  conquisti il nodo                   →  «scegli quale porta aprire»
```

Se una porta richiede una scelta, resta un normale `Interact`. Il controllo dell'area può renderla
alimentata o accessibile — non aggiunge una seconda interfaccia di comando.

## Fine partita

E10.3 prevede tre vie:

1. eliminazione della squadra avversaria;
2. raggiungimento dell'obiettivo;
3. raggiungimento del `RoundLimit`.

Al `RoundLimit`:

- vince chi ha più progresso obiettivo;
- progresso pari = **pareggio dichiarato**.

## RoundLimit

Non è una costante universale del gioco. È un dato del formato.

Per il **2v2 v0.1**:

- valore iniziale: **12**;
- banda di riferimento: **10–14** round;
- hard cap indicativo: **14–16**.

Cambiare il formato non deve richiedere di ricompilare il gioco.

## Stato reale

La roadmap corrente marca E10 come **assente**: non ci sono ancora test `Objectives.*`/l'implementazione completa degli oggetti contestabili. Questa pagina documenta il comportamento pianificato, non una feature già pronta.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.


> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> 🚧 **Parzialmente giocabile.** Il codice esiste ma la feature non è completa: i gate qui sotto dicono quanto manca. Blocco **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-OBJECTIVE-SYSTEM` · Release: `v0.1` · Roadmap: `E10.1, E10.2`  
> Stato: **IMPLEMENTING** · Gate: `2/9`  
> Scenario: `Spec.Objective.PointSurvivesKO`  
> La partita **puo' finire** per obiettivo, ma in mappa **non esiste ancora un oggetto da attivare**: manca il consumatore, non la regola.  
> Verificato il `2026-08-08` su `2094b86`


## Fonti normative

- `docs/roadmap/roadmap-v0.1.md` §E10
- `docs/gameplay/spec-durata-partita-e-scala-mappe.md`
