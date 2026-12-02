> Laravel Rust 0.1.4 · `laravel::view::vite` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/fn.vite.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#588)

[laravel](../index.md)::[view](index.md)

# Function vite 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#588)

``` rust
pub fn vite<I, S>(entries: I) -> Htmlwhere
    I: IntoIterator<Item = S>,
    S: AsRef<str>,
```

Returns the `<script>` and `<link>` tags for Vite entry points, such as `vite(["resources/js/app.ts"])`. In templates, the helper is `vite(..)`.

The tags load assets from the dev server while `npm run dev` is running, and otherwise from the manifest that `npm run build` writes. Every tag carries any nonce set with [`use_csp_nonce`](fn.use_csp_nonce.md "fn laravel::view::use_csp_nonce") and any Subresource Integrity hash recorded in the build manifest.

While the dev server runs in debug mode, the page also reloads once the application restarts with new code. Before reloading, it dispatches a cancelable `laravel:restarted` event on the `document`, so a page can refresh its data its own way instead.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
