> Laravel Rust 0.1.4 · `laravel::config::cors` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cors/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#12)

[laravel](../../index.md)::[config](../index.md)

# Module cors 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#12)

The `cors` configuration section. The section reads no environment variables, so change it in a config file.

<a id="structs"></a>

## Structs

[Cors](struct.Cors.md)  
Cross-origin resource sharing (CORS), which controls the other origins whose browser code may call the application.

[OriginPattern](struct.OriginPattern.md)  
A regular expression that matches origins allowed to call the application, such as `OriginPattern::new(r"https://(.+\.)?example\.com")`.

<a id="enums"></a>

## Enums

[Allowed](enum.Allowed.md)  
The values a CORS setting allows: any value, or only the given values.
