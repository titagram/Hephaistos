# Laravel Rust — esempi per la review SOLID

Usa questi scenari per scegliere una struttura, non come specifica di funzionalità già presenti nel progetto. Per macro, feature e firme, parti dalla skill documentale `laravel-rust` e verifica che le fonti corrispondano alla versione risolta dal progetto.

## Un nuovo endpoint CRUD

- Usa un handler di risorsa con input tipizzato, policy e accesso diretto al model se l'operazione consiste in un'unica azione di persistenza. Non aggiungere `CrudRepository<T>`, `BaseService` o un wrapper solo per inoltrare una chiamata.
- Prova soltanto i contratti pertinenti: autenticazione/autorizzazione (codice o redirect previsto), errore di validazione sul campo atteso, risposta di successo e stato persistito. Per un rifiuto, verifica anche l'assenza di scritture o dispatch se il confine lo richiede.
- Se compare un'operazione distinta (es. pubblicazione) con regole condivise tra web e job, usa un handler di sottorisorsa e una funzione/azione coesa per la transizione. Prova unitariamente le transizioni valide e respinte; prova via HTTP la policy e la traduzione degli errori.

## Una policy con alternative finite o un nuovo adapter

- Per stati ammessi dal dominio, modella un `enum` e fai verificare al compilatore i rami mancanti. Non imitare una gerarchia di classi e non distribuire `match` identici tra gli handler.
- Introduci un contratto di capacità solo se serve davvero (es. due implementazioni di consegna richieste o una codifica dei fallimenti da preservare). Passa il minimo necessario al consumatore; usa generics quando la scelta è statica e il bound è leggibile, dispatch dinamico solo se la scelta è a runtime e il trait è `dyn`-compatible. Verifica la compatibilità soprattutto con metodi `async`; non promettere che `dyn Trait` funzioni per ogni trait async.
- Prova identiche aspettative per adapter e fake dove le garanzie coincidono: successo, fallimento classificato e duplicati se il contratto è idempotente. Il fake non dimostra l'atomicità o la semantica di consegna dell'adapter reale. Per l'ordinamento tra persistenza e dispatch, includi rollback e retry nel test del confine pertinente.

## Una modifica Inertia

- Mantieni policy e invarianti autorevoli sul server. Tieni il payload della pagina limitato alle props effettivamente necessarie; non esporre per comodità l'intero model o dati non autorizzati. Non replicare una policy Rust come decisione autorevole in React.
- Prova componente Inertia e props rilevanti dal test HTTP; se cambia la forma del payload, riallinea i tipi TypeScript e lancia i controlli frontend. Se l'azione è negata, verifica la risposta del server anche quando il controllo non è visibile nella UI.
