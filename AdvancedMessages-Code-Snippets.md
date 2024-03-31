# Contents

# Advanced Delivery

To enable module's facilities support you should use custom delivery method when building you [`BotManager`](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Bot-Manager) ([Advanced Delivery Service](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-AdvancedMessages#AdvancedDeliveryService)):

```C#
var bot = BotBuilder.NewBuilder("your_token")
    .CustomDelivery(new AdvancedDeliveryService())
    // ...
    .Build();
```

# Messages

Create new message, add keyboard and buttons.

```C#
var inviteMessage = new OutputMessageText("Message Text");

var inviteMenu = new InlineMenu(update.Owner);
inviteMenu.Add(new UrlButton("Join us!", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"));
inviteMessage.Menu = inviteMenu;

await update.Owner.DeliveryService.AnswerSenderAsync(await inviteMessage.BuildContentAsync(update), update);
```

Or since v3 Release

```C#
var inviteMessage = new OutputMessageText("Message Text")
{
    Menu = new InlineMenu(update.Owner)
    {
        new UrlButton("Join us!", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram")),
        // More Buttons...
    }
};
```

# Localizations

## Localized Buttons

Localize your buttons with [`Localize` shortcuts](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-AdvancedMessages#localize-shortcuts).

```C#
Localize.Inline(new UrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram"));
```

## Localized Messages

```C#
var inviteMessage = new LocalizedTextMessage("app.clickMeText2")
{
    Menu = new InlineMenu(update.Owner, localize: true, columnsCount: 1)
    {
        Localize.Inline(new UrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram")),
        // OR (because `localize = true`) is equal:
        new UrlButton("app.JoinUsLabel", $"https://github.com/SKitLs-dev/SKitLs.Bots.Telegram")
    }
};
```

Your localization file `{lang}.{name}.json`

```JSON
{
  "app.clickMeText2": "This is 'Join Us' message.",
  "app.JoinUsLabel": "Join us!",
}
```