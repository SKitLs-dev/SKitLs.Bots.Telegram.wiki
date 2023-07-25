# General

**Status:** Released

Helps to create more complicated actions with arguments and other. Especially perfect for callbacks.

# Shot

From
```
Callback.Data = "ActionName;arg1;arg2;arg3"
```
Get
```
class SomeArgumentClass
{
    Foo Arg1;
    int Arg2;
    User Arg3;
}
```

# Setup

```
dotnet add package SKitLs.Bots.Telegram.ArgedInteractions
```

# Usage
## IArgsSerilalizerService
To use project's facilities add new `IArgsSerilalizerService` to Bot's Services:
```C#
BotBuilder.NewBuilder("your_token")
    ...
    .AddService<IArgsSerilalizerService>(new DefaultArgsSerilalizerService())
    .Build();
```
In this example `DefaultArgsSerilalizerService : IArgsSerilalizerService` is used, but you create your own class with implemented `IArgsSerilalizerService` for your needs.

You will be able to get stored service at anytime by `BotManager.ResolveService<IArgsSerilalizerService>()`
```C#
public static DefaultCommand StartCommand => new("start", Do_StartAsync);

private static async Task Do_StartAsync(SignedMessageTextUpdate update)
{
    var argsService = update.Owner.ResolveService<IArgsSerilalizerService>();
    // You code goes here
}
```
See [Argumented Actions](#argumented-actions) for an example.

## Serialization rules
Serializer works in two ways: De/Serializing complicated objects and Un/Packing unique data pieces.
It works by next principle:
1. When working with complicated objects, serializer gets all properties, marked with `BotActionArgumentAttribute`.
2. Then, one-by-one, for each property packing methods are being raised.
3. Packing bases on `ConvertRule<TOut>`, which should be defined in service's interior.

Default serializer has some preset rules for: int, long, float, double, bool and string.
But you can add appropriate converting rule in the next way:
```C#
public class Foo
{
    [BotActionArgument(0)]
    public bool Value { get; set; }

    public Foo(bool value)
    {
        Value = value;
    }

    public string GetAppendix(long num) => Math.Round((num * Math.Sin(num)) % Math.Cos(num), 2).ToString();
}
```
```C#
public void Rule(BotManager owner)
{
    var fooRule = new ConvertRule<Foo>(
        (input) =>
        {
            if (string.IsNullOrEmpty(input))
                return ConvertResult<Foo>.NullInput();
            else if (!bool.TryParse(input, out bool res))
                return ConvertResult<Foo>.Incorrect();
            else
                return ConvertResult<Foo>.OK(new Foo(res));
        }),
    owner.ResolveService<IArgsSerilalizerService>().AddRule(fooRule);
}
```
See [Defining custom rules](#defining-custom-rules) section for more flexible solutions.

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