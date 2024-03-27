_Please note: the entire project is carried out by one person. Some examples may be outdated. If you find outdated code, please create a new issue. Up-to-dated code is contained [in the project](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.Template)._

# Contents
* [Create new bot](#Create-new-bot)
* [BotBuilder Methods](#BotBuilder-Methods)
* [Using Applicants](#Using-Applicants)

# Create new bot

To review the architecture of handlers (`SignedMessageBaseHandler`), managers (`LinearActionManager`), and updates, visit [this link](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Module-Review).

More info about `BotBuilder` and available methods [here](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core/_edit#BotBuilder-and-ChatDesigner).

```C#
        static async Task Main(string[] args)
        {
            try
            {
                var privateCommandsManager = new LinearActionManager<SignedMessageTextUpdate>("commands.private");
                var privateTextsHandler = new SignedMessageTextHandler(privateCommandsManager);
                var privateMessagesHandler = new SignedMessageBaseHandler(privateTextsHandler);

                var privateCallbacksManager = new LinearActionManager<SignedCallbackUpdate>("callbacks.private");
                var privateCallbacksHandler = new CallbackHandler(privateCallbacks);

                ChatDesigner privates = ChatDesigner.NewDesigner()
                    .UseMessageHandler(privateMessagesHandler)
                    .UseCallbackHandler(privateCallbacksHandler);

                var bot = BotBuilder.NewBuilder("your_api_key")
                    .EnablePrivates(privates)
                    .Build();

                BotBuilder.DebugSettings.LogExceptionTrace = true;
                await bot.Listen();
            }
            catch (Exception e)
            {
                BotBuilder.DebugSettings.LocalLogger.Log(e);
                return;
            }
        }
```

_Last review: .Core v3.1.1_
_[Back to contents](#Contents)_

# `BotBuilder` Methods

| Method      | Description |
| ----------- | ----------- |
| `NewBuilder(string)`                            | Initializes a new instance with the provided token. |
| `EnableChatsType(ChatType, ChatDesigner?)`\*    | Enables update handling for specific chat types. Utilizes the `ChatScanner` from the provided ChatDesigner. |
| `CustomDelivery(IDeliveryService)   `           | Updates the delivery service. Can be utilized with a custom service or the Advanced one from the [.AdvancedMessages](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-AdvancedMessages) module. |
| `AddService<T>(T)`                              | Adds a custom [service](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Services). |
| `AddInterceptor(IUpdateInterceptor)`            | Adds a custom [interceptor](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Interceptors). |
| `Build(string?)`                                | Creates a `BotManager`, optionally assigning a debug name from the parameter. |

\* Available shortcuts:
* EnablePrivates(ChatDesigner?)
* EnableGroups(ChatDesigner?)
* EnableSupergroups(ChatDesigner?)
* EnableChannels(ChatDesigner?) 

_Last review: .Core v3.1.1_
_[Back to contents](#Contents)_

# Using Applicants

`IApplicant<T>` allows you to localize all bot actions in one class, which can be automatically applied to handlers/managers/other `T` oblects.

An example of the use of Applicant is the `MenuService` class from the `.PageNavs` module.

Here `MenuService` as applicant, when applied to the appropriate manager, automatically declares the callbacks necessary for operation ('Back' and 'Open Page'). This adds development flexibility and allows you to divide code into logical parts.

```C#
    public interface IMenuService : IBotService, IApplicant<IActionManager<SignedCallbackUpdate>>
    {
        // ...
    }

    public class MenuService : BotServiceBase, IMenuService
    {
        public void ApplyTo(IActionManager<SignedCallbackUpdate> callbackManager)
        {
            callbackManager.AddSafely(OpenPageCallback);
            callbackManager.AddSafely(BackCallback);
        }
    }
```

An example of use can also be found in [the project](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/SKitLs.Bots.Telegram.Template). Recommended system for using a complex Applicant - partial class using a C# nesting file.

Example Applicant (`Applicant.cs`)

```C#
    internal partial class MainApplicant : IApplicant<IActionManager<SignedMessageTextUpdate>>,
    {
        public void ApplyTo(IActionManager<SignedMessageTextUpdate> entity)
        {
            EnableCommands(entity);
        }

        private void EnableCommands(IActionManager<SignedMessageTextUpdate> entity)
        {
            entity.AddSafely(StartCommand);
        }

        internal static DefaultCommand StartCommand => new("start", Do_StartAsync);
        private static async Task Do_StartAsync(SignedMessageTextUpdate update) { //... }
    }
```

Example Applicant usage (`Program.Main()`)

```C#
var privateCommandsManager = new LinearActionManager<SignedMessageTextUpdate>("commands.private");
applicant.ApplyTo(privateCommandsManager);
```

Example nesting file (`.filenesting.json`)

```JSON
{
  "help": "https://go.microsoft.com/fwlink/?linkid=866610",
  "root": true,

  "dependentFileProviders": {
    "add": {
      "fileToFile": {
        "add": {
          "iCallbacks.cs": [ "MainApplicant.cs" ],
          "iCommands.cs": [ "MainApplicant.cs" ],
          "iInputs.cs": [ "MainApplicant.cs" ],
          "iProcesses.cs": [ "MainApplicant.cs" ],
          "iDataSets.cs": [ "MainApplicant.cs" ],
          "iMenus.cs": [ "MainApplicant.cs" ]
        }
      }
    }
  }
}
```

![Applicant Nesting Example](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/assets/133913792/b6791a96-25c5-471a-b527-8b42e1f660f8)

_Last review: .Core v3.1.1_
_[Back to contents](#Contents)_