Provides methods for organization more complicated messages sending, inc. Messages Editing, Dynamic Messages (depending on update's content), enabling menus and other.


# Contents
* [Setup](#Setup)
    * [Download Package](#Download-Package)
    * [Download Locals](#Download-Locals)
    * [Integration](#Integration)
* [AdvancedDeliveryService](#AdvancedDeliveryService)
* [IBuildableContent](#IBuildableContent)
* [Messages](#Messages)
* [Menus](#Menus)
* [Buttons](#Buttons)
* [Features](#Features)
    * [Delivery Extensions](#Delivery-Extensions)
    * [Editing Messages](#Editing-Messages)

[ScrollUp]: #Contents


# Setup

## Download Package

```
dotnet add package SKitLs.Bots.Telegram.AdvancedMessages
```

## Download Locals

Get the required localization files from [the repository](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/locals) (`*.am.json`) and install them in the folder `/resources/locals`.

## Integration

See [Snippets](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/AdvancedMessages-Code-Snippets#Advanced-Delivery) to get information about integration.


# General Model

[Back to contents][ScrollUp]


# AdvancedDeliveryService

`AdvancedDeliveryService` is inherited from Core [`DeliveryService`](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Delivery-Service) and overrides some `SendMessageToChatAsync()` to make delivery more flexible.

At the moment it only extends basics with [Edit Extension](#Editing-Messages) support. _Further versions would support Photos, Videos, Documents and other object._

```C#
public override async Task<DeliveryResponse> SendMessageToChatAsync(long chatId, ITelegramMessage message, CancellationTokenSource? cts = null)
{
    cts ??= new();
    if (message is IEditWrapper edit)
        return await HandleEditAsync(chatId, edit, cts);
    else
        return await base.SendMessageToChatAsync(chatId, message, cts);
}
```

[Back to contents][ScrollUp]


# Messages

General message elements are `IOutputMessage` interface and `OutputMessage<TMessage>` abstract class. They implements [Core `IBuildableMessage`](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#IBuildableMessage) interface and can be handled properly by `IDeliveryService` interface.

OutputMessage series extends basic message class with [dynamic menu](#Menus) (presented with `IBuildableContent<IMessageMenu>`) and dynamic content generator (presented with `ContentBuilder<TMessage>? ContentBuilder`).

```C#
public delegate Task<TSender> ContentBuilder<TSender>(TSender sender, ICastedUpdate? update) where TSender : class;
```

Serves as an abstract base for specific messages, listed below.

## Text Messages

`OutputMessageText` presents an OutputMessage with preset text base, which could be manipulated by ContentBuilder.

`MultiblockMessage` presents a specific message with paragraphs. Paragraphs are built automatically. [Usage example](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/AdvancedMessages-Code-Snippets#Multiblock-Message).

## Localized Messages

Localized Messages extends [Core Localization facilities](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#localization), providing automatic localization. Implements [`Localized`](#Localized-Content) class and `IBuildableMessage` interface.

You can pass localization key and formatting parameters to the class and it will be translated to required language before sending. [Usage example](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/AdvancedMessages-Code-Snippets#Localized-Message).

[Back to contents][ScrollUp]


# IBuildableContent

`IBuildableContent<T>` interface provides additional functionality for handling dynamic content.

[Back to contents][ScrollUp]


# Menus

Module's menus are presented with `IMessageMenu` interface that serves as a wrapper for the [`IReplyMarkup`](https://core.telegram.org/bots/features#keyboards) raw interface. Implemented in 3 classes.

## MenuWrapper

Simple wrapper that should be used id you wanna pass raw `IReplyMarkup` to any of [supported messages](#Messages).

## ReplyBase

Base abstract class for [Reply Keyboard Markup](https://core.telegram.org/bots/api#replykeyboardmarkup). Can be customized according to API requirements. Holds a set of [Reply Buttons](#Reply-Buttons).

Implemented in 2 classes: `ReplyMenu` (just a reply menu) and `ReplyCleaner` ([deletes current menu](https://core.telegram.org/bots/api#replykeyboardremove)).

## InlineBase

Base abstract class for [Inline Keyboard Markup](https://core.telegram.org/bots/api#inlinekeyboardmarkup). Can be customized according to API requirements. Holds a set of [Inline Buttons](#Inline-Buttons).

Implemented in 1 class: `InlineMenu`.

[Back to contents][ScrollUp]


# Buttons

## Reply Buttons

## Inline Buttons

[Back to contents][ScrollUp]


# Features

[Back to contents][ScrollUp]


## Localized Content

[Back to Features](#Features)


## Delivery Extensions

[Back to Features](#Features)


## Editing Messages

[Back to Features](#Features)