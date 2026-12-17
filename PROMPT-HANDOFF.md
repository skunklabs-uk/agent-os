# Prompt, handoff e scelta del modello

**Stato: Active.**

## Prompt e handoff

Un incarico contiene il risultato richiesto, i confini e il contesto necessari al destinatario. Riusa i riferimenti accessibili; non imporre un front matter o metadati duplicati. Specifica repository, revisione o altre informazioni quando servono all'esecuzione.

Prima di una decisione sostanziale, spiega quale problema risolvi e perché preferisci la soluzione consigliata all’alternativa credibile più semplice, inclusa la possibilità di non intervenire. Se la proposta iniziale non aiuta a raggiungere l’obiettivo, dillo e motiva il dissenso. Illustra costi, rischi e reversibilità quando incidono sulla scelta e indica quali evidenze cambierebbero il consiglio.

Chiedi solo le decisioni riservate all’autorità competente. Per le scelte già delegate, procedi fino al risultato verificato senza chiedere conferme intermedie.

Per le missioni affidate agli agenti, rendi riconoscibili nell’issue GitHub già autorevole o nelle fonti che essa collega l’esito osservabile, il perimetro autorizzato e il DRI. Esplicita dipendenze e assunzioni solo se cambiano una decisione o una prova. Distingui i criteri del risultato e l’evidenza sufficiente dall’eventuale accettazione espressa: se richiesta, indica chi può darla e a quale risultato si riferisce. Se un impedimento cambia la prossima azione, registra cosa resta bloccato e quale prova o decisione lo sblocca; distingui il cambio di mezzo entro il mandato da una modifica dei criteri o dell’obiettivo riservata all’autorità competente. Applica la [RFC-0001](rfcs/RFC-0001-principles.md) per autorizzazioni, costi e arresto. Per un incarico circoscritto bastano i riferimenti e le condizioni già chiare: nessun formato o gate aggiuntivo.

## Ripresa del contesto

Nel passaggio di consegne indica la decisione presa, la prova utile e ciò che resta da verificare. Per output estesi rimanda al punto preciso della fonte accessibile, ad esempio un commento, un intervallo di righe a una revisione o lo step di un run. Se il destinatario non può accedervi, includi il solo estratto necessario e segnala eventuali limiti.

Alla ripresa verifica cosa è cambiato rispetto alla revisione o allo stato osservato. Riusa le evidenze ancora valide e recupera le parti mancanti o modificate. Se la sintesi ha perso un vincolo o manca un riferimento affidabile, consulta la fonte autorevole prima di decidere.

## Scelta del modello

Scegli un modello proporzionato a difficoltà, ambiguità, conseguenze e costo, rispettando la scelta dell'utente e i provider autorizzati. Delega quando il beneficio supera l'overhead; il coordinatore resta responsabile del risultato.

Quando il client permette la selezione, usa il suo meccanismo nativo. Negli agenti OMP il campo `model` può indicare un alias configurato o un selettore esatto; verifica la configurazione effettiva senza presumere che gli alias coincidano tra profili. Un campo inserito in un normale prompt non seleziona da solo il modello, non attiva routing LiteLLM e non costituisce enforcement.

Se il client non permette la selezione o il modello richiesto non è disponibile, dichiara il limite. Non fingere una selezione avvenuta.
