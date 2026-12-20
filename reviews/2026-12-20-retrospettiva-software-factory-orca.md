# Retrospettiva della Software Factory in ambiente Orca

**Stato:** Archived · **Data:** 20 dicembre 2026 · **Sintesi pubblica**

Il problema più evidente era il passaggio dalla consegna di un risultato alla chiusura della missione. Il confronto tra le issue GitHub e le sessioni di Orca e OMP non ha mostrato una catena generalizzata di missioni bloccate l’una dall’altra. Ha mostrato invece che il Product Owner doveva spesso ricostruire lo stato del lavoro e sollecitare il passo successivo.

## Dove si perdeva il risultato

- **Consegna e decisione.** Tutti i ritorni remoti esaminati avevano una ricevuta corrispondente nella posta del coordinatore. La ricevuta non dimostrava che il risultato fosse stato integrato o che la descrizione della missione fosse aggiornata. In alcuni casi il riepilogo iniziale e le decisioni successive indicavano stati diversi.
- **Fine del Run e successo della prova.** Due esecuzioni risultavano entrambe `completed`. Nella prima, un controllo preliminare aveva fermato il lavoro prima di acquisire il mandato. Nella seconda, il risultato documentava la copertura richiesta. La differenza era leggibile nell’esito, non nello stato del Run.
- **Vincoli sul risultato e limiti del mezzo.** In un caso il coordinatore ha completato direttamente una verifica che il worker non poteva eseguire. In altri, la ricerca di una prova preventiva difficile da ottenere ha ritardato attività che potevano già proseguire. Un’autorizzazione mancante, invece, restava un limite effettivo per l’operazione interessata.

La rilevazione non dimostrava la ripresa automatica di un coordinatore fermo. Né un timeout né l’assenza di una sessione dall’elenco visibile provavano che il processo fosse terminato.

## Che cosa ha favorito la chiusura

Le missioni concluse avevano un risultato osservabile e un responsabile che confrontava le prove con il bisogno originario. Per esempio, nella [decisione sul controllo da mobile](https://github.com/skunklabs-uk/agent-os/issues/35#issuecomment-7760011622), il Product Owner ha riconosciuto che la capacità nativa disponibile soddisfaceva il bisogno. Non è stato necessario sviluppare una soluzione dedicata né dimostrare tutte le integrazioni ipotizzate.

La raccomandazione era di usare le responsabilità e gli strumenti già disponibili. Dopo la consegna, il coordinatore poteva integrare il risultato, indicare la sola prova ancora necessaria o proseguire il lavoro indipendente. Per la ripresa bastava rendere riconoscibili nella stessa issue l’esito, la decisione e l’eventuale impedimento. Non emergeva la necessità di un altro orchestratore, di un registro parallelo o di modifiche alla RFC.

## Fonti e limiti

La valutazione confronta l’obiettivo di ridurre gli interventi umani ripetitivi del [REQ-0001](../requirements/REQ-0001-software-factory.md) con i criteri di proporzionalità e chiusura della [RFC-0001](../rfcs/RFC-0001-principles.md) e le responsabilità della [SPEC-team-execution](../SPEC-team-execution.md). [Revisione di Agent OS esaminata](https://github.com/skunklabs-uk/agent-os/tree/179488ab8feeeb2e4bb30e66b904b5b52fac03d9).

Il [rapporto integrale del 20 dicembre 2026](https://github.com/skunklabs-uk/homelab/blob/37a557da56a6bd8342fa73c59ab5447d917b3844/doc/archive/2026-12-20-retrospettiva-software-factory-orca.md) è riservato a chi ha accesso al repository privato Homelab. Contiene le evidenze puntuali, i limiti di osservazione e le proposte di recupero. Questa sintesi non descrive lo stato corrente e non autorizza nuovi interventi. Per riprendere il lavoro fanno fede le issue GitHub dei progetti interessati.
