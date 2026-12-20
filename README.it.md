[🇬🇧 English](README.md)

# Software Factory

**Stato:** Active. Traduzione italiana del [README inglese](README.md), che è la fonte autorevole. Mantenere questa traduzione allineata agli aggiornamenti della fonte. I documenti collegati conservano la lingua originale.

Questo repository definisce e valida un processo per lo sviluppo software assistito da AI.

L'obiettivo è ridurre il lavoro manuale ripetitivo, mantenere le decisioni nel repository e automatizzare progressivamente solo le attività sufficientemente mature, verificabili e realmente implementabili.

## Documenti attivi

- [`requirements/REQ-0001-software-factory.md`](requirements/REQ-0001-software-factory.md)  
  Requisito originario del progetto.

- [`rfcs/RFC-0001-principles.md`](rfcs/RFC-0001-principles.md)  
  Principi fondanti che governano il progetto.

- [`PROMPT-HANDOFF.md`](PROMPT-HANDOFF.md): indicazioni essenziali per handoff e scelta del modello.

## Roadmap strategica

La [roadmap della Software Factory](ROADMAP.md) raccoglie la direzione strategica trasversale e i riferimenti alle missioni proprietarie, senza duplicarne né autorizzarne l'esecuzione.

## Retrospettive

[Software Factory in ambiente Orca — 20 dicembre 2026](reviews/2026-12-20-retrospettiva-software-factory-orca.md):
perché la conclusione dei task non ha sempre portato alla chiusura delle missioni.
Analisi storica, non istruzioni operative.

## Controllo del team da mobile

Il Product Owner ha [chiuso la missione #35](https://github.com/skunklabs-uk/agent-os/issues/35#issuecomment-7760011622)
perché Orca Mobile soddisfa l’esigenza di controllare il team da mobile. La
[capability map](CAPABILITY-MAP-agent-team.md) distingue questo risultato
dall’accesso MCP e dal perimetro delle precedenti approvazioni dei moduli.

## Documenti in validazione

- [`software-factory.md`](software-factory.md)
  Workflow funzionale minimo della Software Factory.

- [`backlog/decision-review-process.md`](backlog/decision-review-process.md)  
  Ipotesi di processo di review da validare su ulteriori casi d'uso.

## Regole operative

Le istruzioni per lavorare nel repository sono definite in [`AGENTS.md`](AGENTS.md).

Il repository deve rimanere essenziale. Nuovi documenti, cartelle, workflow o automazioni devono essere introdotti solo quando rispondono a un'esigenza reale e non possono essere evitati o accorpati.

### Policy per prompt, handoff e scelta del modello

[`PROMPT-HANDOFF.md`](PROMPT-HANDOFF.md) è la policy autorevole per handoff utili e scelta proporzionata del modello; i prompt generati non richiedono front matter YAML. Codex può caricarla come `$CODEX_HOME/AGENTS.md` e OMP come `RULES.md` nella directory agent attiva, inclusi i profili nominati. Usare un checkout persistente e preservare le istruzioni esistenti. Lo scheletro di progetto rimanda alla policy ma non sincronizza i progetti esistenti.

Aggiornare il checkout persistente tramite il normale workflow revisionato del repository; non rimuoverlo né spostarlo mentre i percorsi delle istruzioni vi puntano. Verificare home e profilo effettivi di ciascun runtime e il caricamento in una nuova sessione dopo le modifiche. Le sessioni Codex precedenti vanno riaperte; OMP ricarica le regole in una nuova sessione o con `/new` o `/clear`. Per rimuovere l'installazione, ispezionare e rimuovere soltanto i link creati per essa, preservando le istruzioni preesistenti. Le istruzioni guidano il comportamento del modello; non lo impongono tecnicamente.

#### Evidenze di distribuzione e adozione corrente

I tre worker SSH legacy sono ritirati; il checkout condiviso e la procedura di ricostruzione dei link nelle loro home sono storici e non sono istruzioni per i workspace correnti. La procedura precedente e le osservazioni circoscritte restano nella [revisione registrata](https://github.com/skunklabs-uk/agent-os/blob/23e88ce70cd722112e28e9969c0a2ca81362e3ca/README.it.md#policy-per-prompt-handoff-e-scelta-del-modello) e nella [PR #70](https://github.com/skunklabs-uk/agent-os/pull/70).

Il rollout WSL resta aperto. Le traduzioni storiche del README discordano su distribuzione e caricamento Ubuntu; per Arch restano irrisolti persistenza e riferimenti alle sessioni. Le osservazioni circoscritte rimangono nelle [PR #74](https://github.com/skunklabs-uk/agent-os/pull/74), [PR #75](https://github.com/skunklabs-uk/agent-os/pull/75) e [PR #77](https://github.com/skunklabs-uk/agent-os/pull/77). Questo riordino documentale non risolve quelle discrepanze e non verifica i consumer correnti; quando serve adottare la policy, verificare l'installazione effettiva.

Per l'adozione ispezionare checkout persistente e link alle istruzioni del runtime effettivamente in uso, preservare le modifiche locali e aggiornare tramite il meccanismo di installazione esistente. Un merge non aggiorna checkout consumer o sessioni già avviate. Verificare la policy caricata dopo l'adozione; non ricostruire i worker rimossi né richiedere il vecchio front matter YAML dei prompt.

## Esecuzione e collegamento workspace ritirato

Il collegamento seriale ChatGPT → Codex e il protocollo `publish_paths`/RETURN sono ritirati ([ritiro del consumer](https://github.com/skunklabs-uk/homelab/issues/1505), [ritiro dei workspace SSH](https://github.com/skunklabs-uk/homelab/issues/2459)). Non usare quel protocollo per incarichi, pubblicazione o manutenzione schedulata. Per gli incarichi correnti agli agenti consultare la [roadmap strategica](ROADMAP.md) e seguire le istruzioni del progetto proprietario. Per la disponibilità dei workspace Homelab e le evidenze di adozione usare lo [stato corrente Homelab](https://github.com/skunklabs-uk/homelab/blob/main/doc/current-state.md).

Agent OS contiene documentazione e lo script di bootstrap [`scripts/init-project.sh`](scripts/init-project.sh), con i test in [`scripts/test-init-project.sh`](scripts/test-init-project.sh). Non contiene workflow GitHub Actions o un'applicazione HTTP. Le modifiche solo documentali richiedono review dei contenuti interessati, senza esecuzione del bootstrap, preview web o il protocollo RETURN ritirato. L'automazione operativa rimane nel progetto proprietario secondo il [perimetro di REQ-0001](requirements/REQ-0001-software-factory.md#ambito).

## Scheletro iniziale per nuovi repository

Lo scheletro iniziale dei progetti vive in `templates/project/`. Contiene le regole operative minime, l'indice documentale, il puntatore allo stato esecutivo e i template per issue, pull request e wave.

```text
agent-os
      │ scripts/init-project.sh
      ▼
nuovo progetto locale
      ├── crea directory (se necessaria)
      ├── git init
      ├── copia templates/project/
      └── progetto autonomo
                └── origin (facoltativo)
```

Il bootstrap crea un punto di partenza comune, non un collegamento permanente con Agent OS.

Le skill riusabili non fanno parte dello scheletro del progetto: la loro sorgente autorevole è il [repository codex-skills](https://github.com/skunklabs-uk/codex-skills). I progetti devono installarle tramite symlink con `scripts/install-project.sh` e non devono tracciarne copie locali.

Per creare un nuovo progetto locale a partire dallo scheletro:

```bash
./scripts/init-project.sh /percorso/progetto
./scripts/init-project.sh --no-prompt /percorso/progetto
./scripts/init-project.sh --remote git@github.com:utente/progetto.git /percorso/progetto
```

Per vedere cosa verrebbe creato senza modificare la destinazione:

```bash
./scripts/init-project.sh --dry-run /percorso/progetto
./scripts/init-project.sh --dry-run --remote git@github.com:utente/progetto.git /percorso/progetto
```

Lo script crea la directory quando manca, esegue `git init` se la destinazione non è già un repository Git autonomo e copia integralmente i file da `templates/project/`.

La destinazione viene accettata solo quando non esiste, è vuota, contiene soltanto `.git`, oppure è un progetto già inizializzato con gli stessi file dello scheletro. In caso di contenuti diversi o file aggiuntivi, lo script termina con `ERROR` prima di modificare la destinazione.

Il remote è facoltativo. Il default è nessun remote; in un terminale interattivo lo script può proporre di configurare `origin`. `--no-prompt` disabilita ogni domanda. `--remote` configura direttamente `origin` con l'URL indicato, senza creare il repository remoto e senza eseguire push. L'utente può configurare `origin` anche in seguito con i normali comandi Git.

Lo script non crea commit o branch, non esegue push e non modifica configurazioni Git globali. Eventuali remote già presenti in un repository Git vuoto restano invariati.

Dopo l'inizializzazione, i file copiati appartengono al nuovo repository. Le modifiche future a `templates/project/` valgono solo per nuove inizializzazioni e non sincronizzano automaticamente i progetti già creati.

## Riallineare un progetto esistente

Non usare `init-project.sh` per sovrascrivere un repository popolato. Quando il riallineamento è autorizzato, confrontare il template corrente con le istruzioni locali e le fonti applicabili; preservare i vincoli specifici del dominio e aggiornare solo le regole interessate. Il blocco di un'azione non ferma il lavoro indipendente autorizzato.
