# Contents
Create new bot

# Create new bot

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