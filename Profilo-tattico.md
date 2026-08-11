# Profilo tattico

<!-- RT_FEATURE_STATUS:BEGIN RT-FEAT-CHAR-RADAR-MODEL -->

> ⚠️ **Progettata, non implementata.** Questa pagina descrive una meccanica **decisa e documentata** che il gioco **non esegue ancora**: oggi non è giocabile. Blocco generato dal Feature Registry, non modificare a mano.  
> Feature: `RT-FEAT-CHAR-RADAR-MODEL` · Release: `future` · Roadmap: `—`  
> Stato: **SPECIFIED** · Gate: `1/4`  
> Scenario: `—`  
> Verificato il `2026-08-12` su `f17cc0b`

<!-- RT_FEATURE_STATUS:END RT-FEAT-CHAR-RADAR-MODEL -->

Ogni personaggio di RefactorTactics si legge lungo **sei dimensioni**. Non sono statistiche del gioco:
sono il vocabolario con cui confrontare due eroi senza mettere a confronto numeri che parlano lingue
diverse.

Dire «Bastion ha 120 punti vita e Vektor ne ha 100» è vero e dice poco. Dire «Bastion è forte in
Durabilità e debole in Mobilità, Vektor il contrario» descrive due modi di giocare.

## Le sei dimensioni

| Dimensione | Risponde a |
|---|---|
| **Offesa** | Quanta pressione mette? Riesce a chiudere un bersaglio ferito? |
| **Durabilità** | Quanto regge quando il focus è su di lui? |
| **Mobilità** | Quanto è libero di scegliere dove stare? Sa entrare e uscire da uno scontro? |
| **Controllo** | Quanto condiziona *dove* gli altri possono stare e passare? |
| **Supporto** | Quanto migliora la squadra invece di sé stesso? |
| **Informazione** | Quanto vede, quanto si fa vedere, quanto sa nascondersi? |

L'ordine è sempre questo. Cambiare l'ordine dei raggi cambia la forma del grafico a parità di valori,
e due profili disegnati con ordini diversi non si possono confrontare.

## Come si legge una forma

Un profilo si valuta a colpo d'occhio: **la forma conta più dei singoli numeri**.

- Una figura molto sbilanciata verso un lato è un personaggio **specializzato**: fa una cosa meglio
  di chiunque e paga altrove.
- Una figura ampia e regolare non è «un personaggio forte»: è un personaggio senza identità, e in
  RefactorTactics è un difetto di design, non un obiettivo.
- Un picco isolato è di solito la **meccanica firma** dell'eroe, quella che dà il senso a tutto il
  resto del kit.

I punteggi vanno da 1 a 10, dove 5–6 è la media del roster e un 10 segnala un tratto che *definisce*
il personaggio, non un semplice «molto forte».

## Dove finiscono le altre meccaniche

Le sei dimensioni assorbono i sistemi del gioco invece di moltiplicarsi:

- **Overwatch e reazioni** → Controllo, Informazione, Supporto o Offesa, secondo cosa fa la reazione;
- **Rumore e percezione** → Informazione;
- **Stealth** → Informazione, e Mobilità quando serve a spostarsi non visti;
- **Coperture e ambiente** → Controllo, Durabilità o Supporto, secondo l'effetto.

Non esiste un raggio per ogni sistema. Sei dimensioni si leggono, dodici no.

## ⚠️ I valori non sono ancora pubblicati

Questa pagina descrive **come** si legge un profilo. I punteggi dei personaggi del roster
([[Flux|flux]], [[Riva|riva]], [[Bastion|bastion]], [[Vektor|vektor]]) **non sono ancora definiti**, e
finché non lo saranno non compariranno qui.

È una scelta: un grafico con dei buchi non si distingue da un grafico che dichiara delle debolezze, e
pubblicare quattro profili inventati per riempire la pagina insegnerebbe cose false su come si gioca.

Quando i valori arriveranno, arriveranno con il ragionamento che li ha prodotti.

## Profilo e build

Un giorno lo stesso personaggio avrà più profili: uno **base** e uno per ogni variante o build
scelta. L'obiettivo è mostrare che una build **cambia la forma** — sposta il personaggio verso uno
stile diverso — invece di renderlo semplicemente più forte su tutta la linea.

Vedi anche: [[Personaggi|Personaggi]] · [[Sinergie e combinazioni|sinergie-e-combinazioni]]
