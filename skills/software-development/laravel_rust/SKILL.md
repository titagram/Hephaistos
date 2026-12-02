---
name: laravel_rust
description: "Use for Laravel Rust projects. Apply Rust-native SOLID."
version: 1.1.0
author: Hades Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [rust, laravel-rust, solid, testing]
    related_skills: [laravel-rust, test-driven-development]
---

# Laravel Rust — workflow di sviluppo SOLID

Usa questa skill per progettare, implementare, correggere e revisionare modifiche in qualunque progetto che usa la crate Rust `laravel-rust`, non Laravel PHP. Segui le convenzioni e le istruzioni locali del progetto; applica le regole Inertia solo se il progetto la usa. SOLID qui significa responsabilità coese e contratti verificabili, non gerarchie OOP né un trait per ogni struct. La skill distinta `laravel-rust` (con trattino) contiene i riferimenti del framework.

## Prima di modificare

1. Leggi `AGENTS.md` o le istruzioni equivalenti, se presenti, poi il codice vicino e i test esistenti. Individua il membro del workspace interessato, il comportamento osservabile, il modulo che lo possiede e i confini coinvolti: HTTP, dominio, persistenza o effetti esterni, incluso l'eventuale contratto Inertia.
2. Carica `skill_view(name="laravel-rust")`. Apri il manuale con `skill_view(name="laravel-rust", file_path="references/manual/INDEX.md")` e risolvi le firme in `references/api/README.md` o nella pagina Rustdoc del simbolo via la stessa skill. Confronta la versione dichiarata dal bundle con `Cargo.lock`, le feature effettive e l'alias/import del progetto. Se le versioni divergono, usa le guide della crate installata e Rustdoc della versione risolta; se il progetto contiene `writing-laravel-rust-apps`, segui la sua procedura per trovare le guide. Se non riesci a verificare una API, dichiaralo: non dedurla da Laravel PHP o da un'altra crate.
3. Per modifiche di comportamento, stabilisci il test più piccolo che osservi il contratto. Parti da un test fallito per il motivo atteso; per refactoring senza cambi di comportamento, esegui prima i test esistenti e aggiungi un test di caratterizzazione solo se manca copertura utile.

## Regole SOLID da applicare a ogni cambio

| Principio | Regola per Rust e Laravel Rust | Domanda per la review |
| --- | --- | --- |
| **S — Responsabilità singola (SRP)** | Mantieni gli handler orientati alle risorse: ricevono input tipizzato, applicano l'autorizzazione, invocano l'operazione e traducono il risultato in HTTP/Inertia. Una query CRUD lineare può restare diretta sul model. Estrai una funzione o un'azione quando la regola di dominio è riusata, va testata in isolamento o coordina più passi; non estrarre solo per ridurre le righe. Lascia policy e factory con il model secondo le convenzioni esistenti. | Le regole di business hanno un proprietario o sono duplicate tra handler, job e frontend? |
| **O — Aperto/chiuso (OCP)** | Per varianti chiuse usa `enum` e `match` esaustivo, senza wildcard che nascondano nuovi casi. Per una variabilità già richiesta scegli la composizione più semplice: funzione o closure per un'operazione, trait per un vero contratto tra implementazioni. Non aggiungere plugin, registry o punti di estensione ipotetici. | Una nuova variante richiede solo i cambi previsti nel punto di variazione, senza inseguire condizioni duplicate? |
| **L — Sostituibilità (LSP)** | Un'implementazione alternativa o fake rispetta le stesse precondizioni, risultati, errori significativi e garanzie dichiarate (per esempio idempotenza od ordine, se richiesti). Non sostituire effetti richiesti con un successo fittizio né usare `panic!` come metodo non supportato. Quando esistono più implementazioni, esercita lo stesso contratto con test condivisi dove applicabile; verifica le garanzie infrastrutturali con l'adapter reale in test isolati. | Cambiare implementazione altera qualcosa che il chiamante aveva diritto di aspettarsi? |
| **I — Segregazione delle interfacce (ISP)** | Definisci capacità minime dal lato del consumatore; separa ad esempio lettura e scrittura soltanto quando i consumatori ne usano davvero sottoinsiemi diversi. Preferisci visibilità privata, `pub(crate)` dove basta, e bound stretti. Evita trait omnibus, metodi fittizi e requisiti `Clone`/`Send`/`Sync` senza un chiamante che li motivi. | Al chiamante servono tutte le operazioni, i tipi e i bound che gli stiamo imponendo? |
| **D — Inversione delle dipendenze (DIP)** | Rendi espliciti ai confini non banali I/O, tempo e client esterni: passa dati, tipi concreti, funzioni o piccole interfacce in base al bisogno. Il dominio riusabile non risolve servizi via container né conosce request, Inertia o adapter SQL. Costruisci/adatta le dipendenze nei punti d'ingresso o nel bootstrap effettivo del progetto, usando il container solo dove aiuta a collegare i componenti. Non mettere un repository davanti al model solo per testare una query. | Si può esercitare la decisione di dominio senza bootstrap HTTP, credenziali o servizi reali? |

## Guardrail Rust e framework

- Codifica invarianti con enum, newtype e costruttori verificabili quando eliminano stati invalidi; usa `Option` per assenze attese e `Result` per errori. Propaga o traduci gli errori al confine appropriato; niente `unwrap()`/`expect()` su input, dati o I/O fallibili nei percorsi di produzione.
- Preferisci prestiti quando il valore non deve essere posseduto. Usa `Clone`, stato condiviso e `'static` quando richiesti dal contratto, non per aggirare il borrow checker. Evita di trattenere lock attraverso `.await`; chiarisci il perimetro di transazioni e I/O quando l'ordine produce effetti osservabili.
- Verifica l'autorizzazione lato server, anche se la UI nasconde il comando. Per scritture correlate separa l'atomicità DB dagli effetti esterni: valida sul manuale quando il framework consente il dispatch rispetto al commit e verifica rollback/retry quando applicabili. Non fare dipendere la validità dei dati dal successo di una chiamata esterna implicita nella transazione.
- Non creare una cartella, trait o layer se una funzione nel modulo proprietario risolve il problema. Gli esempi di [decisioni e verifiche](references/review-examples.md) servono a scegliere il confine più piccolo che protegge il contratto.

## Gate prima di chiudere il lavoro

1. **Rileggi il diff con S/O/L/I/D.** Per ogni violazione introdotta, correggi o dichiara il compromesso concreto e il rischio residuo. Un principio non toccato può essere non applicabile; niente check verdi per inerzia. Non allargare il diff per sistemare debito preesistente non pertinente.
2. **Prova il comportamento.** Usa test Rust puri per invarianti e decisioni; usa `#[laravel::test]` per i confini HTTP, policy, persistenza e forma della risposta. Copri successo, rifiuto e gli effetti pertinenti; usa il DB di test isolato e i fake documentati per gli effetti esterni. Per job o listener, testa direttamente il comportamento e l'idempotenza quando sono previsti retry, non gli internals del framework.
3. **Esegui i controlli del progetto.** Segui le istruzioni locali per package, target e feature. Per un'app con lockfile, la base Rust è `cargo fmt --check`, `cargo clippy --locked --all-targets` e `cargo test --locked` (test mirato durante il ciclo, suite pertinente prima della chiusura). Prima dei test che scrivono dati, verifica le impostazioni del test harness e l'isolamento di DB e servizi: alcuni setup ricadono su `.env` se manca `.env.testing`. Non avviare test che scrivono su DB o servizi condivisi o di produzione. Per cambi al frontend o al contratto Inertia, scopri ed esegui gli script effettivi di typecheck, lint e, se coinvolti asset o pipeline, build. Per soli documenti, verifica caricamento e riferimenti invece di eseguire le suite applicative.
4. **Riporta evidenza.** Indica controlli eseguiti ed esito, verifiche mancanti e motivo, oltre a eventuali compromessi SOLID. Non descrivere come verificato ciò che è stato solo ispezionato. Questa skill non autorizza deploy, migrazioni su ambienti condivisi, cambi di segreti o upgrade di dipendenze fuori dal task.
