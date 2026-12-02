> Laravel Rust 0.1.4 · `laravel::slack` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/slack.rs#1)

[laravel](../index.md)

# Module slack 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/slack.rs#1)

Build Slack messages with Block Kit, and handle their buttons and menus.

Many teams watch Slack for deploys, payments, and alerts, so a notification can post there through the [`Slack`](../notification/struct.Slack.md "struct laravel::notification::Slack") channel. A [`Message`](struct.Message.md "struct laravel::slack::Message") holds blocks, such as [`Section`](struct.Section.md "struct laravel::slack::Section")s and [actions](struct.Message.md#method.actions "method laravel::slack::Message::actions"), and a button or menu can run an [`Action`](trait.Action.md "trait laravel::slack::Action") when someone uses it:

``` rust
use laravel::slack::{self, Button, Message, Section};

let message = Message::new("Invoice #42 was paid")
    .section(Section::new(slack::markdown!("{} paid *#42*.", slack::mention("U0123ABC"))).field("Amount", "$1,200"))
    .actions([
        Button::link("View invoice", "https://forge.test/invoices/42").primary(),
        Button::action("Refund", Refund { invoice: 42 }).danger().confirm("Refund $1,200?"),
    ]);
```

Every string that a message sends as markdown is escaped, so text from your users can’t mention a whole channel or add links. [`markdown!`](macro.markdown.md "macro laravel::slack::markdown"), [`mention`](fn.mention.md "fn laravel::slack::mention"), [`link`](fn.link.md "fn laravel::slack::link"), and [`date`](fn.date.md "fn laravel::slack::date") build the [`Markdown`](struct.Markdown.md "struct laravel::slack::Markdown") that’s sent as it is. The [Slack guide](../../manual/slack.md) covers setting up a Slack app, receiving [`interactions`](fn.interactions.md "fn laravel::slack::interactions"), posting to other workspaces, and testing.

<a id="macros"></a>

## Macros

[markdown](macro.markdown.md)  
Format Slack markdown like [`format!`](https://doc.rust-lang.org/nightly/alloc/macro.format.html "macro alloc::format"), escaping each argument unless it’s [`Markdown`](struct.Markdown.md "struct laravel::slack::Markdown").

<a id="structs"></a>

## Structs

[Block](struct.Block.md)  
One block of a [`Message`](struct.Message.md "struct laravel::slack::Message").

[Button](struct.Button.md)  
A button that opens a URL or runs an [`Action`](trait.Action.md "trait laravel::slack::Action") when someone clicks it.

[Confirm](struct.Confirm.md)  
The confirmation dialog that a [`Button`](struct.Button.md "struct laravel::slack::Button") shows before its click takes effect.

[ContextElement](struct.ContextElement.md)  
One element of a context block, either text or an [`Image`](struct.Image.md "struct laravel::slack::Image").

[ConversationsSelect](struct.ConversationsSelect.md)  
A menu of the workspace’s channels and conversations.

[Element](struct.Element.md)  
A button, menu, or image in an actions block or beside a section’s text.

[Image](struct.Image.md)  
An image, shown as a block of its own or beside the text of a section or context block.

[Installation](struct.Installation.md)  
The OAuth credentials and workspace details returned by [`install`](fn.install.md "fn laravel::slack::install") after a workspace adds your Slack app.

[Interaction](struct.Interaction.md)  
A use of a button or menu, with the person who used it and the message it was in.

[Markdown](struct.Markdown.md)  
Text in Slack’s markdown, `mrkdwn`, that Laravel sends as it is.

[Message](struct.Message.md)  
A Slack message, with its text and the [Block Kit](https://docs.slack.dev/block-kit) blocks that lay it out.

[Overflow](struct.Overflow.md)  
An overflow menu, which is a “⋯” button that opens a short list of options.

[Route](struct.Route.md)  
Where a notifiable receives Slack messages.

[Section](struct.Section.md)  
A section block, which shows markdown text and up to ten fields in two columns.

[Select](struct.Select.md)  
A menu of options, each of which dispatches an action of type `A` when someone picks it.

[UsersSelect](struct.UsersSelect.md)  
A menu of the workspace’s users.

[Webhook](struct.Webhook.md)  
An incoming webhook created during a Slack OAuth installation.

<a id="traits"></a>

## Traits

[Action](trait.Action.md)  
What a [button](struct.Button.md "struct laravel::slack::Button") or menu does when someone uses it.

[Elements](trait.Elements.md)  
The elements of a block.

[IntoMarkdown](trait.IntoMarkdown.md)  
A value that becomes Slack markdown.

<a id="functions"></a>

## Functions

[authorize_url](fn.authorize_url.md)  
Builds Slack’s OAuth consent URL for the requested bot scopes.

[date](fn.date.md)  
Show a date and time in each reader’s own time zone, such as “Oct 30th at 4:05 PM”.

[install](fn.install.md)  
Exchanges an OAuth authorization code from Slack’s consent screen for a workspace [`Installation`](struct.Installation.md "struct laravel::slack::Installation") via `oauth.v2.access`.

[interactions](fn.interactions.md)  
Handle Slack’s interaction requests.

[link](fn.link.md)  
Link to a URL with a label, as in `slack::link(url, "View invoice")`.

[mention](fn.mention.md)  
Mention a Slack user by their ID, as in `slack::mention("U0123ABC")`.

<a id="attributes"></a>

## Attribute Macros

[action](attr.action.md)  
Implement Slack’s [`Action`](trait.Action.md "trait laravel::slack::Action") for a serializable struct, from the impl that holds its async `handle` method.
