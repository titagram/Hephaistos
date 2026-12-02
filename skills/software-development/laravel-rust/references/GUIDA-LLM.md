# Consultare Laravel Rust con un LLM

1. **Rileva la versione effettiva.** Usa `Cargo.lock` e verifica in `Cargo.toml` il nome o l’alias della dipendenza, le feature e la toolchain. Il pacchetto di questa raccolta si chiama `laravel-rust` e gli esempi importano `laravel`. Rustdoc copre il profilo `all-features`, mentre il progetto può abilitare un sottoinsieme.
2. **Individua il flusso dell’app.** Parti dal file delle route, dal comando console o dalla definizione del job. Apri le guide corrispondenti e usa `catalog.jsonl` per risalire dal nome completo a firme e macro.
3. **Controlla i confini.** Per una richiesta HTTP verifica input, autorizzazione, risposta ed errori. Per un aggiornamento dati verifica transazione e momento di dispatch. Per un job o workflow verifica driver, stato persistito, tentativi e condizioni di riesecuzione.
4. **Verifica nel progetto.** Se hai accesso al codice, compila e prova il percorso interessato con la versione e le feature effettive. Nel risultato cita la fonte versionata e indica quali comportamenti sono stati verificati nel progetto.

## Dal problema alla pagina

| Domanda | Prime pagine da aprire |
| --- | --- |
| Dove definire una rotta e come chiamare un handler? | [Routing](manual/routing.md), [Handler](manual/handlers.md), [`laravel::routing`](api/routing/index.md). |
| Come decodificare e validare un input HTTP? | [Requests](manual/requests.md), [Validation](manual/validation.md), [`laravel::validation`](api/validation/index.md). |
| Come autorizzare una risorsa o una pagina? | [Authentication](manual/authentication.md), [Authorization](manual/authorization.md), [Middleware](manual/middleware.md). |
| Come eseguire una query o cambiare lo schema? | [Database](manual/database.md), [Query Builder](manual/queries.md), [Migrations](manual/migrations.md), [`laravel::db`](api/db/index.md). |
| Come caricare relazioni ed evitare query ripetute? | [Models](manual/models.md), [Relationships](manual/model-relationships.md), [`laravel::model`](api/model/index.md). |
| Dove va un lavoro asincrono? | [Concurrency and Tasks](manual/tasks.md), [Queues](manual/queues.md), [Workflows](manual/workflows.md), [Scheduling](manual/scheduling.md). |
| Come passare dati al frontend? | [Inertia](manual/inertia.md), [Views](manual/views.md), [Templates](manual/templates.md). |
| Come testare una richiesta o un job? | [Testing](manual/testing.md), [Factories](manual/factories.md), [`laravel::testing`](api/testing/index.md). |
| Come predisporre build, server, worker e scheduler? | [Deployment](manual/deployment.md), [Configuration](manual/configuration.md), [Console](manual/console.md), [Tracing](manual/tracing.md). |

## Controlli che dipendono dal contesto

- **Form e API.** Apri le sezioni sugli errori di validazione e sulle risposte per verificare il contratto con il client, inclusi portata di `#[validate(...)]`, estrazione di `Valid<T>` e autorizzazione dichiarata nell’input. [Validation](manual/validation.md) · [Responses](manual/responses.md)
- **Modelli e transazioni.** Controlla se l’esempio usa macro dei modelli, query builder o SQL. Leggi la sezione sulle transazioni prima di abbinare modifiche al database e pubblicazione di un job o evento. [Models](manual/models.md) · [Database](manual/database.md) · [Queues](manual/queues.md) · [Events](manual/events.md)
- **Job e workflow.** Cerca i requisiti del worker, il punto in cui viene registrato il lavoro, le regole del blocco `handle` e la semantica degli step se il processo deve riprendere dopo un’interruzione. [Queues](manual/queues.md) · [Workflows](manual/workflows.md) · [`laravel::workflow`](api/workflow/index.md)
- **Simboli riesportati.** Controlla il percorso nella pagina del modulo e le feature prima di importare da `laravel::prelude`. Segui il link a Rustdoc per firme e tipi dichiarati nelle dipendenze. [Prelude](manual/prelude.md) · [`laravel::prelude`](api/prelude/index.md)
