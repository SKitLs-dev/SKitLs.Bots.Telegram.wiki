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
[ScrollUp]: https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-ArgedInteractions#Contents
[SnippetsAddSerializer]: https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/ArgedInteractions-Code-Snippets#Add-Serialize-Service "How to add Serialize Service"
[CoreExceps]: https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#exceptions


# Contetns
* Setup
    * Download Package
    * Download Locals
    * Integration
* [IArgsSerializeService](#IArgsSerializeService)
    * [Default ArgsSerializeService](#Default-ArgsSerializeService)
        * [Packing and IArgPackable](#Packing-IArgPackable)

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

| Method | Returns              | Method                                  | Description
| ------ | :------------------: | --------------------------------------- | ---------------
| public | `ConvertRule?`       | FindRule(Type)                          | Tries to get Convert Rule for a type.
| public | `ConvertRule`        | ResolveTypeRule(Type)                   | Gets appropriate rule or throws [`NotDefinedException`][CoreExceps].
| public | `ConvertRule<TOut>?` | FindRule\<TOut\>()                        | Tries to get Convert Rule for a type `TOut`.
| public | `ConvertRule<TOut>`  | ResolveTypeRulу\<TOut\>()                 | Gets appropriate rule or throws [`NotDefinedException`][CoreExceps].
| public | `bool`               | IsDefined<TOut>()                       | Returns whether appropriate rule is defined.
| public | `void`               | AddRule<TOut>(ConvertRule<TOut>, bool)  | Adds or overrides new rule. Is arg `override = false` throws [`DuplicationException`][CoreExceps].
| public | `void`               | Clear()                                 | Clears all defined rules.
| public | `string`             | [Pack<TIn>(TIn)](#Packing)              | Converts an object to a string representation.
| public | `ConvertResult<TOut>`| [Unpack<TOut>(string)](#Packing)        | Gets an object from its string representation.
| public | `string`             | Serialize<TIn>(TIn, char)               | Serializes object's properties to a string representation and combines them, using provided `char splitToken`.
| public | `ConvertResult<TOut>`| Deserialize<TOut>(string, char)         | Deserializes string line to new object of a type `TOut : new()`.
| public | `ConvertResult<TOut>`| DeserializeTo<TOut>(string, TOut, char) | Deserializes string line to the provided object of a type `TOut`.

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

## Serialization Process (BotActionArgumentAttribute)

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


## Accessing deserialized data
When all things are setup, you can use it in your code:
```C#
public IArgedAction<Foo, SignedCallbackUpdate> FooCallback => new BotArgedCallback<Foo>("fooCallBase", "Foo Label", Do_FooAsync);
private async Task Do_FooAsync(Foo args, SignedCallbackUpdate update)
{
    var text = (args.Value
        ? "Your Foo was True"
        : "Your Foo was not True") + "\n";
    text += args.GetAppendix(update.OriginalSource.Id)
    await Owner.DeliveryService.ReplyToSender(text, update)
}
```
See [how argumented actions are used](#using-argumented-actions) in the `*.PageNavs` project.

## Integrating to menu
To integrate your Arg Action you can do both: use .GetSerializedData() or use `PairedInlineMenu` with preset `IArgsSerilalizerService`:
```C#
var foo = new(False);
var service = update.Owner.ResolveService<IArgsSerilalizerService>();
var menu = new PairedInlineMenu();
menu.Add(FooCallback.Label, FooCallback.GetSerializedData(foo, service));
```
or
```C#
var res = new PairedInlineMenu()
{
    Serializer = update.Owner.ResolveService<IArgsSerilalizerService>(),
};
for (int i = 0; i < 10; i++)
{
    res.Add(FooCallback, new Foo(i % 2 == 0))
}
```
See `*.PageNavs` [menu's building process](#adding-arg-actions-to-menus) to get an example.

# Examples
## Argumented Actions
Look at how argumented actions are realized:

Defaults Actions such as `DefaultCommand` requires `BotInteraction<TUpdate>`, which should be executed:
```C#
public delegate Task BotInteraction<TUpdate>(TUpdate update) where TUpdate : ICastedUpdate;
```
```C#
// ActionManager
await action.Action(update);
```

At the same time Argumented action requires `BotArgedInteraction<TArg, TUpdate>` to be executed, though ActionsManager interior is not changed:
```C#
public delegate Task BotArgedInteraction<TArg, TUpdate>(TArg args, TUpdate update) where TUpdate : ICastedUpdate;
```
```C#
// ActionManager
await action.Action(update);
```

Argumented action intercepts default action and defines it as its interior one. At the same time, it asks user to define an argumented one:
```C#
public BotArgCommand(string @base, BotArgedInteraction<TArg, SignedMessageTextUpdate> action, char splitToken = ' ') : base(@base)
{
    Action = MiddleAction;
    ArgAction = action;
    SplitToken = splitToken;
}

private async Task MiddleAction(SignedMessageTextUpdate update)
{
    var argService = update.Owner.ResolveService<IArgsSerilalizerService>();

    // A bit unsafe. Would be updated later.
    var args = DeserializeArgs(update, argService).Value;
    await ArgAction.Invoke(args, update);
}
```
## Defining custom rules
Overall, you should not be bounded by any TryParse() solutions. You can define ConvertRule in any way you want to.

Take a look at how it is realized in `SKitLs..PageNavs` project.

First of all, we declares some prototyping interface `IBotPage`, which can be implemented in any project, but still would be handled properly.
```C#
public interface IBotPage : IArgPackable
{
    public string PageId { get; }

    public string GetPacked() => PageId;
}
```
Next step is to define appropriate ConvertRule. This is how `DefaultMenuManager` works:
```C#
private List<IBotPage> DefinedPages { get; } = new();

public IBotPage? TryGetDefined(string pageId) => DefinedPages.Find(x => x.PageId== pageId);

public bool IsDefined(string pageId) => TryGetDefined(pageId) is not null;

// This is implemented from IOwnerCompilable
private void OnReflectiveCompile(object sender, BotManager owner)
{
    var pageRule = new ConvertRule<IBotPage>(pid => IsDefined(pid)
        ? ConvertResult<IBotPage>.OK(TryGetDefined(pid)!)
        : ConvertResult<IBotPage>.Incorrect($"Page with id {pid} is not defined."));
    owner.ResolveService<IArgsSerilalizerService>().AddRule(pageRule);
}
```

## Using argumented actions
After `OnReflectiveCompile` is executed, all the rules are added to serializer. From now and on, rules would be used automatically.

In `*.PageNavs` special arguments class is declared:
```C#
public class NavigationArgs
{
    [BotActionArgument(0)]
    public IBotPage Page { get; set; } = null!;
        
    [BotActionArgument(1)]
    public bool Refresh { get; set; } = false;

    public NavigationArgs() { }
        
    public NavigationArgs(IBotPage page, bool refresh = false)
    {
        Page = page;
        Refresh = refresh;
    }
}
```
It is used in DefaultMenuManager:
```C#
public IArgedAction<NavigationArgs, SignedCallbackUpdate> OpenPageCallabck
    => new BotArgedCallback<NavigationArgs>(IMenuManager.OpenCallBase, "{open menu}", OpenMenuAsync);

private async Task OpenMenuAsync(NavigationArgs args, SignedCallbackUpdate update)
    => await (CheckSession(update) ? PushPageAsync(args.Page, update, args.Refresh) : HandleSessionExpiredAsync(update));
```
It allows to to get, open certain page and store it in session data in just two lines of a code, though callback data looks like:
```
OpenMenuPage;15;false
```

## Adding arg actions to menus
This is how message's menu is built in `PageNavMenu`:
```C#
public IMesMenu Build(IBotPage? previous, IBotPage owner, ISignedUpdate update)
{
    // To access preset Callbacks
    var mm = update.Owner.ResolveService<IMenuManager>();

    var res = new PairedInlineMenu()
    {
        Serializer = update.Owner.ResolveService<IArgsSerilalizerService>(),
        ColumnsCount = ColumnsCount,
    };

    // Dynamically add all pages
    PagesLinks.ForEach(page => res.Add(string.Format(IPageMenu.NavigationLabelMask, page.GetLabel(update)), mm.OpenPageCallabck, new NavigationArgs(page)));

    // Dynamically add all actions
    Actions.ForEach(act => res.Add(act));

    if (previous is not null)
        res.Add(update.Owner.ResolveBotString(PNSettings.BackButtonLocalKey), mm.BackCallabck, true);
    if (ExitButtonLink is not null)
        res.Add(update.Owner.ResolveBotString(PNSettings.ExitButtonLocalKey), mm.OpenPageCallabck, new NavigationArgs(ExitButtonLink, true), true);

    return res;
}
```