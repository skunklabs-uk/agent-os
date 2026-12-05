# AGENTS.md

## Documentazione funzionale e tecnica

Per la documentazione funzionale o tecnica, consulta la guida condivisa [Diátaxis](https://github.com/skunklabs-uk/codex-skills/blob/main/AGENTS.global.md#functional-and-technical-documentation).

## Governo del lavoro

La [RFC-0001](rfcs/RFC-0001-principles.md) governa il repository. Usare la richiesta dell'utente e le fonti attive pertinenti; `Draft` e `Archived` non autorizzano da soli il lavoro corrente. La [policy prompt e handoff](PROMPT-HANDOFF.md) guida la delega e la scelta del modello.

Portare avanti autonomamente il risultato autorizzato. Scegliere mezzi e verifiche proporzionati; circoscrivere ogni blocco all'azione interessata e continuare il lavoro indipendente. Distinguere fatti, deduzioni e punti non verificati. Preservare autorizzazioni, sicurezza, dati, licenze e vincoli economici.

Per implementazioni e review applicare la [checklist della RFC-0001](rfcs/RFC-0001-principles.md#checklist-per-implementazioni-e-controlli) al comportamento interessato, senza duplicarne il testo.

Aggiornare le fonti rese inesatte e mantenere un solo riferimento autorevole per informazione. Alla consegna indicare modifiche, verifiche e limiti. Usare Conventional Commits per commit e titoli delle pull request.

I testi rivolti a persone sono in italiano; codice, identificatori, comandi, percorsi, output e termini tecnici restano nella forma più precisa. Scrivere in modo chiaro, senza duplicazioni o affermazioni non supportate.

## Scheletro iniziale dei progetti

- `templates/project/` è la fonte autorevole dello scheletro iniziale destinato ai nuovi repository.
- Lo scheletro deve rispettare `rfcs/RFC-0001-principles.md` e mantenere una sola fonte autorevole per ogni informazione operativa.
- I file copiati in un nuovo repository diventano fonti locali autonome di quel progetto; le modifiche future a `templates/project/` non si propagano automaticamente.
- Il template è autorevole solo come scheletro iniziale e non sostituisce le fonti `Active` del progetto che lo adotta.
- I file approvati nello scheletro non devono essere riscritti senza un requisito concreto e verificabile.
- `scripts/init-project.sh` è il meccanismo canonico per creare un nuovo progetto locale autonomo a partire dallo scheletro.

## Riferimento pubblico

- La versione pubblica di [RFC-0001 – Principi fondanti della Software Factory](https://github.com/skunklabs-uk/agent-os/blob/main/rfcs/RFC-0001-principles.md) corrisponde al file locale `rfcs/RFC-0001-principles.md`.
