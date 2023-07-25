**Status:** Released

Provides methods for organization more complicated messages sending, inc. Messages Editing, Dynamic Messages (depending on update's content), enabling menus and other.

# Shot
Formatted messages, Menus and Media.

# Setup
```
dotnet add package SKitLs.Bots.Telegram.AdvancedMessages
```

# Usage
Update delivery system in your bot manager to Advanced one.
```C#
BotBuilder.NewBuilder("your_token")
    .EnablePrivates(privates)
    .CustomDelievery(new AdvancedDelieverySystem())
    .Build();
```
From now and on it can handle new advanced messages.

* Use `OutputMessageText` class to enable menus.
* Use `EditWrapper` class to update existing message text.
* Use `ReplyMenu` class to add reply menu to your message.
* Use `InlinePairedMenu` class to add inline menu.

Check `SKitLs.Bots.Telegram.AdvancedMessages.Model` namespace to explore more facilities.