# .Core Description

## Overview

The core task undertaken by this module is the transformation of nullable data received from the server and processed into corresponding nullable C# classes by the Telegram.Bot library to the custom SKitLs library classes. In essence, the Core module progressively assembles a strictly typed `: ICastedUpdate` update, to deliver all the provided data to the final execution method.

At present, the library supports two of the most common types of updates: text messages and callbacks, represented as `SignedCallbackUpdate`* and `AnonymMessageTextUpdate`, respectively.

**\*Note:** For signed updates, which can be used to identify the user sending the update, the library provides a separate interpretation for each Anonym update, inheriting from `ISignedUpdate : ICastedUpdate` and extending the signature to match `IBotUser`.

To identify users in an internal database, the `IUsersManager` interface is employed. Each `ChatScanner`* can define its own `IUserManager`.

In cases where there is no built-in database for user storage, the `GetDefaultBotUser` function can be used to create a temporary user instance on the fly. However, this method is not suitable if you need to store any intermediate data associated with users between updates.

## Library Architecture

The core architecture of this library is organized into five distinct levels:

1. `BotManager` (Level 1):

    This layer receives incoming updates from the Telegram.Bot library and redistributes them among the elements of the next level.

2. `ChatScanner` (Level 2):

    ChatScanners enable the creation of update funnels for specific types of chats, including groups, supergroups, channels, or private messages. Each chat type has its corresponding ChatScanner. On this level, updates are assigned a sender of type `T : IBotUser` (refer to `IUserManager<T>`). Subsequently, the update is delegated to one of the handlers on the next level.

3. `UpdateHandler` (Level 3):
    After initial common transformations and type casts, updates are passed to one of the many event handler chains.

    _For instance, the chain for Callback updates consists of a single handler: [CallbackHandler], while handlers for incoming messages are branched and conditional. For example, for a text message: [MessageHandler -> MessageTextHandler]._

    The goal of this chain is to specify the incoming update object and unpack it into a finalized dataset, ensuring the absence of null data. Once the chain is complete, meaning the incoming object is identified and specified, the custom update is passed to the next logical level.

4. ActionManagers (Level 4):

    This level allows the construction of the logic for processing updates. It is at this stage that decisions are made regarding which object from the fifth level to pass the incoming update for processing.

5. BotActions (Level 5):

    This is where the bot's logic is developed. Commands, reactions to callbacks, or arbitrary input are represented by objects of corresponding classes. Currently, the library follows a class-component model of implementation. Developers need to create an `IBotAction` object and wrap with it handler-method with the appropriate signature. However, in future releases, a functional-component model based on attributes declared for methods is planned.

The majority of the library is implemented through interfaces, allowing for flexibility and universality in development. Any functionality that does not yet support these features will be transitioned to abstraction rails in the future. For more details, refer to the [Customization of Update Handling page](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/Core-Customization#Customization-of-Update-Handling).