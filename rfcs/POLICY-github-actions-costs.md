# Controllo dei costi e dei retry di GitHub Actions

**Stato:** Active
**Ultima modifica:** 2026-11-28

Policy normativa richiamata dalla [RFC-0001, sezione 8](RFC-0001-principles.md#8-controllo-dei-costi-e-dei-retry-di-github-actions). Il testo operativo seguente è estratto integralmente dalla precedente sezione 8; il riferimento alla sezione 7 indica la [sezione 7 della RFC-0001](RFC-0001-principles.md#7-verificabilità-operativa).

Ogni esecuzione o rerun di GitHub Actions DEVE essere valutato rispetto al possibile consumo di credito e alle risorse operative impiegate. I job sui nostri runner ARC non consumano credito GitHub Actions.

### Runner ammessi nell'Organization `skunklabs-uk`

Per i repository dell'Organization `skunklabs-uk`, i workflow NON DEVONO usare i runner GitHub-hosted standard, inclusi i label `ubuntu-*`, `windows-*` e `macos-*`, né espressioni dinamiche di `runs-on` che possano risolversi a tali runner.

I workflow DEVONO usare la classe self-hosted organization-level minima sufficiente tra quelle correnti e approvate dalla fonte operativa Homelab, oggi `ci-standard`, `ci-container` e `ci-build`.

Prima di commit o push che creano o modificano un workflow, ogni `runs-on` interessato DEVE essere verificato. Se nessuna classe self-hosted corrente può eseguire il job, la modifica workflow DEVE fermarsi: si adatta il job, si esegue l'onboarding della classe appropriata oppure si richiede una deroga esplicita all'utente o al Product Owner. Il runner GitHub-hosted NON è un fallback implicito.

Una deroga DEVE essere specifica per workflow e scopo, esplicitare il motivo e l'impatto di costo e non può essere dedotta da urgenza, sperimentazione o indisponibilità temporanea del runner self-hosted.

Il guard organizzativo Homelab è una verifica di secondo livello e NON sostituisce la verifica pre-push. Quando il piano GitHub rende disponibile e viene attivato il blocco nativo dei runner hosted standard a livello Organization, i controlli procedurali o custom divenuti ridondanti DEVONO essere riesaminati secondo la sezione 7.

- I rerun automatici sono ammessi soltanto per job eseguiti sui nostri runner ARC quando non consumano credito GitHub Actions, con un limite finito e ragionevole di tentativi; negli altri casi sono vietati.
- I rerun massivi e indiscriminati sono vietati; sono ammessi retry mirati di più job indipendenti nel rispetto delle altre regole.
- Un job fallito prima dell'avvio del primo step può essere ritentato in modo mirato quando esistono elementi che giustificano il tentativo, per esempio il ripristino del runner o la verifica di una correzione. Un job con lista degli step vuota indica un problema di infrastruttura, billing, quota, permessi o runner, non una failure applicativa.
- Se più workflow falliscono contemporaneamente prima del primo step, si DEVONO fermare i retry indiscriminati e diagnosticare l'eventuale causa condivisa. La diagnosi e la correzione dell'infrastruttura possono proseguire.
- L'esaurimento confermato o sospetto del credito GitHub Actions ferma le esecuzioni e i retry che possono consumarlo, non quelli sui runner ARC che non ne consumano, salvo dipendenze effettive dal servizio interessato.
- Ogni retry che possa consumare ulteriore credito richiede l'autorizzazione esplicita dell'utente o del Product Owner.
- Per i retry che possono consumare credito, dopo l'autorizzazione è consentito al massimo un retry per workflow e per commit o head. Ogni ulteriore retry richiede una nuova autorizzazione esplicita.
- Un retry mirato può verificare una causa o una correzione; i tentativi ripetuti alla cieca sono vietati. Fermare i retry quando non emergono nuovi elementi o persiste un problema condiviso.
- Prima di un retry, usare le evidenze pertinenti disponibili, come log, stato del job, annotazioni, billing o quota, permessi, runner e verifiche locali, senza imporre una checklist universale.
- Le verifiche locali e i controlli proporzionali DEVONO essere preferiti prima di attivare CI costosa.
- L'autorizzazione di una wave autonoma NON autorizza implicitamente spesa CI illimitata.
- Le istruzioni «continua fino al verde» o «non fermarti per failure tecniche» NON prevalgono su questa guardia economica.

La stop condition si applica alle esecuzioni o ai retry GitHub Actions e alle operazioni che dipendono dalla loro evidenza; non blocca lavoro indipendente già autorizzato.
