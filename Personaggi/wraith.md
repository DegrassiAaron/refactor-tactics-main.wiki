# Wraith

## Striker · duellante predittivo

> «Non ti colpisco dove sei. Ti colpisco dove stai andando.»

![Wraith — Striker — Profile Radar: Offesa 4, Durabilità 7, Mobilità 9, Controllo 4, Supporto 1, Informazione 6](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/wraith-profile.svg)

## Identità

Wraith è il personaggio che si muove più di tutti e che, proprio per questo, può permettersi di
scegliere ogni scontro. Sei celle di movimento, uno scatto che attraversa i nemici invece di
fermarsi contro di loro, e una reazione che gli toglie 20 danni dal primo colpo serio che incassa.

Il suo tema è la previsione: leggere dove passerà l'avversario e trovarsi già lì. La parte del kit
che esprime quell'idea in modo più diretto — l'intercetto su chi entra in una cella — **non è
ancora nel gioco**, e la scheda lo dice esplicitamente più sotto.

## Ti piacerà se…

- ti diverte indovinare la mossa dell'avversario un turno prima che la faccia
- vuoi essere tu a decidere quando comincia lo scontro e quando finisce
- ti piacciono i personaggi che risolvono i problemi spostandosi, non incassando

## Potrebbe non piacerti se…

- preferisci una posizione solida a una serie di scelte da rifare ogni round
- non ti va di sbagliare previsione e restare esposto senza aver ottenuto niente
- vuoi un kit completo da subito: il pezzo che dà il nome al personaggio arriva più avanti

## Profilo tattico

| Aspetto | Valutazione |
|---|---|
| Offesa | media, concentrata sullo scatto |
| Difesa | media — 100 punti vita, e riduce un colpo ogni due turni |
| Mobilità | **la più alta del roster**: 6 celle |
| Controllo | limitato finché l'intercetto non è nel gioco |
| Supporto | assente |
| Complessità | alta: sbagliare previsione costa quanto sbagliare posizione |

[[Come si legge un profilo|Profilo-tattico]]

## Come si gioca

Il ciclo è **leggi, attraversa, esci.**

Prima leggi: guarda le celle da cui l'avversario dovrà passare, non quelle dove si trova adesso. Poi
attraversa — `Passing Blade` è uno scatto di tre celle che infligge 20 danni a **tutte** le unità
sulla linea, non solo alla prima. Due nemici allineati valgono il doppio dello stesso scatto.

Poi esci. Con 6 celle di movimento non sei obbligato a restare dove hai colpito, ed è quello a
tenerti vivo: 100 punti vita non reggono uno scontro prolungato.

`Deflection` copre l'errore, ma una volta ogni due turni: è una rete, non un piano.

## Kit

### Pulse Shot
**Attacco base** · 21 danni · gittata 4 · nessuna attesa

L'opzione neutra. La usi nei round in cui muoverti costerebbe più di quanto rende, senza consumare
nulla e senza rovinarti la posizione per il turno dopo.

### Passing Blade
**Scatto lineare** · 3 celle · 20 danni a ogni unità attraversata · attesa 2 turni

Il pezzo più forte del kit. **Attraversa la linea invece di fermarsi al primo bersaglio**: è la
differenza fra questo e una carica, ed è il motivo per cui vuoi che i nemici siano in fila. Se il
percorso si blocca, ti fermi dove sei arrivato.

### Deflection
**Reazione** · toglie 20 danni al colpo diretto che l'ha innescata · attesa 2 turni

Non è uno scudo e non lascia punti vita di riserva: modifica **quel** colpo e basta. Contro un colpo
grosso vale moltissimo, contro un colpo piccolo l'hai buttata via — e non decidi tu quale arriva
prima.

### Feint
**Controllo** · marca una cella per 1 turno e ti concede uno spostamento · gittata 3 · attesa 2 turni

Il pezzo di previsione che puoi usare oggi: dichiari dove pensi che si sposterà il duello e ti metti
nella posizione per approfittarne.

*In sviluppo*: la marcatura della cella e lo spostamento non sono ancora rappresentati insieme in
modo completo.

### Intercept Shot
**Reazione** · 16 danni e ferma il movimento di chi entra nella cella che controlli · gittata 1 ·
attesa 2 turni

**Non è ancora nel gioco.** È l'abilità che dà il nome all'identità del personaggio, ma richiede la
finestra di risposta durante la risoluzione: nella versione attuale non occupa uno slot di reazione
e non scatta mai.

Quando arriverà, le varianti sceglieranno fra **preciso** — 20 danni su una sola cella — ed
**esteso**, che controlla una linea di tre celle per 14 danni ciascuna.

## La combo fondamentale

**Allineali, poi attraversali.**

`Passing Blade` è l'unica azione del roster che paga di più quando i bersagli sono in fila invece che
sparsi: tre celle di scatto, 20 danni a chiunque incontri sul percorso. Un avversario che si
raggruppa ti sta regalando il turno.

La seconda metà della combo è l'uscita. Lo scatto ti lascia dall'altra parte dello scontro, e con sei
celle di movimento hai ancora la possibilità di scegliere se restare o sparire. Chi entra e basta,
con questo personaggio, muore.

## Sinergie

Wraith lavora bene con chi **costringe i nemici a mettersi in fila** o a percorrere una strada sola:
chi spinge, chi chiude uno spazio, chi rende costoso un passaggio. Non ti serve che gli alleati ti
proteggano — ti serve che rendano prevedibile l'avversario.

📖 [[Sinergie e combinazioni|sinergie-e-combinazioni]]

## Contro chi soffre

Chi non gli concede una linea. Coperture, angoli chiusi e mappe frammentate tolgono valore allo
scatto, perché il percorso si interrompe prima di aver attraversato qualcuno.

Soffre anche chi lo obbliga a un duello frontale: 100 punti vita non sono pochi, ma sono meno di
quelli del personaggio più resistente, e una volta consumata `Deflection` non ha nient'altro con cui
ridurre i danni.

## Come affrontarlo

- **Cambia rotta.** Tutto il suo valore è nell'aver indovinato dove andavi.
- **Non metterti in fila.** Due unità allineate sono un solo scatto da 40 danni complessivi.
- **Consuma la sua reazione.** Un colpo piccolo può spendere la sua riduzione da 20 prima che arrivi
  quello che conta davvero.
- **Chiudi le linee di vista.** Coperture e angoli valgono più della corsa: inseguirlo non funziona.

## Ambiente preferito

Spazi aperti con linee lunghe e poche interruzioni, dove sei celle di movimento diventano davvero
sei. Corridoi stretti e mappe piene di coperture lo costringono a giocare come un attaccante
qualunque, che non è.

## Consigli per iniziare

1. Prima di muoverti, chiediti dove sarà il nemico **alla fine** del round, non dove è adesso.
2. Non usare `Passing Blade` su un bersaglio solo se puoi aspettare un turno e prenderne due.
3. Dopo aver colpito, spendi il movimento che ti resta per uscire dalla portata degli altri: il
   round in cui rimani fermo accanto a chi hai attaccato è quello in cui perdi il personaggio.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

> ✋ **Nota scritta a mano, aggiornata al 2026-08-17.** I blocchi qui sotto valgono per la
> pagina; questa nota vale per le **singole abilità**, che il Feature Registry non distingue.
> Se le due cose divergono, ha ragione il generato.
>
> **Giocabile, ma incompleto.** Attacco base, scatto che attraversa e riduzione del danno funzionano.
> La finta è **in sviluppo**. L'intercetto predittivo — la sua abilità più caratteristica — **non è
> ancora nel gioco**: aspetta il sistema delle finestre di risposta.


> ⛔ **Fotografia ferma al 2026-08-10** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ACTION-PREDICTIVE` · Release: `v0.1` · Roadmap: `E18.1, E18.2`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Spec.Predictive.WhiffOnEmptyCell`  
> Verificato il `2026-08-10` su `800b83a`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-REACTION-PREPARED` · Release: `v0.1` · Roadmap: `E5.1, E5.2, E5.3, E5.4, E5.5`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Combat.CounterStrikesBack`  
> Verificato il `2026-08-08` su `2094b86`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-CHAR-V01-ROSTER` · Release: `v0.1` · Roadmap: `E6.1, E6.2, E6.3, E6.4, E6.5, E6.6, E6.7`  
> Stato: **INTEGRATED** · Gate: `6/8`  
> Scenario: `Combat.BasicAttack`  
> Verificato il `2026-08-08` su `2094b86`


## Vedi anche

- [[Indice personaggi|Personaggi]]
- [[Overwatch e zone controllate|overwatch]]
- [[Reazioni e previsioni|reazioni-overwatch-e-previsioni]]

---

## Per sviluppatori

Identità dati, statistiche complete, tag e stato di implementazione per abilità: la scheda
tecnica è [[Wraith (scheda dati)|wraith-scheda-dati]], ed è un documento **separato per scelta**.
Questa pagina risponde a «come si gioca»; quella risponde a «quali sono i numeri», e tenerle
distinte è la ragione per cui la ristrutturazione player-first le ha scritte in due posti. L'asset visuale viene
dallo slot Paragon **Wraith** (D-037); la mappatura sta in [[Asset hero Paragon|paragon]].
