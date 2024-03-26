# .Core v3+

## Constructor Updates

Starting from version 3.1, direct initialization support was added for some classes, allowing initialization with specific parameters through the constructor. This enhancement provides a more concise and expressive way to instantiate the object with the desired configuration.

### Debug Name Support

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

Starting from version 3.1, the `IDeliveryService` now supports direct passing of `IBuildableMessage` instances when sending messages.This simplifies the code by allowing direct usage of the `IBuildableMessage` object without the need to call BuildContentAsync explicitly.

```C#
// Instead of this
var inviteMessage = (IBuildableMessage)...;
await update.Owner.DeliveryService.AnswerSenderAsync(await inviteMessage.BuildContentAsync(update), update);

// You can use this
await update.Owner.DeliveryService.AnswerSenderAsync(inviteMessage, update);
```

# .AdvancedMessages v3

## Localized Button Labels

```C#
// Instead of this
inviteMenu.Add(new UrlButton("Join us!", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"));

// You can use this
inviteMenu.Add(new LocalUrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"));
```

## Localized Text Messages

```C#
// Instead of this
var text = update.Owner.ResolveBotString("app.startUp", MenuCommand.ToString("C"));
var startMessage = new OutputMessageText(text);
// And
var inviteText = update.Owner.ResolveBotString("app.clickMeText2");
var inviteMessage = new OutputMessageText(inviteText);

// You can use this
var inviteMessage = new LocalizedTextMessage("app.clickMeText2");
var startMessage = new LocalizedTextMessage("app.startUp", MenuCommand.ToString("C"));
```

## Menus IEnumerable Support

```C#
// Instead of this
var inviteMenu = new InlineMenu(update.Owner)
inviteMenu.Add(new LocalUrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"));

// You can use this
var inviteMenu = new InlineMenu(update.Owner)
{
    new LocalUrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram")
};
```

```C#
// Instead of this
var startMessage = new LocalizedTextMessage("app.clickMeText2");
var startMenu = new InlineMenu(update.Owner);
startMenu.Add(new LocalUrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"));
// Add...
startMessage.Menu = startMenu;

// You can use this
var inviteMessage = new LocalizedTextMessage("app.clickMeText2")
{
    Menu = new InlineMenu(update.Owner, true, 1)
    {
        new LocalUrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"),
        // Buttons...
    }
};
```

## Message Editing Rework

```C#
// Instead of this
var localizedMessage = new LocalizedTextMessage("app.clickMeText");
await update.Owner.DeliveryService.AnswerSenderAsync(*await EditWrapper.FromBuildable(localizedMessage, update)*, update);

// You can use this
var localizedMessage = new LocalizedTextMessage("app.clickMeText");
await update.Owner.DeliveryService.AnswerSenderAsync(new BuildEdit(localizedMessage, update), update);

// Or this
var localizedMessage = new LocalizedTextMessage("app.clickMeText").Edit(update);
await update.Owner.DeliveryService.AnswerSenderAsync(localizedMessage, update);
```

## Delivery Shortcuts
```C#
// Instead of this
await new LocalizedTextMessage("app.clickMeText").Edit(update)
await update.Owner.DeliveryService.AnswerSenderAsync(localizedMessage, update);

// You can use this
await new LocalizedTextMessage("app.clickMeText").Edit(update).AnswerAsync(update);
```

# PageNavs v3+

```
var mainMenu = new PageNavMenu() { ColumnsCount = 2 };
var mainPage = new WidgetPage(MainPageId, u => LabelBuilder(MainPageId, u), PageBuilder(MainPageId), mainMenu);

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

LocalizedPage.LabelKeyMask = "app.{0}Label";
LocalizedPage.PageKeyMask = "app.{0}Page";

var mainMenu = new PageNavMenu() { ColumnsCount = 2 };
var mainPage = new LocalizedPage(MainPageId, mainMenu)
```


var subPageMenu = new PageNavMenu();
var subPage = new WidgetPage(SubPageId, u => LabelBuilder(SubPageId, u), SubPageBuilder(SubPageId), subPageMenu);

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
```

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

            var subPage = new LocalizedSubPage(SubPageId, subPageMenu);