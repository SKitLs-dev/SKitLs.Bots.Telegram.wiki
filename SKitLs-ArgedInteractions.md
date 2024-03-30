The purpose of the module is to simplify the passing of arguments when performing actions in bots.

Since Telegram is a messenger, everything is built on strings (message text; callback data, etc.). The module allows you to automate the packaging of arguments and their parsing using classes `IArgPackable`, `ConvertRule` and `IArgsSerializeService`.

```C#
class SomeArgumentClass
{
    Foo FooObject;
    int RandomValue;
    User User;
}

BotArgedCallback<SomeArgumentClass> Callback = new("ActionName", "Label", Do_SomeAction);

// Assuming received from server data is "ActionName;arg1;arg2;arg3"
private async Task Do_SomeActionAsync(SomeArgumentClass args, SignedCallbackUpdate update)
{
    await DoSomethingWithFoo(args.FooObject, update);
    if (args.RandomValue <= args.User.SomeValue)
        await UpdateUser(args.User, update);
}
```

[NugetHref]: https://www.nuget.org/packages/SKitLs.Bots.Telegram.ArgedInteractions "ArgedInteractions NuGet"
[localsLink]: https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/locals "Localization Files"
[ScrollUp]: #Contents
[SnippetsAddSerializer]: https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/ArgedInteractions-Code-Snippets#Add-Serialize-Service "How to add Serialize Service"
[CoreExceps]: https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#exceptions


# Contents

* [Setup](#Setup)
    * [Download Package](#Download-Package)
    * [Download Locals](#Download-Locals)
    * [Integration](#Integration)
* [IArgsSerializeService](#IArgsSerializeService)
    * [Default ArgsSerializeService](#Default-ArgsSerializeService)
        * [Packing and IArgPackable](#Packing-IArgPackable)
        * [Serialization Process (BotActionArgumentAttribute)](#Serialization-Process-BotActionArgumentAttribute)
* [Convert Rules](#Convert-Rules)
    * [Convert Result](#Convert-Result)
* [Arged Actions](#Arged-Actions)
* [Features](#Features)
    * [ArgumentWrapper](#ArgumentWrapper)
    * [StringWrapper](#StringWrapper)

# Setup

## Download Package

This project is available as a [NuGet package][NugetHref]. To install it run:

```
dotnet add package SKitLs.Bots.Telegram.ArgedInteractions
```

## Download Locals

Get the required localization files from [the repository][localsLink] (`*.ai.json`) and install them in the folder `/resources/locals`.

## Integration

See [Snippets][SnippetsAddSerializer] to get information about integration.

[Back to contents][ScrollUp]


# IArgsSerializeService

To automate work with arguments, the module declares `IArgsSerializeService`. It is used to store `ConvertRule` (see how to [create and add](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/ArgedInteractions-Code-Snippets#Convert-Rules) your own rule), as well as for parse/pack processes.

Like all other services, it is accessible from the [service container](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Services).

```C#
var argsService = {BotManager}.ResolveService<IArgsSerilalizerService>();
```

See how it is used in [Argumented Actions](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/ArgedInteractions-Code-Snippets#Using-Args-Serializer).

## Default ArgsSerializeService

The default implementation for the `IArgsSerializeService` is `ArgsSerializeService`.

| Method | Returns              | Method                                     | Description
| ------ | :------------------: | ------------------------------------------ | ---------------
| public | `ConvertRule?`       | FindRule(Type)                             | Tries to get Convert Rule for a type.
| public | `ConvertRule`        | ResolveTypeRule(Type)                      | Gets appropriate rule or throws [`NotDefinedException`][CoreExceps].
| public | `ConvertRule<TOut>?` | FindRule\<TOut\>()                         | Tries to get Convert Rule for a type `TOut`.
| public | `ConvertRule<TOut>`  | ResolveTypeRulу\<TOut\>()                  | Gets appropriate rule or throws [`NotDefinedException`][CoreExceps].
| public | `bool`               | IsDefined\<TOut\>()                        | Returns whether appropriate rule is defined.
| public | `void`               | AddRule\<TOut\>(ConvertRule\<TOut\>, bool) | Adds or overrides new rule. Is arg `override = false` throws [`DuplicationException`][CoreExceps].
| public | `void`               | Clear()                                    | Clears all defined rules.
| public | `string`             | [Pack\<TIn\>(TIn)](#Packing)               | Converts an object to a string representation.
| public | `ConvertResult<TOut>`| [Unpack\<TOut\>(string)](#Packing)         | Gets an object from its string representation.
| public | `string`             | Serialize\<TIn\>(TIn, char)                | Serializes object's properties to a string representation and combines them, using provided `char splitToken`.
| public | `ConvertResult<TOut>`| Deserialize\<TOut\>(string, char)          | Deserializes string line to new object of a type `TOut : new()`.
| public | `ConvertResult<TOut>`| DeserializeTo\<TOut\>(string, TOut, char)  | Deserializes string line to the provided object of a type `TOut`.

By default, the `ArgsSerializeService` defines [the following rules](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.ArgsConverting/Argumentation/Model/Converters):
* Bool
* String
* Int / Long
* Float / Double

Serializer works in two ways: [Un/Packing](#Packing-IArgPackable) unique data pieces and [De/Serializing](#Serialization-Process-BotActionArgumentAttribute) complicated objects.

It works by next principle:
1. When working with complicated objects, serializer gets all properties, marked with `BotActionArgumentAttribute`.
2. Then, one-by-one, for each property packing methods are being raised.
3. Packing bases on `IArgPackable`, which should be defined in class's interior.

[Back to contents][ScrollUp]

### Packing (IArgPackable)

For packing objects `IArgPackable` interface is used. If your custom object does not implement `IArgPackable` interface then `ToString()` overload would be used.

```C#
public class CustomUser : IArgPackable
{
    public long UserId { get; set; }

    public string GetPacked() => UserId.ToString();
}
```

For unpacking [Convert Rules](#Convert-Rules) are used.

### Serialization Process (BotActionArgumentAttribute)

When serializing some object service gets all the object's properties, marked with `BotActionArgumentAttribute` and packs them ordering by `BotActionArgumentAttribute.ArgIndex`.

For the next object the output data would be: "userid;true"

```C#
public class Foo
{
    [BotActionArgument(0)]
    public CustomUser User { get; set; } // User { UserId = 'userid' }

    [BotActionArgument(1)]
    public bool Value { get; set; } // true
}
```

[Back to contents][ScrollUp]


# Convert Rules

Convert rules defines how [`IArgsSerializeService`](#IArgsSerializeService) should parse input string.

Convert Rules supports [function-oriented](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/ArgedInteractions-Code-Snippets#Function-Oriented-ConvertRule-TOut) and [class-oriented](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/ArgedInteractions-Code-Snippets/#Class-Oriented-ConverterBase-TOut) models. Convert Rules hierarchy:

* `ConvertRule` - abstract base class.
    * `ConvertRule<TOut>` - custom `TOut` rule with `Func<string, ConvertResult<TOut>>` converter.
    * `ConverterBase<TOut>` - custom `TOut` abstract class `abstract ConvertResult<TOut> Converter(string)` method.
        * [Default implementations](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.ArgsConverting/Argumentation/Model/Converters).

## Convert Result

Convert Rules return `ConvertResult` after processing input strings. Convert Result is a custom wrapper for the parsed object that provides ConvertResultType (Ok, NullInput, Incorrect, NotPresented, NotDefined), custom Result Message and parsed object.

Full Convert Results source code could be found [here](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.ArgsConverting/Argumentation/Model).

[Back to contents][ScrollUp]


# Arged Actions

Module provides some extra types of [actions](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Bot-Actions) to enhance your experience:
* `BotArgedCallback<TArg> : DefaultCallback`
* `BotArgedCommand<TArg> : DefaultCommand`
* `BotArgedTextInput<TArg> : DefaultTextInput`

As shown in [the example](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/ArgedInteractions-Code-Snippets#Using-Arged-Actions) they will pass deserialized object of a type `TArg` to your end-point action, based on BotArgedInteraction delegate:

```C#
public delegate Task BotArgedInteraction<TArg, TUpdate>(TArg args, TUpdate update) where TUpdate : ICastedUpdate;
```

Arged Actions interior highlight could be found in [BotArgedCallback section](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/ArgedInteractions-Code-Snippets#BotArgedCallback).

[Back to contents][ScrollUp]


# Features

## ArgumentWrapper

Due to the fact [ArgedActions](#Arged-Actions) requires arguments with new() constructor (`TArg : notnull, new()`), you can face some problems passing classes that should not or do not have one. In this case the best practice is to use `ArgumentWrapper<T>` class.

[Serializer](IArgsSerializeService) will raise wrapper's new() ctor and required class object would be obtained via appropriate [convert rule](#Convert-Rules), which can implement more complex logic.

```C#
BotArgedCallback<ArgumentWrapper<Foo>> Callback = new("ActionName", "Label", Do_SomeAction);

private async Task Do_SomeActionAsync(ArgumentWrapper<Foo> args, SignedCallbackUpdate update)
{
    // ...
}
```

[Back to contents][ScrollUp]


## StringWrapper

`StringWrapper` class is a default implementation of the `ArgumentWrapper<T>`. As written above `string` class can not be created with new() ctor. But default [`StringConverter`](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/blob/master/SKitLs.Bots.Telegram.ArgsConverting/Argumentation/Model/Converters/StringConverter.cs) can handle it properly.

```C#
public class StringWrapper : ArgumentWrapper<string>
{
    // ...
}
```

[Back to contents][ScrollUp]