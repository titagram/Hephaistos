> Laravel Rust 0.1.4 · `laravel::config::section` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/attr.section.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#57)

[laravel](../index.md)::[config](index.md)

# Attribute Macro section 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#57)

``` rust
#[section]
```

Marks a config file: a function whose return value replaces one of the framework’s sections, such as [`Cache`](cache/struct.Cache.md "struct laravel::config::cache::Cache").

The function takes either `&Env` or no arguments, and returns the section:

``` rust
use laravel::config::cache::{Cache, StoreConfig};
use laravel::config::{self, Env};

#[config::section]
fn cache(env: &Env) -> Cache {
    let mut cache = Cache::from_env(env);
    cache.add_store("memory", StoreConfig::Memory);

    cache
}
```

The application finds these functions in its `app` library crate, along with its [derived sections](derive.Section.md "derive laravel::config::Section"), so you don’t register them. You still need to declare the function’s module, because Rust doesn’t compile a module that nothing declares. The functions run after service providers apply their config defaults and before `with_config` callbacks. A package opts in to the same discovery with [`Config::discover`](struct.Config.md#method.discover "method laravel::config::Config::discover").

For a section that belongs to your application, derive [`Section`](derive.Section.md "derive laravel::config::Section") instead. A function that returns a type other than one of the framework’s sections doesn’t compile:

[ⓘ](attr.section.md)

``` rust
#[laravel::config::section]
fn services() -> String {
    String::new()
}
```
