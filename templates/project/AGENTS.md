# AGENTS

## Autorità e autonomia

La fonte normativa è [RFC-0001](https://github.com/skunklabs-uk/agent-os/blob/main/rfcs/RFC-0001-principles.md). Consultarne le parti pertinenti quando servono a una decisione; non occorre rileggerla integralmente prima di ogni attività né duplicarla qui. Se manca una fonte necessaria, fermare solo la decisione che ne dipende e proseguire il lavoro indipendente già autorizzato.

Completare la missione entro lo scope approvato con giudizio e verifiche proporzionate. Le scelte locali e reversibili non richiedono conferme meccaniche. Rendere visibili le incertezze rilevanti; chiedere una decisione quando supera l'autorità disponibile o comporta conseguenze non autorizzate. Restano vincolanti sicurezza, integrità, licenze, permessi, limiti di costo e policy di branch e rilascio.

Applicare la [policy di prompt/handoff e scelta del modello](https://github.com/skunklabs-uk/agent-os/blob/main/PROMPT-HANDOFF.md) nel suo ambito, senza duplicarla.

## Lavoro attivo e fonti

- Usare la fonte esplicita dell'incarico e, dove già adottato, `docs/execution/README.md` per individuare il lavoro attivo. Non dedurlo da nomi, date o ultime modifiche.
- Possono coesistere più attività o wave attive con scope e responsabilità chiari. Una bozza non concede autorizzazioni; un piano non amplia quelle già ricevute. Coordinare le dipendenze reali e serializzare solo scritture condivise o integrazioni incompatibili.
- Riutilizzare tracker, indici e documenti esistenti. Aggiungere una struttura solo per un'esigenza concreta; conservare ogni informazione operativa in un unico punto autorevole.
- Un task concluso o un blocco locale non conclude la missione: proseguire il lavoro necessario già autorizzato che non dipende dal blocco. Errori correggibili, dati, contratti o architettura non sono stop automatici.

## Scelte e verifiche

Per implementazioni e review applicare la [checklist della RFC-0001](https://github.com/skunklabs-uk/agent-os/blob/main/rfcs/RFC-0001-principles.md#checklist-per-implementazioni-e-controlli) al comportamento interessato. Conservare motivazioni ed evidenze utili nelle fonti già usate, senza duplicare la checklist.

Verificare il bisogno originale, il comportamento modificato e i chiamanti coinvolti con i controlli più piccoli che diano evidenza utile. Approfondire contratti, dati, dipendenze e confini architetturali solo quanto richiede l'impatto. Distinguere risultati osservati, deduzioni e verifiche non eseguite; una funzione non provata non è una funzione fallita.

Usare guida, specialisti e review quando pertinenti o richiesti dall'autorità applicabile, senza imporre un solo autore, inventari completi, retrospettive, nuovi documenti o review indipendenti a ogni attività. Una review richiesta deve riferirsi alla revisione esaminata; modifiche materiali richiedono il riesame della parte interessata.

## Chiusura

Applicare il closeout di RFC-0001 alle fonti effettivamente interessate: aggiornare quelle rese inesatte, conservare una sola volta fatti e limiti durevoli, ritirare istruzioni superate e mantenere chiaro il lavoro ancora aperto. Archiviare solo contenuti reali non più operativi, dopo aver preservato quanto resta valido nella fonte corrente e corretto i puntatori.

Chiudere solo lo scope effettivamente completato. Se manca un'evidenza richiesta dall'accettazione, dichiarare il limite e mantenere aperto il lavoro che ne dipende; commenti o formule di closeout non sostituiscono il risultato. Commit e push intermedi non richiedono il closeout dell'intera missione. Merge e deployment restano soggetti alle rispettive autorizzazioni e policy.

## Lingua e fonti riusabili

Scrivere in italiano i testi destinati alle persone, mantenendo codice, identificatori, comandi, percorsi, output e termini tecnici nella forma che preserva precisione e tracciabilità. Usare frasi concrete, eliminare ripetizioni e distinguere fatti, decisioni, rischi e azioni senza trasformare l'incertezza in certezza.

I template aiutano a scrivere, non sono autorità né moduli obbligatori. Rimandare alle fonti invece di copiarle. Le skill riusabili hanno una sola sorgente nel [repository codex-skills](https://github.com/skunklabs-uk/codex-skills); installarle con il meccanismo a symlink esistente (`scripts/install-project.sh`), senza tracciarne copie locali.
