# Gadget

## Controller · tecnico della conduzione

> «Il campo lo preparo io. Tu ci cammini dentro.»

![Gadget — Controller — Profile Radar: Offesa 5, Durabilità 7, Mobilità 7, Controllo 2, Supporto 1, Informazione 7](https://raw.githubusercontent.com/DegrassiAaron/refactor-tactics-main/main/docs/characters/radar/gadget-profile.svg)

## Identità

Gadget non vince lo scontro in cui entra: vince quello che ha preparato due round prima. Rende
conduttivo il terreno, sfrutta chi si bagna, e trasforma una posizione scomoda dell'avversario in
danno che nessun altro del roster può fare.

È anche **il più fragile dei quattro**: 90 punti vita, nessuna armatura. Se lo raggiungono, cade.

## Ti piacerà se…

- ti diverte impostare una trappola e vederla scattare due round dopo
- guardi la mappa prima di guardare i nemici
- accetti di fare poco danno in un round per farne molto in quello giusto

## Potrebbe non piacerti se…

- vuoi che ogni round produca un risultato visibile
- non ti va di calcolare dove sarà l'avversario, invece di dove è
- odi perdere un personaggio per un errore di posizione

## Profilo tattico

| Aspetto | Valutazione |
|---|---|
| Offesa | media — alta solo quando il setup regge |
| Difesa | **la più bassa del roster** |
| Mobilità | buona |
| Controllo | costruito sull'ambiente, non sulle abilità |
| Supporto | scarso |
| Complessità | alta: chiede di pianificare in anticipo |

[[Come si legge un profilo|Profilo-tattico]]

## Come si gioca

Il ciclo è sempre lo stesso: **prepara, aspetta il momento, converti.**

La preparazione è ambientale — una cella resa conduttiva, un nemico che finisce bagnato. Il momento è
quello in cui l'avversario deve passare da lì o non può uscirne. La conversione è `Linear Discharge`,
che contro un bersaglio **bagnato** fa molto più male del normale.

Quando il setup non c'è, non forzarlo: `Arc Pulse` non consuma niente e tiene la pressione mentre
ricostruisci le condizioni.

## Kit

### Arc Pulse
**Attacco base** · 22 danni · gittata 4 · nessuna attesa

La tua opzione a costo zero. Non riceve il bonus contro i bersagli bagnati: serve a non restare fermo
nei round in cui il campo non è ancora pronto.

### Linear Discharge
**Attacco lineare** · 24 danni · gittata 5 · **+8 contro un bersaglio bagnato** · attesa 2 turni

È il payoff del personaggio. La linea che dichiari resta valida anche se la situazione cambia durante
la risoluzione: se il bersaglio previsto non c'è più, il colpo arriva comunque sulla cella.

**Attenzione**: gli 8 danni in più valgono solo se il bersaglio è bagnato *quando il colpo parte* —
non quando l'hai pianificato.

### Conductive Node
**Preparazione** · rende conduttiva una cella per 2 turni · attesa 2 turni

Si dichiara nella fase di preparazione, cioè **prima** che parta qualsiasi attacco del round. È il
pezzo che rende Gadget un controller e non un attaccante a distanza.

*In sviluppo*: il comportamento completo della cella conduttiva non è ancora definitivo.

### Overload
**Area** · 18 danni · gittata 3 · raggio 1 · attesa 3 turni

Il colpo per quando due o più bersagli si sono raccolti nello stesso spazio. È la punizione di chi si
raggruppa.

*In sviluppo*: la parte che interferisce con i dispositivi non è ancora completa.

### Reactive Capacitor
**Reazione** · scudo 15 a te, 10 danni a chi ti colpisce · attesa 3 turni

L'unica risposta che hai a chi ti arriva addosso. Non ti salva da un focus coordinato: ti fa costare
caro il primo colpo.

## La combo fondamentale

**Bagna, poi scarica.** Qualunque cosa renda bagnato un bersaglio — l'acqua sulla mappa, un alleato
che ce lo spinge — apre la finestra per `Linear Discharge`. Il danno passa da 24 a 32, e sono più
della metà della vita di parecchi bersagli.

Il punto delicato è il tempo: la preparazione avviene in una fase, il colpo in un'altra. Se sbagli
l'ordine, il bersaglio si asciuga o si sposta.

## Sinergie

Gadget lavora bene con chiunque **sposti** i nemici o **crei acqua**: chi spinge un avversario dentro
una pozza sta pianificando il tuo turno insieme al suo.

📖 [[Sinergie e combinazioni|sinergie-e-combinazioni]]

## Contro chi soffre

Chi lo raggiunge. Con 90 punti vita e nessuna armatura, un personaggio mobile che gli chiude la
distanza lo costringe a spendere azioni per sopravvivere invece che per preparare — e un Gadget che
non prepara non fa quasi niente.

## Come affrontarlo

- **Non bagnarti.** Metà del suo danno dipende da una condizione che spesso puoi evitare.
- **Rompigli il ritmo.** Ogni round in cui lo costringi a difendersi è un round di setup perso.
- **Vai addosso.** È il bersaglio più morbido del campo: se puoi sceglierlo, sceglilo.

## Ambiente preferito

Mappe con acqua, passaggi obbligati e spazi stretti dove l'area conta. In campo aperto, senza niente
da preparare, è il personaggio che rende meno.

## Consigli per iniziare

1. Nel primo round non attaccare: guarda dov'è l'acqua e dove dovranno passare.
2. Tieni `Linear Discharge` per quando il bersaglio è bagnato, non per quando è comodo.
3. Se ti hanno raggiunto, non provare a vincere lo scontro: allontanati e ricomincia il ciclo.

## Stato di sviluppo

Generato dal Feature Registry del repository del gioco: dice quanto di questa pagina il gioco esegue davvero. Non modificare a mano.

> ✋ **Nota scritta a mano, aggiornata al 2026-08-17.** I blocchi qui sotto valgono per la
> pagina; questa nota vale per le **singole abilità**, che il Feature Registry non distingue.
> Se le due cose divergono, ha ragione il generato.
>
> **Giocabile.** Attacco base, attacco lineare col bonus contro i bagnati, area e reazione difensiva
> funzionano. La cella conduttiva e l'interferenza sui dispositivi sono **in sviluppo**.


> ⛔ **Fotografia ferma al 2026-08-09** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ENV-ELECTRIC` · Release: `v0.1` · Roadmap: `E8.3`  
> Stato: **INTEGRATED** · Gate: `6/9`  
> Scenario: `Visual.Combat.WaterElectric`  
> Dal 2026-08-09 la scarica ha un **owner nel roster**: `Hero.Gadget.ConductiveNode` **e'** `Action.Electrify` (D-046, nata come D-039). Prima nessun eroe la possedeva e il motore era verde ma non innescabile in partita.  
> Verificato il `2026-08-09` su `f1f85b1`



> ⛔ **Fotografia ferma al 2026-08-08** — il registro che la teneva aggiornata è stato rimosso il 2026-08-21: [[perché, e dove guardare adesso|Stato-delle-feature]]
>  
> **Stato di sviluppo** — **non più generato**: il Feature Registry è stato rimosso il 2026-08-21, e da qui in poi si corregge a mano.  
> Feature: `RT-FEAT-ENV-SYSTEMIC-COMBOS` · Release: `v0.1` · Roadmap: `E8.5`  
> Stato: **INTEGRATED** · Gate: `7/9`  
> Scenario: `Visual.Combat.WaterElectric`  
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
- [[Acqua ed elettricità|acqua-e-elettricita]]
- [[Il turno simultaneo|il-turno-simultaneo]]

---

## Per sviluppatori

Identità dati, statistiche complete, tag e stato di implementazione per abilità: la scheda
tecnica è [[Gadget (scheda dati)|gadget-scheda-dati]], ed è un documento **separato per scelta**.
Questa pagina risponde a «come si gioca»; quella risponde a «quali sono i numeri», e tenerle
distinte è la ragione per cui la ristrutturazione player-first le ha scritte in due posti. L'asset visuale viene
dallo slot Paragon **Gadget** (D-037); la mappatura sta in [[Asset hero Paragon|paragon]].
