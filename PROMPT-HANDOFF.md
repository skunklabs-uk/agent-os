# Prompt, handoff e scelta del modello

**Stato: Active.**

## Prompt e handoff

Un incarico contiene il risultato richiesto, i confini e il contesto necessari al destinatario. Riusa i riferimenti accessibili; non imporre un front matter o metadati duplicati. Specifica repository, revisione o altre informazioni quando servono all'esecuzione.

Prima di una decisione sostanziale, spiega quale problema risolvi e perché preferisci la soluzione consigliata all’alternativa credibile più semplice, inclusa la possibilità di non intervenire. Se la proposta iniziale non aiuta a raggiungere l’obiettivo, dillo e motiva il dissenso. Illustra costi, rischi e reversibilità quando incidono sulla scelta e indica quali evidenze cambierebbero il consiglio.

Chiedi solo le decisioni riservate all’autorità competente. Per le scelte già delegate, procedi fino al risultato verificato senza chiedere conferme intermedie.

Esplicita dipendenze e assunzioni solo se cambiano una decisione o una prova. Distingui i criteri del risultato e l’evidenza sufficiente dall’eventuale accettazione espressa: se richiesta, indica chi può darla e a quale risultato si riferisce. Cambiare mezzo entro il mandato non equivale a modificare i criteri o l’obiettivo, decisione riservata all’autorità competente. Applica la [RFC-0001](rfcs/RFC-0001-principles.md) per autorizzazioni, costi e arresto.

La delega trasferisce l’esecuzione dell’incarico, non la responsabilità del risultato complessivo. Il coordinatore confronta la consegna con il mandato e provvede a integrare il risultato, correggerlo o motivarne l’esclusione. Se resta poco lavoro, può completarlo direttamente anziché avviare un nuovo incarico.

Un worker che ha finito, un Run completato o una PR integrata non dimostrano da soli che l’obiettivo sia raggiunto. Riconcilia lo stato della missione con il risultato verificato, senza ripetere verifiche già sufficienti.

## Ripresa del contesto

Per le missioni affidate agli agenti, mantieni nell’issue GitHub già autorevole un quadro sintetico e aggiornato, anche tramite riferimenti alle fonti esistenti: risultato atteso, perimetro autorizzato, responsabile (DRI), consegne e prossima azione utile. Se un impedimento cambia la prossima azione, indica cosa blocca e quale prova o decisione lo rimuove. Per un incarico circoscritto bastano i riferimenti e le condizioni già chiare: nessun formato, registro o passaggio di approvazione aggiuntivo.

Quando una decisione o una consegna supera le indicazioni precedenti, aggiorna il quadro corrente senza accumulare istruzioni concorrenti. Conserva storia e prove nei commenti, nelle PR e nelle fonti esistenti. Nel passaggio di consegne indica la decisione, la prova e ciò che resta da verificare. Per output estesi rimanda al punto preciso della fonte; se non è accessibile al destinatario, includi il solo estratto necessario e segnala il limite.

Alla ripresa verifica le variazioni rilevanti e riusa le evidenze ancora valide. Se il quadro corrente e le prove bastano, non ricostruire né ricollaudare l’intera missione. Se manca un vincolo o un riferimento affidabile, consulta la fonte autorevole prima di decidere. Evita aggiornamenti privi di valore operativo.

## Scelta del modello

Scegli un modello proporzionato a difficoltà, ambiguità, conseguenze e costo, rispettando la scelta dell'utente e i provider autorizzati. Delega quando il beneficio supera il costo del coordinamento.

Quando il client permette la selezione, usa il suo meccanismo nativo. Negli agenti OMP il campo `model` può indicare un alias configurato o un selettore esatto; verifica la configurazione effettiva senza presumere che gli alias coincidano tra profili. Un campo inserito in un normale prompt non seleziona da solo il modello, non attiva routing LiteLLM e non costituisce enforcement.

Se il client non permette la selezione o il modello richiesto non è disponibile, dichiara il limite. Non fingere una selezione avvenuta.
