> Laravel Rust 0.1.4 · `laravel::routing` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/routing.rs#1)

[laravel](../index.md)

# Module routing 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/routing.rs#1)

Every request your application answers starts with a route that maps its method and URI to a handler.

Route files receive a [`Router`](../prelude/struct.Router.md "struct laravel::routing::Router"), which registers routes, groups, and resources. Handlers read typed route parameters with [`Params`](../prelude/struct.Params.md "struct laravel::routing::Params"), and load models from them with [`RouteModel`](trait.RouteModel.md "trait laravel::routing::RouteModel") and [`Bound`](struct.Bound.md "struct laravel::routing::Bound"). To generate a URL to a route from its handler, use the [`url`](../url/index.md "mod laravel::url") module. To learn more, check out the [routing guide](../../manual/routing.md).

``` rust
use laravel::routing::{Params, Router};

async fn show(Params(id): Params<u64>) -> String {
    format!("User {id}")
}

pub fn routes(route: &mut Router) {
    route.get("/users/{user}", show);
}
```

<a id="macros"></a>

## Macros

[resource](macro.resource.md)  
Register a module of handlers as a resource, such as `resource!(photos)`.

<a id="structs"></a>

## Structs

[Bound](struct.Bound.md)  
A handler argument that holds the record named by the route’s [`RouteModel::PARAMETER`](trait.RouteModel.md#associatedconstant.PARAMETER "associated constant laravel::routing::RouteModel::PARAMETER"). It dereferences to the record.

[CurrentRoute](struct.CurrentRoute.md)  
The route that matched the current request. Middleware and handlers read it with [`Request::current_route`](../http/struct.Request.md#method.current_route "method laravel::http::Request::current_route").

[Params](struct.Params.md)  
A handler argument that parses the route’s domain and path parameters into `T`.

[Resource](struct.Resource.md)  
A resource’s handlers, one for each action it handles, for [`Router::resource`](../prelude/struct.Router.md#method.resource "method laravel::prelude::Router::resource").

[ResourceRoutes](struct.ResourceRoutes.md)  
A resource’s routes. [`Router::resource`](../prelude/struct.Router.md#method.resource "method laravel::prelude::Router::resource") and [`resource!`](macro.resource.md "macro laravel::routing::resource") return them so you can configure them further.

[Route](struct.Route.md)  
A registered route. The [`Router`](../prelude/struct.Router.md "struct laravel::routing::Router") methods that register a route return it, so you can chain route-specific settings onto it.

[RouteGroup](struct.RouteGroup.md)  
A group of routes being configured, from [`Router::prefix`](../prelude/struct.Router.md#method.prefix "method laravel::prelude::Router::prefix") and the other group methods. You finish the group with [`RouteGroup::group`](struct.RouteGroup.md#method.group "method laravel::routing::RouteGroup::group").

[RouteInfo](struct.RouteInfo.md)  
A route as `route:list` shows it, from a [`RouteTable`](struct.RouteTable.md "struct laravel::routing::RouteTable").

[RouteTable](struct.RouteTable.md)  
The application’s routes, including fallbacks, from [`Application::routes`](../foundation/struct.Application.md#method.routes).

[Router](struct.Router.md)  
Registers routes. Each route file is a function that receives a `Router`:

[Routing](struct.Routing.md)  
The application’s route files, which [`ApplicationBuilder::with_routing`](../foundation/struct.ApplicationBuilder.md#method.with_routing) passes to its closure.

<a id="enums"></a>

## Enums

[Action](enum.Action.md)  
One of a resource’s conventional actions. The table lists each action’s method and URI, both for a resource such as `photos` and for a [single](struct.ResourceRoutes.md#method.single "method laravel::routing::ResourceRoutes::single") resource such as `profile`.

<a id="traits"></a>

## Traits

[Actions](trait.Actions.md)  
One action or several actions, for the [`ResourceRoutes`](struct.ResourceRoutes.md "struct laravel::routing::ResourceRoutes") methods that take actions, such as `Action::Show` or `[Action::Show, Action::Update]`.

[Handler](trait.Handler.md)  
A function or closure that can handle requests: an async function whose arguments are extractors, such as `Inject<T>`, `Params<T>`, or `Session`, and which returns a response.

[RouteHandler](trait.RouteHandler.md)  
A function that identifies the routes it handles, such as `users::show`, so you can link to those routes with [`url::route`](../url/fn.route.md "fn laravel::url::route").

[RouteModel](trait.RouteModel.md)  
A record that a route parameter names, such as the post in `/posts/{post}`.

<a id="attributes"></a>

## Attribute Macros

[debug_handler](attr.debug_handler.md)  
Check a handler’s arguments, return type, and future one at a time. When a function can’t handle requests, the compiler then points at the part that’s wrong.
