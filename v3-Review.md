# Contents

Brief overview of v3 framework updates

* [.Core v3+](#Core-v3)
    * [Constructor Updates](#constructor-updates)
    * [Debug Name Support](#debug-name-support)
    * [Default Handlers Support](#default-handlers-support)
    * [Delivery Service IBuildable Support](#delivery-service-ibuildable-support)
* [.AdvancedMessages v3](#advancedMessages-v3)
    * [Localized Button Labels](#Localized-Button-Labels)
    * [Localized Text Messages](#Localized-Text-Messages)
    * [Menus IEnumerable Support](#Menus-IEnumerable-Support)
    * [Message Editing Rework](#Message-Editing-Rework)
    * [Delivery Shortcuts](#Delivery-Shortcuts)
* [PageNavs v2+](#PageNavs-v2)
    * [Localized Pages](#Localized-Pages)
    * [Formatting Localized Pages](#Formatting-Localized-Pages)

# .Core v3+

_[Back to contents](#Contents)_

## Constructor Updates

Starting from version 3.1, direct initialization support was added for some classes, allowing initialization with specific parameters through the constructor. This enhancement provides a more concise and expressive way to instantiate the object with the desired configuration.

### Debug Name Support

Simplified instantiation of classes by providing support for debug names directly in the constructor.

```C#
// Instead of this
var privateCommands = new LinearActionManager<SignedMessageTextUpdate>()
{
    DebugName = "commands.private",
};

// You can use this
var privateCommands = new LinearActionManager<SignedMessageTextUpdate>("commands.private");
```

### Default Handlers Support

Improved constructor support for `UpdateHandlers`, allowing for easier initialization with default managers/subhandlers.

``` C#
// Instead of this
var privateTexts = new SignedMessageTextHandler
{
    CommandsManager = privateCommands,
};

// You can use this
var privateTexts = new SignedMessageTextHandler(commandsManager: privateCommands);
```

## Delivery Service IBuildable Support

Starting from version 3.1, the `IDeliveryService` now supports direct passing of `IBuildableMessage` instances when sending messages.
This simplifies the code by allowing direct usage of the `IBuildableMessage` object without the need to call BuildContentAsync explicitly.

```C#
// Instead of this
var inviteMessage = (IBuildableMessage)...;
await update.Owner.DeliveryService.AnswerSenderAsync(await inviteMessage.BuildContentAsync(update), update);

// You can use this
await update.Owner.DeliveryService.AnswerSenderAsync(inviteMessage, update);
```

# .AdvancedMessages v3

_[Back to contents](#Contents)_

## Localized Button Labels

Introduction of support for localized button labels in Buttons within InlineMenu/ReplyMenu via `Localize` static class.

```C#
// Instead of this
var inviteMenu = new InlineMenu(update.Owner, 1);
inviteMenu.Add(new UrlButton("Join us!", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"));

// You can use this
var inviteMenu = new InlineMenu(update.Owner, true, 1);
inviteMenu.Add(Localize.Inline(new UrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram")));
```

## Localized Text Messages

Added support for localized text messages, simplifying message creation with localized content.

```C#
// Instead of this
var text = update.Owner.ResolveBotString("app.startUp", MenuCommand.ToString("C"));
var startMessage = new OutputMessageText(text);
// And
var inviteText = update.Owner.ResolveBotString("app.clickMeText2");
var inviteMessage = new OutputMessageText(inviteText);

// You can use this
var startMessage = new LocalizedTextMessage("app.startUp", MenuCommand.ToString("C"));
var inviteMessage = new LocalizedTextMessage("app.clickMeText2");
```

## Menus IEnumerable Support

Enhanced support for `InlineMenu` and `ReplyMenu` to directly accept a collection initializer for adding buttons.

```C#
// Instead of this
var inviteMenu = new InlineMenu(update.Owner)
inviteMenu.Add(Localize.Inline(new UrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram")));

// You can use this
var inviteMenu = new InlineMenu(update.Owner)
{
    Localize.Inline(new UrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"))
};
```

```C#
// Instead of this
var startMessage = new LocalizedTextMessage("app.clickMeText2");
var startMenu = new InlineMenu(update.Owner);
startMenu.Add(Localize.Inline(new UrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram")));
// More Buttons...
startMessage.Menu = startMenu;

// You can use this
var inviteMessage = new LocalizedTextMessage("app.clickMeText2")
{
    Menu = new InlineMenu(update.Owner, true, 1)
    {
        Localize.Inline(new UrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram")),
        // More Buttons...
    }
};
```

## Message Editing Rework

```C#
// Instead of this
var localizedMessage = new LocalizedTextMessage("app.clickMeText");
await update.Owner.DeliveryService.AnswerSenderAsync(await EditWrapper.FromBuildable(localizedMessage, update), update);

// You can use this
var localizedMessage = new LocalizedTextMessage("app.clickMeText");
await update.Owner.DeliveryService.AnswerSenderAsync(new BuildEdit(localizedMessage, update), update);

// Or this
var localizedMessage = new LocalizedTextMessage("app.clickMeText").Edit(update);
await update.Owner.DeliveryService.AnswerSenderAsync(localizedMessage, update);
```

## Delivery Shortcuts

Reworked message editing mechanism for improved clarity and simplicity.

```C#
// Instead of this
await new LocalizedTextMessage("app.clickMeText").Edit(update)
await update.Owner.DeliveryService.AnswerSenderAsync(localizedMessage, update);

// You can use this
await new LocalizedTextMessage("app.clickMeText").Edit(update).AnswerAsync(update);
```

# PageNavs v2+

_[Back to contents](#Contents)_

## Localized Pages

Instead of this:
```C#
public MenuService GetMenuManager()
{
    var mainMenu = new PageNavMenu() { ColumnsCount = 2 };
    var mainPage = new WidgetPage(MainPageId, u => LabelBuilder(MainPageId, u), PageBuilder(MainPageId), mainMenu);
    // ...
}

private static string LabelBuilder(string menuId, ISignedUpdate update) => update.Owner.ResolveBotString($"app.{menuId}Label");
private static IOutputMessage PageBuilder(string menuId)
{
    var message = new OutputMessageText($"app.{menuId}")
    {
        ContentBuilder = async (m, u) => {
            m.Text = u?.Owner.ResolveBotString(m.Text) ?? m.Text;
            return await Task.FromResult(m);
        }
    };
    return message;
}
```

You can use this

``` C#
public MenuService GetMenuManager()
{
    LocalizedPage.LabelKeyMask = "app.{0}Label";
    LocalizedPage.PageKeyMask = "app.{0}Page";

    var mainMenu = new PageNavMenu() { ColumnsCount = 2 };
    var mainPage = new LocalizedPage(MainPageId, mainMenu)

    // ...
}
```

*.app.json

```JSON
"app.mainMenuLabel": ...,
"app.mainMenuPage": ...,
```

## Formatting Localized Pages

Furthermore if formatting required instead of this

```C#
public MenuService GetMenuManager()
{
    var subPageMenu = new PageNavMenu();
    var subPage = new WidgetPage(SubPageId, u => LabelBuilder(SubPageId, u), SubPageBuilder(SubPageId), subPageMenu);
    // ...
}

private static IOutputMessage SubPageBuilder(string menuId)
{
    return new OutputMessageText($"app.{menuId}")
    {
        ContentBuilder = async (m, u) =>
        {
            if (u is ISignedUpdate signed && u.ChatScanner.UsersManager is not null)
            {
                var user = (DefaultBotUser?)await u.ChatScanner.UsersManager.GetUserByIdAsync(signed.Sender.TelegramId) ?? new DefaultBotUser(0, false, "en", "Unnamed");
                m.Text = u?.Owner.ResolveBotString(m.Text, user.TelegramId.ToString()) ?? m.Text;
            }
            return await Task.FromResult(m);
        }
    };
}
```

You can use a functionally oriented model

```C#
public MenuService GetMenuManager()
{
    var subPageMenu = new PageNavMenu();
    var subPage = new DynamicLocalPage(SubPageId, SubCollector, null, subPageMenu);

    async Task<string[]> SubCollector(IBotPage page, ISignedUpdate update)
    {
        var format = new List<string>();
        if (update.ChatScanner.UsersManager is not null)
        {
            var user = (DefaultBotUser?)await update.ChatScanner.UsersManager.GetUserByIdAsync(update.Sender.TelegramId) ?? new DefaultBotUser(0, false, "en", "Unnamed");
            format.Add(user.TelegramId.ToString());
        }
        return format.ToArray();
    }
}
```

Or class-oriented model

```C#
public MenuService GetMenuManager()
{
    var subPageMenu = new PageNavMenu();
    var subPage = new LocalizedSubPage(SubPageId, subPageMenu);
}

public class LocalizedSubPage(string pageId, IPageMenu? menu = null) : LocalizedPage(pageId, menu)
{
    public override async Task<string[]> ResolveBodyFormatParameters(ISignedUpdate update)
    {
        var format = new List<string>();
        if (update.ChatScanner.UsersManager is not null)
        {
            var user = (DefaultBotUser?)await update.ChatScanner.UsersManager.GetUserByIdAsync(update.Sender.TelegramId) ?? new DefaultBotUser(0, false, "en", "Unnamed");
            format.Add(user.TelegramId.ToString());
        }
        return format.ToArray();
    }
}
```