Welcome to the project Wiki. The documentation is still being updated.


# Contents

* [Framework Overview](#Framework-Overview)
* [Releases](#Releases)


# Framework Overview

Status summaries of the modules and documentations is provided below:

| Module | Status | Documentation | Description
| ------ | :----: | :-----------: | ---------------
| [.Core](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.Core) | `stable` | [`70%`](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core) | An essential core module that contains main architecture and logic that handles and casts incoming updates.
| [.Stateful](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.Stateful) | `waiting for update` | 0% | Allows to define Stateful Users. Actions would be executed only if user's state matches action condition (kinda of a simplified [Orleans Grains model](https://learn.microsoft.com/en-us/dotnet/orleans/overview#what-are-grains)).
| [.ArgedInteractions](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.ArgsConverting) | `stable` | 0% | Helps to create more complicated actions with arguments and other. Especially perfect for callbacks.
| [.AdvencedMessages](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bot.Telegram.Fancy) | `stable` | 0% | Helps to organize more complicated messages sending, inc. Messages Editing, Dynamic Messages (depending on update's content), enabling menus and other.
| [.PageNavs](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.PageNavs) | `stable` | 0% | Allows to create custom menus with navigation bar and history (as in [BotFather](https://t.me/BotFather)).
| [.BotProcesses](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.BotProcesses) | `WIP` | 0% | Helps to realize simple step-by-step inputs.
| [.DataBases](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.DataBases) | `WIP` | 0% | Powerful tool that can help you to create light-weight storages
| .BotCLI | `idea` | - | Provides built-in CLI interface for bot configuring.


# Releases

* [v3](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/v3-Review)