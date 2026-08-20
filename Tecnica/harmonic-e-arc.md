# Harmonic e ARC — il secondo asse del mondo

> **Tipo:** proposta di design, non normativa — e **non ancora ratificata**.

> 🟡 **Provenienza dichiarata.** Questa pagina consolida due handoff del corpus
> `refactor-tactics-main.vault/docs`, entrambi datati **16 agosto 2026**: *Harmonic Factor System* e
> *Ridefinizione di Arcano / ARC*. Nessuno dei due ha un owner doc nel repository del gioco, nessuna
> feature del registry li copre, e le loro stesse intestazioni si dichiarano *«decisione nuova da
> riconciliare con il repository corrente»*. Qui sono pubblicati **come proposta**, perché altrimenti
> resterebbero invisibili — non perché siano stati approvati.

> **Già giocabile?** No, e non è ambiguo: il sistema descritto qui non ha una riga di codice nel
> progetto. Lo stato dei sistemi che dovrebbe estendere è [in fondo alla pagina](#stato-di-sviluppo).

## In breve

Il mondo di RefactorTactics ha già una grammatica elementale — fuoco, acqua, elettricità, e le loro
interazioni. La proposta aggiunge un **secondo asse**, indipendente dal primo: lo stato *armonico* di
una cella, di un bordo, di una superficie o di una relazione.

La decisione centrale sta in una riga: **Harmonic non è un nuovo elemento.** Non infligge un danno di
tipo nuovo. Modifica *come* gli elementi che già esistono si propagano, quanto durano, per quali
percorsi passano e a quali condizioni una reazione diventa legale.

`ARC` — di cui `Arcane` è il termine colloquiale — è un terzo livello ancora: non un elemento e
nemmeno uno stato armonico, ma la **classe dei fenomeni che il modello armonico pubblico non spiega**.

## I tre livelli, che vanno tenuti separati

Il senso di tutta la proposta è impedire che questi tre finiscano nello stesso enum.

| Livello | Che cosa contiene | Esempio |
|---|---|---|
| **Elementale / fisico** | contributi al mondo: materia, energia, superfici | una cella `Wet`, un incendio che si propaga |
| **Harmonic** | accoppiamento compreso e modellato: stati e operazioni | quella cella è `Attuned`, e una conduzione può essere deviata |
| **ARC** | configurazioni anomale fuori dal modello accettato | una conduzione arriva dove non esiste una relazione valida |

Lo sfondo narrativo dei tre termini — che cos'è l'Harmonic Coupling, che cos'è stato *The Refactor* —
sta in [[Lore|Lore]]. Questa pagina riguarda solo quello che la proposta chiede al **sistema di gioco**.

### Il livello elementale è vocabolario, non un catalogo implementato

> ⚠️ Un vecchio elenco — fuoco, acqua, terra, aria, elettricità, acido, void, arcano — circola come se
> fossero *«gli otto elementi primari canonici»*. **Non lo sono.** Quello che il gioco esegue oggi è un
> catalogo di **superfici**, ed è un'altra cosa: sta in
> [[Mappa, terreni e ambiente|mappa-terreni-e-ambiente]].

Due elementi di quell'elenco hanno un'identità di design consolidata e **nessun runtime**. Vale la
pena tenerne traccia, perché il modo in cui verranno costruiti è già deciso al negativo.

**Terra** — la sua identità è strutturale: geometria, coperture, quota, passaggi, terreno accidentato,
manipolazione dei bordi. I verbi che la descrivono sono *alzare*, *modellare*, *ancorare*, *far
crollare*, *bloccare*, *aprire un passaggio*, *spostare una copertura*, *alterare un bordo*.

> **Terra non è `Rough`, e non avrà un sottosistema proprio.** Il gioco possiede già terreno
> accidentato, quota, coperture, porte, ponti, bordi e topologia. Un contenuto Terra **agisce su
> quelli** — un'operazione di copertura che esiste, una mutazione di struttura che esiste, una
> revisione della mappa se la topologia cambia. Un secondo grafo delle coperture sarebbe la stessa
> mappa raccontata due volte.

**Acido** — e qui l'identità si definisce soprattutto per esclusione:

> **Non è un veleno verde.** Un danno nel tempo con un effetto colorato è la lettura più povera
> possibile. Quella utile è: **corrode la relazione fra materiale e integrità.**

Rende una copertura più fragile, prepara una breccia, degrada un materiale specifico, consuma uno
strato protettivo. Tutte cose che devono agganciarsi a sistemi esistenti — e se un modello di
armatura non esiste, **non si inventa uno status per giustificare il fantasy**: prima serve qualcuno
che lo consumi.

Di entrambi restano aperte le cose che contano davvero: identificativo, tipo di danno, status,
superficie, quale eroe li possiede, in quale release. **Non si crea un terreno «Terra» per riempire
il vuoto.**

## Gli stati armonici

Sei stati, che non appartengono necessariamente a un'unità: possono stare su una cella, un bordo, una
superficie, un campo, un elemento di mappa o una **relazione fra due cose**.

| Stato | Significato |
|---|---|
| `Normal` | nessuna configurazione armonica in corso |
| `Attuned` | predisposto a una interazione armonica futura |
| `Resonant` | configurazione attiva: abilita gli effetti armonici dichiarati |
| `Dissonant` | configurazione disturbata: riduce o interrompe alcune interazioni |
| `Decoupled` | escluso temporaneamente da relazioni armoniche specifiche |
| `Unstable` | fuori equilibrio: può decadere, o produrre una operazione dichiarata |

La distinzione che regge il resto:

```text
cella Wet + Decoupled

  resta Wet
  mantiene tutte le proprietà fisiche dell'acqua
  esce da UNA catena armonica dichiarata
```

> **`Decoupled` non cancella la realtà fisica.** Cancella o riduce una relazione armonica. Chi lo
> legge come «immunità» ha capito un sistema diverso.

## Le operazioni

Un asse armonico caratterizzato da *verbi*, non da un generico `HarmonicDamage`. Nove, nella proposta:

| Operazione | Effetto concettuale |
|---|---|
| `Attune` | prepara una entità o una relazione a una interazione armonica |
| `Anchor` | stabilizza, o rende persistente, una proprietà dichiarata |
| `Redirect` | cambia destinazione o precedenza di una propagazione |
| `Fork` | divide una propagazione lungo più rami validi |
| `Echo` | ripete una interazione compatibile, secondo regole dichiarate |
| `Bind` | crea una relazione temporanea fra due entità |
| `Sever` | interrompe una relazione dichiarata |
| `Invert` | inverte un rapporto specificamente supportato |
| `Refactor` | riconfigura una proprietà o una relazione **whitelistata** |

Nessuna di queste è uno script libero. Ognuna deve dichiarare id, versione, tipi di bersaglio
ammessi, requisiti, proprietà toccata, priorità e boundary, durata, motivo di fallimento, politica di
informazione e mappatura sugli eventi del TurnLog.

## Che cosa un Refactor può riconfigurare, e cosa no

È il vincolo competitivo della proposta, ed è il punto in cui il nome del gioco rischia di diventare
un permesso.

**Ammesso** — primitive già modellate: bordo abilitato o disabilitato, proprietà di un bordo,
appartenenza a una connessione, stato di una superficie o di un campo, instradamento di una
propagazione, direzione e stato di una copertura, opacità, interazione ambientale, relazione
persistente. Un modificatore di targeting o traiettoria solo se l'abilità ne dichiara la politica.

**Vietato** — esecuzione arbitraria di Blueprint, iniezione di codice a runtime, script non validati,
modifica non versionata delle regole del resolver, e qualunque operazione che dipenda da `Tick`, dal
frame o da un montage.

Il resolver resta deterministico: è la stessa proprietà che [[TurnLog e determinismo|turnlog-e-determinismo]]
verifica oggi sul turno.

## La molteplicità cambia il fenomeno, non solo il numero

Direzione proposta — e dichiarata esplicitamente **non definitiva** dalla sorgente:

```text
1 contributo / setup armonico   →  Attunement
2 contributi compatibili        →  Resonant State
3 contributi / soglia forte     →  Local Refactor
```

La sorgente avverte contro la lettura facile: `Harmonic ×3 = Refactor` come regola globale produce
combinazioni non volute. La forma preferita sono **recipe dichiarate**, non una soglia universale.

## Dissonance e Decoupling — il counterplay

Un sistema che si accende senza avere un modo strutturale di essere spento è un sistema che si
bilancia solo con i numeri. La proposta ne prevede due, distinti.

**Dissonance** può impedire o ridurre l'`Attunement`, interrompere una risonanza, alzare la soglia o
il costo di una operazione, spezzare un `Bind`, impedire un `Echo`, destabilizzare un Refactor.

**Decoupling** può escludere una entità da una relazione, impedirle di fare da nodo, bloccare una
propagazione armonica specifica — lasciando intatte le proprietà fisiche.

> Nessuna immunità totale anti-Harmonic come default: contro-mosse mirate e leggibili.

## ARC — perché non è «Harmonic, ma più forte»

`ARC` classifica un comportamento osservato che **non corrisponde** al modello accettato.

```text
atteso        A → B → C
evento ARC    A → C          senza una relazione B valida nota
```

Perché una cosa sia ARC e non semplicemente armonica, deve toccare almeno uno di sette assi:
relazione non prevista, topologia insolita, persistenza fuori modello, eco o ripetizione non
spiegata, informazione incompleta o classificata, attrattore non riconosciuto, oppure un Refactor che
non corrisponde alle recipe pubbliche.

Non basta essere *più forte*, e non è un colore di danno.

### La regola che salva il competitivo

> **Un evento ARC può essere misterioso per i personaggi del mondo. Mai per il resolver.**

«Anomalo per la narrazione» non significa «casuale per il codice». Un'abilità ARC passa comunque per
una operazione predefinita, cambiamenti logici whitelistati ed eventi canonici nel TurnLog.

### Severità

Una scala **di classe di anomalia**, tenuta separata dalla molteplicità elementale — e dichiarata da
verificare contro eventuali classificazioni di incidenti già esistenti:

| Classe | Significato |
|---|---|
| `ARC-0` | irregolarità osservata |
| `ARC-1` | anomalia locale |
| `ARC-2` | anomalia persistente |
| `ARC-3` | Refactor anomalo locale |
| `ARC-X` | non classificata / riservata |

Serve a lore, UI, classificazione degli scenari, risposta agli incidenti e gating dei contenuti.
**Non** a produrre moltiplicatori di danno.

## Le quattro fazioni davanti al fenomeno

Nessuna fazione possiede l'Harmonic: tutte usano tecnologia armonica, con dottrine diverse. Le schede
complete stanno in [[Fazioni|Fazioni]]; qui c'è solo il loro rapporto con questo asse.

| Fazione | Studia | Legge il Refactor come | Operazioni tipiche |
|---|---|---|---|
| [[Conflux\|conflux]] | reti, propagazioni, connessioni, adattamento, emergenza | proprietà naturale dei sistemi abbastanza interconnessi | `Bind` · `Fork` · `Redirect` |
| [[Constrine\|constrine]] | vincoli, geometria, contenimento, stabilità, prevedibilità | utile solo quando i confini sono noti e ripetibili | `Anchor` · `Sever` |
| [[Sentinel Directorate\|sentinel-directorate]] | stabilizzazione, protezione delle infrastrutture, contenimento | prima di tutto un **evento di sicurezza** | `Decoupling` · soppressione |
| [[Resonance\|resonance]] | stati armonici, timing, allineamento, attrattori | risultato visibile di una configurazione più profonda | `Attune` · `Echo` · Refactor controllato |

> La distinzione che la sorgente chiede di preservare parola per parola:
> **Conflux studia la rete. Resonance studia lo stato della rete.**

Sono pattern dottrinali, non kit obbligatori — e **nessun bonus mono-fazione** ne consegue.

## Harmonic Attractors

Alcune configurazioni finali ricorrono in sistemi molto diversi. La proposta le chiama **Harmonic
Attractors** e le tiene deliberatamente aperte: servono a worldbuilding, classificazione dei siti,
obiettivi di scenario, condizioni ambientali rare e preparazione di Refactor controllati.

Due vincoli espliciti: non sono necessari alla v0.1, e **non si raggiunge un attrattore con RNG
nascosto**.

Il punto che la sorgente segnala come controverso è che alcuni attrattori osservati in sistemi diversi
non sono simili — sembrano identici. La spiegazione resta `OPEN`, ed è una scelta narrativa, non una
lacuna.

## Iconografia

Se un asset storico rappresenta l'Arcano come sfera viola fra gli elementi primari, quella grammatica
va rivista: la proposta chiede **discontinuità, offset, topologia divisa, pattern incompleto** per
ARC, e **connessione, interferenza, nodi, linee di fase** per Harmonic.

Il viola può restare come colore secondario, con l'avvertenza che vale in tutta la wiki e che
[[Icone e colori|icone-e-colori]] enuncia per prima: **il colore non è la semantica.**

## Che cosa questa pagina non decide

- L'espansione dell'acronimo `ARC` — restano candidate *Anomalous Refactor Configuration*,
  *Anomalous Resonant Configuration*, *Aberrant Resonance Classification*. Fino ad allora si usa
  `ARC-class` come etichetta.
- Se `Aether` sia un alias storico da migrare, una semantica autonoma da tenere, o materiale da
  deprecare.
- La rappresentazione numerica dell'`Harmonic Factor`: la sorgente chiede esplicitamente di **non**
  fissarlo come `float` prima di aver verificato i modelli esistenti, e preferisce interi o stati
  discreti se il competitivo lo richiede.
- La causa ultima degli attrattori, che resta `OPEN` per scelta.

## Stato di sviluppo

**Nessuna feature del Feature Registry copre questa pagina, e qui non è una scelta editoriale come in
[[Lore|Lore]]: è una misura.** Cercando `harmonic`, `arcane`, `arcano` e `attractor` nel repository
del gioco si trovano due soli file, un handoff archiviato e un piano di audit della wiki. Nessun
owner doc, nessuna decisione nel Decision Log, nessun tag.

La sorgente stessa colloca il lavoro così: consolidamento documentale `NOW`, rappresentazione dati
minima e una sola operazione di riferimento `NEXT`, catalogo esteso e anomalie ARC `LATER` — con
l'istruzione di **non gonfiare la v0.1**.

## Fonti normative

Nessuna. Le sorgenti sono due handoff del corpus vault, archiviati il 2026-08-20 in
`refactor-tactics-main.vault/docs/_consumati/`:

- `RefactorTactics_Claude_Harmonic_Factor_System_Consolidation_2026-08-16.md`
- `RefactorTactics_Claude_Arcane_Redefinition_Consolidation_2026-08-16.md`

Prima che questa pagina possa perdere il banner giallo servono, nell'ordine: una entry nel
`Decision Log`, un owner doc, e una feature nel registry.

## Pagine collegate

[[Lore|Lore]] · [[Fazioni|Fazioni]] · [[Acqua ed elettricità|acqua-e-elettricita]] ·
[[Fuoco e stati|fuoco-e-stati]] · [[Topologia dinamica|topologia-dinamica]] ·
[[TurnLog e determinismo|turnlog-e-determinismo]]
