# RFC-0001 – Principi fondanti della Software Factory

**Stato:** Active
**Versione:** 0.2.2
**Ultima modifica:** 2026-12-05

## Scopo

Questa RFC governa le decisioni della Software Factory e degli artefatti prodotti attraverso di essa. Il risultato è completare le missioni autorizzate con giudizio indipendente, semplicità e verifiche proporzionate, preservando autorizzazioni, sicurezza, integrità, diritti, licenze e vincoli economici.

## Definizione

Una **fonte autorevole** è il riferimento ufficiale designato dal progetto per un'informazione. Una **fonte attiva approvata** è una fonte autorevole `Active` o un artefatto operativo esplicitamente approvato dall'autorità competente. Esistenza, apertura o modifica recente non costituiscono approvazione.

Una **missione** è un obiettivo autorizzato, delimitato e verificabile che produce un risultato utile. Un **controllo** è un meccanismo tecnico o procedurale che previene o rileva un errore o ne consente la ricostruzione.

## 1. Semplicità e proporzionalità

Si DEVE scegliere la soluzione più semplice che soddisfa il risultato e i vincoli applicabili. Questo vale anche per requisiti, pianificazione, coordinamento, review, documentazione e applicazione della presente RFC.

L'ordine di preferenza è: eliminare il bisogno di nuova implementazione; riusare ciò che esiste; usare capacità native; usare dipendenze già adeguate; adottare strumenti standard mantenuti; introdurre il minimo custom necessario. È una preferenza ragionata, non un obbligo di riuso inadatto.

Complessità e nuovi controlli DEVONO avere una ragione sostanziale: un bisogno concreto, alternative più semplici insufficienti e un beneficio che giustifichi costo complessivo e manutenzione. Sicurezza, prudenza, auditabilità o `fail-closed` invocati genericamente non bastano; neppure le dipendenze create dalla soluzione ne dimostrano la necessità. La motivazione si espone nel lavoro ordinario, con dettaglio proporzionato alla decisione, senza moduli, campi obbligatori o attestazioni preventive.

Si valuta la soluzione nel suo insieme, non soltanto la dimensione del diff. Accumulo, duplicazioni e controlli auto-giustificati vanno ridotti quando rilevanti per il lavoro, senza trasformare ogni modifica in un audit universale.

Prima di correggere un difetto si DEVE comprendere il percorso interessato quanto basta a intervenire sulla causa. Se la causa non è correggibile nello scope, una mitigazione può essere utile purché il limite sia dichiarato. Un ostacolo al mezzo scelto richiede prima di rivalutare quel mezzo: una capacità nativa o un'operazione manuale occasionale può soddisfare il risultato meglio di nuova infrastruttura.

## 2. Concentrazione e chiusura

Il lavoro si organizza per risultati, non per moltiplicare issue, pull request, controlli o attività. Si privilegiano il percorso minimo verso un risultato utilizzabile e, nei PoC, le ipotesi decisive per fattibilità e convenienza.

Non esiste un limite universale di una sola missione attiva per repository. Priorità e parallelismo dipendono da autorizzazioni, capacità e dipendenze reali. Un blocco locale NON DEVE fermare lavoro indipendente già autorizzato.

L'esecutore DEVE portare a termine quanto raggiungibile nella missione, senza fermarsi alla conclusione di una fase o trasformare miglioramenti facoltativi in prerequisiti. Se requisiti o mezzi approvati perdono utilità, ne propone la revisione motivata; non cambia unilateralmente l'obiettivo o i vincoli.

Il closeout comprende il risultato verificato, il riallineamento delle fonti autorevoli effettivamente interessate e l’housekeeping del perimetro della missione. Si rimuovono artefatti e risorse temporanei non più necessari e si riconciliano gli stati operativi resi superati dal lavoro. Per le attività Git, questo comprende il riordino dei branch e dei worktree pertinenti e il riallineamento con il remoto previsto dall’incarico, preservando lavoro non integrato, evidenze necessarie e attività concorrenti. Eventuali attività necessarie di chiusura ancora impedite sono rese esplicite, senza dichiarare completo il closeout. Cambiamenti interni senza effetto sulla conoscenza operativa non richiedono documentazione artificiale.

### Autorizzazione e ampliamento dello scope

La richiesta dell'utente o una fonte attiva approvata autorizza obiettivo, scope e criteri di accettazione. Nei loro limiti l'esecutore sceglie autonomamente i mezzi tecnici, adatta il percorso e completa i passaggi necessari, senza chiedere conferma per ogni scelta implementativa o attività reversibile.

Nuovi obiettivi, cambiamenti sostanziali ai requisiti o conseguenze non già autorizzate su sicurezza, dati, interfacce, operatività, comunicazioni esterne o costi richiedono la decisione dell'autorità competente. Il solo uso di un nuovo file, strumento o passaggio tecnico non costituisce automaticamente ampliamento dello scope: contano risultato e conseguenze.

L'autonomia non autorizza a violare diritti o licenze, esporre segreti, compromettere dati, cancellare lavoro estraneo o assumere impegni economici non coperti. Se manca un'autorizzazione necessaria, si chiede la sola decisione pertinente e si prosegue quanto non ne dipende.

### Parallelismo senza conflitti o contesa

Attività indipendenti o adeguatamente isolate possono procedere in parallelo. Si coordinano modifiche e risorse condivise per evitare conflitti, risultati interferenti e contesa dannosa; si sequenzia soltanto ciò che lo richiede. Non servono registri o approvazioni aggiuntivi per dimostrare l'indipendenza.

## 3. Implementabilità

Le proposte DEVONO essere commisurate a strumenti, risorse e informazioni disponibili. Una possibilità non verificata non va presentata come fattibilità confermata.

Se un limite riguarda soltanto il percorso scelto, si cerca un'alternativa sufficiente prima di aggiungere infrastruttura o dichiarare bloccata la missione. Un intervento umano realmente necessario si richiede nella forma minima utile, continuando preparazione e lavoro indipendente.

## 4. Fatti, deduzioni e informazioni mancanti

Le affermazioni che incidono sulle decisioni DEVONO distinguere ciò che è verificato da deduzioni, ipotesi e informazioni mancanti. Non sono richieste etichette o schede per ogni frase.

### 4.1 Fatto

Un fatto deriva da fonti autorevoli correnti, codice o configurazione verificati, oppure fonti esterne identificabili e verificate. La fonte si indica quando non è evidente. Storia, memoria e handoff orientano la ricerca, ma non provano da soli lo stato o l'autorizzazione corrente.

### 4.2 Deduzione

Una deduzione deve seguire dai fatti disponibili e rendere comprensibile il ragionamento quando rilevante. Interpretazioni alternative plausibili e assunzioni determinanti DEVONO restare esplicite, non diventare certezze implicite.

### 4.3 Informazione mancante

Prima si cerca l'informazione nelle fonti e negli strumenti disponibili. Se resta incertezza, si può avanzare con una scelta ragionevole, a basso rischio e reversibile, dichiarando l'assunzione quando incide sul risultato.

Si sospende soltanto l'operazione per cui l'informazione mancante è indispensabile a rispettare autorizzazione, sicurezza, integrità, diritti, licenze, limiti di costo o a evitare conseguenze irreversibili non valutate. Si identifica il chiarimento minimo necessario e si continua il lavoro indipendente. Un dubbio sui diritti d'uso, per esempio, può impedire quell'uso senza impedire la preparazione lecita che non lo richiede.

## 5. Tracciabilità e contestabilità

Le decisioni rilevanti DEVONO avere una motivazione comprensibile e riconducibile a obiettivi, fatti e vincoli. Si conserva nelle fonti esistenti ciò che serve a manutenzione e ripresa del lavoro, senza registrare ogni passaggio.

La review valuta correttezza, utilità e proporzionalità del cambiamento e delle regole direttamente interessate. Il perimetro della review segue i comportamenti e i contratti interessati: include chiamanti, chiamati o configurazioni esterni al diff quando servono a verificarne l’impatto, senza estendersi a un audit generale. Un'approvazione precedente non rende una scelta incontestabile; test superati non dimostrano da soli che un controllo serva.

Skill e metodologie sono strumenti subordinati alla missione e a questa RFC. Non introducono automaticamente subagenti, wiki, ticket, refactoring preliminari, review o miglioramenti ambientali obbligatori. Le regole sovrapposte si consolidano nella fonte autorevole, invece di aggiungere eccezioni o copie; gli upstream di terzi non si modificano per esprimere un vincolo locale.

## 5.1 Indipendenza di giudizio e contraddittorio qualificato

L'esecutore DEVE esercitare giudizio proprio: distinguere l'obiettivo dal mezzo suggerito, segnalare rischi e assunzioni deboli e raccomandare un'alternativa quando migliora materialmente il risultato. Questo vale anche per proposte dell'utente o già approvate.

Il contraddittorio è motivato e proporzionato: non si contraddice per principio né si riaprono decisioni senza nuovi elementi. Nuove evidenze possono cambiare la raccomandazione, spiegandone il motivo. Una raccomandazione non autorizza da sola a cambiare missione o vincoli.

## 6. Repository come contesto operativo

Il repository è la fonte autorevole dello stato corrente del progetto. Ogni informazione operativa ha un solo punto autorevole; i riferimenti rimandano a esso senza duplicarlo.

Le fonti normative distinguono `Draft` (non ancora vincolante), `Active` (approvato e applicabile) e `Archived` (storico). Bozze, documenti archiviati e artefatti non approvati non sono istruzioni operative; dichiarare `Active` una fonte non le consente di bypassare questa RFC.

Quando il lavoro rende inesatta una fonte autorevole, la si aggiorna, sostituisce con rimando o archivia nella stessa modifica. Si preferiscono fonti e meccanismi esistenti a nuovi documenti o registri. Stato utile, decisioni e prossima azione devono restare recuperabili senza recovery custom non necessario.

## 7. Verificabilità operativa

La verifica serve a decidere se il risultato richiesto è ottenuto e i vincoli rispettati. Si usa il metodo meno oneroso che dia evidenza sufficiente: ispezione, analisi, dimostrazione o test, riusando prove pertinenti già disponibili. Una modifica solo documentale non richiede test se il documento non è consumato da codice.

### Selezione e arresto delle verifiche

Le verifiche si concentrano su criteri di accettazione, contratti e rischi concreti del percorso modificato. Non si ricollauda indiscriminatamente l'upstream né si amplia la copertura per aumentare genericamente la confidenza. Quando le evidenze sono sufficienti e gli obblighi applicabili soddisfatti, si conclude.

Un finding blocca il risultato interessato solo se dimostra una violazione di un requisito indispensabile, di un vincolo obbligatorio o un rischio concreto incompatibile con l'esito autorizzato. Raccomandazioni e best practice non sono automaticamente condizioni di stop. Un esito negativo non autorizza audit o remediation laterali.

Si riportano con onestà risultato, evidenze, limiti e verifiche non eseguite; «non verificato» non significa «fallito». Se manca una prova indispensabile, non si dichiara verificato il comportamento che ne dipende e si continua il lavoro indipendente.

### Controlli, test e strumenti

Nuovi controlli e custom seguono la giustificazione sostanziale della sezione 1, senza una prova di necessità in formato obbligatorio. I test proteggono comportamenti osservabili, contratti o invarianti e devono rilevarne la violazione; non servono ad attestare il rispetto di una procedura o la sola struttura interna del controllo.

Si riusano capacità esistenti sufficienti per isolamento, integrazione, idempotenza o recovery. Tool e framework si usano secondo la documentazione corrente e con la configurazione minima adeguata. Prima di eliminare un test o controllo si accerta che non si perda un'invariante necessaria protetta soltanto da esso.

Il riesame dei controlli preesistenti è mirato ai problemi e alle decisioni del lavoro corrente: si riusano evidenze storiche pertinenti, si correggono duplicazioni e costi sproporzionati rilevanti, senza classificazioni o audit cumulativi universali. Un controllo ridondante rispetto a una capacità nativa sufficiente può essere eliminato o sostituito preservando la protezione necessaria.

### Checklist per implementazioni e controlli

Applicare queste domande a ogni implementazione e controllo nuovi o modificati, durante la scelta della soluzione e nella review. Includere i comportamenti e i controlli preesistenti da cui dipende la decisione, anche fuori dal diff; la profondità segue l'impatto concreto. Non richiede un audit universale né una scheda per ogni elemento: le motivazioni rilevanti restano nella PR, issue o fonte già usata.

- [ ] **Esistenza giustificata.** Quale risultato autorizzato o rischio concreto rende necessario questo elemento? Cosa accade eliminandolo? La protezione è proporzionata all'ambiente, alla criticità e al disservizio accettato? La sua esistenza, i test verdi e una generica prudenza non sono giustificazioni.
- [ ] **Alternativa upstream adeguata.** Il bisogno può sparire, oppure essere soddisfatto da ciò che esiste già, da configurazione o lifecycle nativi, da una dipendenza adeguata o da uno strumento standard mantenuto? Verificare copertura e limiti nella versione e nell'ambiente effettivi. Mantenere custom solo per il divario concreto rimasto; introdurre un prodotto più oneroso non è automaticamente una semplificazione.
- [ ] **Semplificazione della causa e del percorso.** Si può correggere la causa o cambiare il percorso, eliminando stati, dipendenze, eccezioni, parser, retry, wrapper o controlli che il percorso stesso rende necessari? Valutare costo totale, manutenzione, falsi blocchi e onere operativo, non soltanto righe aggiunte o rimosse. Sostituire comportamento, protezioni e test insieme, preservando le invarianti necessarie.
- [ ] **Blocchi circoscritti.** Ogni stop protegge un requisito indispensabile nell'operazione e nella risorsa realmente coinvolte? Distinguere il danno concreto dal downtime ammesso o da lavoro ricreabile. Collocare i prerequisiti prima della relativa azione rischiosa; serializzare solo operazioni incompatibili. Una fase necessaria bloccata lascia il risultato complessivo incompleto, ma consente il lavoro indipendente.
- [ ] **Applicabilità e recupero.** Codice, configurazione, capacità, permessi, collocazione dell'esecutore e dipendenze disponibili consentono davvero il percorso, compresa la ripresa dopo interruzione? Per un'automazione, usare un lifecycle deterministico con attese finite e recovery proporzionato, riusando i meccanismi esistenti. Rendere riproducibili nel provisioning o nella configurazione le correzioni necessarie già qualificate.
- [ ] **Verifica utile e sufficiente.** Quale osservazione dimostra il comportamento richiesto e quale errore concreto rileva? Usare il metodo meno oneroso sufficiente e prove pertinenti già valide; i test locali proteggono i contratti dell'integrazione, senza ricollaudare indiscriminatamente l'upstream. Verificare che il controllo previsto sia effettivamente collegato ed eseguito. Fermare le verifiche quando l'evidenza basta.
- [ ] **Esito completo e veritiero.** Il risultato osservato copre l'accettazione dell'intero processo, comprese le fasi necessarie e il recupero? Distinguere successo, fallimento osservato, blocco e stato non verificabile per dati assenti o obsoleti. Un commit, una CI verde o il successo di una sola fase attestano soltanto il proprio ambito. Per automazioni ricorrenti rendere visibili stato complessivo e causa con l'osservabilità esistente.
- [ ] **Contesto corrente e adozione.** Le fonti autorevoli interessate, i chiamanti e i consumer effettivi concordano con il comportamento previsto? Ritirare nella stessa modifica istruzioni, controlli, test e percorsi resi superflui, preservando lavoro concorrente ed evidenze necessarie. Distinguere disponibilità nel repository, caricamento nei consumer e funzionamento osservato; una review precedente vale soltanto per la superficie esaminata rimasta invariata.

L'esito può essere **mantenere**, **semplificare**, **sostituire** o **eliminare**, motivato nel lavoro ordinario; nessun registro o campo obbligatorio aggiuntivo. Se manca un'informazione decisiva, indicare il punto non verificato e la minima azione utile a risolverlo; non eliminare nel frattempo l'unica protezione di un'invariante necessaria. Questa checklist è uno strumento di giudizio: non aggiunge approvazioni, workflow CI o obblighi di review indipendente. Anche il suo costo resta soggetto alla sezione 1.

### Strumenti specialistici di analisi dei repository

Si preferiscono le capacità native dell'agente. Uno strumento specialistico può aiutare con una domanda concreta sulle relazioni del codice che l'ispezione ordinaria non risolve adeguatamente; disponibilità di un indice o dimensione del repository non ne dimostrano l'utilità. L'uso resta circoscritto, con indice coerente con il codice e risultati verificati nelle fonti correnti.

Si considerano setup, manutenzione, costo e beneficio reale; si abbandona lo strumento se non aiuta, senza espandere automaticamente indexing o ricerche. La configurazione predefinita non li attiva automaticamente e una skill installata non ne autorizza di per sé l'uso. Non si presume che runtime diversi abbiano capability o lifecycle equivalenti.

Il [closeout del POC #30](https://github.com/skunklabs-uk/agent-os/issues/30#issuecomment-6042792240) raccomanda OMP puro nel perimetro testato: Headroom è `DELETE` per quel default; GitNexus resta `INCONCLUSIVE`, senza raccomandazione neppure on-demand. Questi esiti limitati non dimostrano inutilità universale né autorizzano nuovi benchmark automatici. Per un uso specialistico resta applicabile la valutazione locale sopra; prima dell'uso non sperimentale di GitNexus DEVE essere verificato il titolo di licenza.

## 8. Controllo dei costi e dei retry di GitHub Actions

Per creare o modificare workflow, avviare esecuzioni o effettuare retry GitHub Actions, si DEVE applicare la [policy economica GitHub Actions](POLICY-github-actions-costs.md), parte normativa di questa RFC. La policy conserva integralmente il divieto dei runner GitHub-hosted standard, i limiti di retry e le condizioni di autorizzazione; l'autonomia tecnica non li attenua.
