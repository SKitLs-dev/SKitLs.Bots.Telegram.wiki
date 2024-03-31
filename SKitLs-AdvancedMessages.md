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

OutputMessage series extends basic message class with [dynamic menu](#Menus) (presented with [`IBuildableContent<IMessageMenu>`](#IBuildableContent)) and dynamic content generator (presented with `ContentBuilder<TMessage>? ContentBuilder`).

```C#
public delegate Task<TSender> ContentBuilder<TSender>(TSender sender, ICastedUpdate? update) where TSender : class;
```

Serves as an abstract base for specific messages, listed below.

## Text Messages

`OutputMessageText` presents an OutputMessage with preset text base, which could be manipulated by ContentBuilder.

`MultiblockMessage` _(kinda Obsolete)_ presents a specific message with paragraphs. Paragraphs are built automatically.

```C#
var multiblock = new MultiblockMessage();
multiblock.Header = "Header";
multiblock.AddBlock("Block 1.");
multiblock.AddBlock("Block 2.");
multiblock.Footer = "Footer";
```

Results in:

![MultiblockMessage Example](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/assets/133913792/db846a84-79d8-4e81-a5c5-9fd23ba196e9)

## Localized Messages

Localized Messages extends [Core Localization facilities](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#localization), providing automatic localization. Implements [`Localized`](#Localized-Content) class and `IBuildableMessage` interface.

You can pass localization key and formatting parameters to the class and it will be translated to required language before sending. [Usage example](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/AdvancedMessages-Code-Snippets#Localized-Message).

```C#
public class LocalizedTextMessage : Localized<OutputMessageText, TelegramTextMessage, ITelegramMessage>, IBuildableMessage
```

[Back to contents][ScrollUp]


# IBuildableContent

`IBuildableContent<T>` interface provides additional functionality for handling dynamic content.

Declares `Task<T> BuildContentAsync(ICastedUpdate? update)` method.

[Back to contents][ScrollUp]


# Menus

Module's menus are presented with `IMessageMenu` interface that serves as a wrapper for telegram [keyboards](https://core.telegram.org/bots/features#keyboards) ([`IReplyMarkup`](https://telegrambots.github.io/book/2/reply-markup.html) raw interface). Implemented in 3 classes.

## MenuWrapper

Simple wrapper that should be used if you wanna pass raw [`IReplyMarkup`](https://telegrambots.github.io/book/2/reply-markup.html) to any of [supported messages](#Messages).

## ReplyBase

Base abstract class for [Reply Keyboard Markup](https://core.telegram.org/bots/api#replykeyboardmarkup). Can be customized according to API requirements. Holds a set of [Reply Buttons](#Reply-Buttons).

Implemented in 2 classes: `ReplyMenu` (just a reply menu) and `ReplyCleaner` ([deletes current menu](https://core.telegram.org/bots/api#replykeyboardremove)).

## InlineBase

Base abstract class for [Inline Keyboard Markup](https://core.telegram.org/bots/api#inlinekeyboardmarkup). Can be customized according to API requirements. Holds a set of [Inline Buttons](#Inline-Buttons).

Implemented in 1 class: `InlineMenu`.

Inline Menu class supports several shortcuts for [Callbacks](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Bot-Actions) integration (inc. [ArgedCallbacks](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-ArgedInteractions#Arged-Actions)). `Add(...)` method overloads.

```C#
// Basic one
public void Add(IBuildableContent<IInlineButton> button) { }

// Overloads
public void Add(IInlineButton button) => Add(new SelfBuild<IInlineButton>(button));

public void Add(DefaultCallback callback...) { }

public void Add<T>(BotArgedCallback<T> callback, T data...) { }

public void Add(string actionLabel, IBotAction<SignedCallbackUpdate> callback...) { }

public void Add<T>(string customLabel, IArgedAction<T, SignedCallbackUpdate> callback, T data...) { }

public void Add(LabeledData data...) { }

public void Add(string label, string data...) { }
```

[Back to contents][ScrollUp]


# Buttons

## Reply Buttons

Based on `IReplyButton` interface. Implemented in `ReplyButton` class. Extensions could be found [here](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bot.Telegram.Fancy/Buttons/Reply).

Supports localization via [`Localize` static class](#Localized-Content).

## Inline Buttons

Based on `IInlineButton` interface. Implemented in `InlineButton` class. Extended by [UrlButton](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bot.Telegram.Fancy/Buttons/Inline).

Supports localization via [`Localize` static class](#Localize-Shortcuts).

[Back to contents][ScrollUp]


# Features

* [Localized Content](#Localized-Content)
    * [Localize Shortcuts](#Localize-Shortcuts)
* [Delivery Extensions](#Delivery-Extensions)
* [Editing Messages](#Editing-Messages)

[Back to contents][ScrollUp]


## Localized Content

Generic `Localized<TContent, TBuildTemp, TBuildResult>` class is defined to dynamically localize message's content.

| Type        | Member               | Description
| :---------: | -------------------- | ---------------
| `TContent`  | Value                | Represents the value of the buildable content object.
| `string`    | LocalizePropertyName | Represents the name of the property that should be localized.
| `string?[]` | FormatArgsList       | Represents the list of format arguments used for formatting the localized text.

`Localized` is a wrapper for an [IBuildableContent](#IBuildableContent) object. During building this class would raise its content's `Task<TBuildTemp> BuildContentAsync()` method and override LocalizePropertyName property.

```C#
        public async Task<TBuildResult> BuildContentAsync(ICastedUpdate? update)
        {
            var result = await Value.BuildContentAsync(update);
            var localizedProperty = typeof(TBuildTemp).GetProperty(LocalizePropertyName);
            var propValue = localizedProperty?.GetValue(result)?.ToString();
            if (update is not null && localizedProperty is not null && propValue is not null)
            {
                var localized = update.Owner.ResolveBotString(propValue, FormatArgsList) ?? propValue;
                localizedProperty.SetValue(result, localized);
            }
            return result;
        }
```

### Localize Shortcuts

`Localize` static class provides some shortcuts for `Localized<TContent, TBuildTemp, TBuildResult>` content. At the moment used for buttons localization.

```C#

        public static Localized<InlineButton, TButton, IInlineButton> Inline<TButton>(TButton button, params string?[] format) where TButton : InlineButton
        {
            return new Localized<InlineButton, TButton, IInlineButton>(button, nameof(InlineButton.Label), format);
        }


        public static Localized<ReplyButton, TButton, IReplyButton> Reply<TButton>(TButton button, params string?[] format) where TButton : ReplyButton
        {
            return new Localized<ReplyButton, TButton, IReplyButton>(button, nameof(InlineButton.Label), format);
        }
```

[Back to Features](#Features)


## Delivery Extensions

[Back to Features](#Features)


## Editing Messages

[Back to Features](#Features)