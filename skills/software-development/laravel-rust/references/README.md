# Laravel Rust 0.1.4

Documentazione locale per persone e LLM. Le 67 guide del sito ufficiale sono presenti nel pacchetto pubblicato `laravel-rust` **0.1.4**. Il manuale e Rustdoc sono in inglese. La guida di consultazione è in italiano.

| Obiettivo | Dove cercare |
| --- | --- |
| Dare a un LLM il punto di partenza | [llms.txt](llms.txt) |
| Individuare le pagine per una modifica o una diagnosi | [Guida di consultazione](GUIDA-LLM.md) |
| Seguire una procedura e leggere gli esempi ufficiali | [Manuale](manual/INDEX.md) |
| Verificare firme, tipi, macro, metodi e import | [Riferimento API](api/README.md) |
| Indicizzare pagine ed eseguire ricerche per simbolo | [Catalogo JSONL](catalog.jsonl) |
| Verificare versione, fonti, provenienza e riutilizzo | [Manifesto](sources.json), [licenza MIT](LICENSE.md) |

## Ricerca locale

```bash
rg --files api | rg '/(struct\.Router|attr\.input|trait\.Queueable)\.md$'
rg -n 'routes\(|route!|redirect!' manual/routing.md
rg -n 'after_commit|transaction' manual/queues.md manual/workflows.md
rg -n '"symbol": "laravel::routing::Router"' catalog.jsonl
```

Per un sistema RAG, usa `path` per recuperare la pagina, `kind` e `section` come metadati, `symbol` per le API e `source` per la citazione. Dividi i documenti lunghi per titolo, conservando il percorso dei titoli e i blocchi di codice completi. Il `source` delle guide punta alla copia nella crate pubblicata. Nell’API `source` punta a Rustdoc e `code_source` alla definizione Rust quando il file di origine si identifica nel pacchetto pubblicato.

La documentazione Rustdoc locale mostra il profilo `all-features`. Verifica sempre le feature del progetto. Le pagine locali coprono i simboli del framework pubblicati sotto `laravel`. I tipi delle dipendenze esterne e le implementazioni automatiche o blanket si consultano tramite i collegamenti a Rustdoc. Gli esempi sono nei capitoli del manuale e nelle pagine API.

Fonti ufficiali. [Manuale](https://laravel.com/rust/docs) · [Crate 0.1.4](https://crates.io/crates/laravel-rust/0.1.4) · [Rustdoc 0.1.4](https://docs.rs/laravel-rust/0.1.4/laravel/) · [Framework](https://github.com/laravel/rust-framework) · [Starter](https://github.com/laravel/rust)
