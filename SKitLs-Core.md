An essential core module that contains main architecture and logic that handles and casts incoming updates. All the basics can be used and implemented in other modules to extend basic functionality.

*The idea of this module* is to unify incoming telegram updates. Three main aspects of this module are: casted updates, handling architecture and services.

# Contents
* [Setup](#Setup)
    * [Package](#Download-Package)
    * [Localization Files](#Download-Locals)
* [Module Review](#module-review)
    * [General](#General)
    * [BotBuilder & ChatDesigner](#BotBuilder-and-ChatDesigner)
* [Architecture](#Architecture)
    * [Bot Manager](#Bot-Manager)
        * [Telegram.Bot ITelegramBotClient](#TelegramBot-ITelegramBotClient)
        * [Services Container](#Services-Container)
    * [Chat Scanner](#Chat-Scanner)
    * [Update Handlers](#Update-Handlers)
* [Services](#Services)
* [Interceptors](#Interceptors)

# Setup

## Download Package

This project is available as a [NuGet package](https://www.nuget.org/packages/SKitLs.Bots.Telegram.Core). To install it run:

```
dotnet add package SKitLs.Bots.Telegram.Core
```

## Download Locals

Get the required localization files from [the repository](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/tree/master/locals) and install them in the folder `/resources/locals`.

_[Back to contents](#Contents)_

# Module Review

## General

Updates casting and handling logic realized in a model of five-step funnel:
1. BotManager
2. ChatScanner
3. IUpdateHandler<T>
4. IActionManager<T>
5. IBotAction<T>

If you would like to dive in in this architecture, see [Handling architecture](#handling-architecture) section.

## BotBuilder and ChatDesigner

To use project's facilities use `BotBuilder` and `ChatDesigner` classes. See [Functions and examples](#functions-and-examples) for more info. These two classes are wizard constructors for `BotManager` and `ChatScanner` classes, which are two basic ones.

BotManager - the heart of your bot - does not have public constructor. Use `BotBuilder` wizard constructor class instead.
1. Just raise static `BotBuilder.NewBuilder()` function to create a new Builder and explore its functionality.
2. Via BotBuilder you can design your BotManager for your needs, using closed, safe functions.
3. After you have set up all interior you can get your constructed BotManager with a `BotBuilder.Build()` function.
4. To activate your bot use `BotManager.Listen()` function.

`BotBuilder` Methods _(Last review: .Core v3.1.1)_

| Modif    | Method                                       | Description
| -------- | -------------------------------------------- | ---------------
| public   | `NewBuilder(string)`                         | Initializes a new instance with the provided token.
| public   | `EnableChatsType(ChatType, ChatDesigner?)`\* | Enables update handling for specific chat types. Utilizes the `ChatScanner` from the provided ChatDesigner (see below).
| public   | `CustomDelivery(IDeliveryService)`           | Updates the delivery service. Can be utilized with a custom service or the Advanced one from the [.AdvancedMessages](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-AdvancedMessages) module.
| public   | `AddService<T>(T)`                           | Adds a custom [service](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Services).
| public   | `AddInterceptor(IUpdateInterceptor)`         | Adds a custom [interceptor](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-Core#Interceptors).
| public   | `Build(string?)`                             | Creates a `BotManager`, optionally assigning a debug name from the parameter.

\* Available shortcuts:
* EnablePrivates(ChatDesigner?)
* EnableGroups(ChatDesigner?)
* EnableSupergroups(ChatDesigner?)
* EnableChannels(ChatDesigner?) 

`BotBuilder` Methods _(Last review: .Core v3.1.1)_

The same process is applicable for ChatScanners, used for processing updates from chats, via their wizard constructor class `ChatDesigner`.

| Modif    | Method                                            | Description
| -------- | ------------------------------------------------- | ---------------
| public   | `NewDesigner()`                                   | Initializes a new instance of a chat designer.
| public   | `OverrideDefaultUserFunc(Func<long, IBotUser>)`\* | Updates the function for retrieving the Sender from the Update (if UserManager is not set).
| public   | `UseUsersManager(IUsersManager)`                  | Updates the used UserManager.
| public   | `UseXHandler(IUpdateHandlerBase<X>?)`\*\*           | Declares a handler for updates of type X.
| internal | `Build(string?)`                                  | Creates a `ChatScanner`, optionally assigning a debug name if provided (raised while BotBuilder.Build()).

\* Default one:

```C#
GetDefaultBotUser = (id) => new DefaultBotUser(id, false, "en", "Default Bot User");
```

\*\* XHandler examples:
* UseMessageHandler
* UseEditedMessageHandler
* UseChatJoinRequestHandler
* UsePreCheckoutQueryHandler
* etc.

_[Back to contents](#Contents)_

# Architecture

In general, the architecture can be represented as a sorting machine that forwards an update coming from the server to one of the end managers. They, in turn, redirect the update to one of the coded actions ([how to](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/Core-Module-Code-Snippets#Coding-Actions)).

Overall there are five-level funnel of processing server updates.

1. [Step one: Bot Manager](#Bot-Manager).
2. [Step two: Chat Scanning](#Chat-Scanner)
3. [Step three: Handling Updates](#Update-Handlers)
4. 
5. 

## Bot Manager

First step of this funnel is `BotManager`, which is a start point of all project. It contains general information and designed to link Telegram.Bots and SKitLs.Bots.Telegram libraries.

| Modif   | Type                       | Element                                | Description
| ------- | -------------------------- | -------------------------------------- | ---------------
| public  | `ITelegramBotClient`       | [Bot](#TelegramBot-ITelegramBotClient) | Provides access to Telegram API.
| public  | `BotSettings`              | [Settings](#Bot-Settings)              | Declares bot settings.
| private | `List<IUpdateInterceptor>` | [Interceptors](#Interceptors)          | Contains interceptors.
| private | `Dictionary<Type, object>` | [Services](#Services-Container)        | IoC container for storing services.
| public  | `IDeliveryService`         | [DeliveryService](#Delivery-Service)   | Access to `IDeliveryService` for sending messages.
| public  | `Dictionary<ChatType, ChatScanner>` | [ChatHandlers](#Chat-Scanner) | Dictionary of ChatScanners.

After BotManager handled an update it is sent to one of ChatScanners.

### Telegram.Bot ITelegramBotClient

BotManager provides access to the `ITelegramBotClient` object from the Telegram.Bot library. It, in turn, gives access to direct work with the Telegram API.

You can check [project's official site](https://github.com/TelegramBots/Telegram.Bot) for more info.

### Services Container

BotManager realizes simple IoC-container (see [Services](#Services)). Container only supports Singletons, but can be accessed from any part of your code. All services must be derived from `IBotService` interface (see [example](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/Core-Module-Code-Snippets#calling-services)).

Services container is a private one property. Use following `BotManager` methods:

* Add: `public void AddService<T>(T service)`
* Get: `public T ResolveService<T>()`

Furthermore, BotManager contains some pre-set services, necessary for the work such as:
* Localiztor for getting localized strings (see: _(TODO: add ref)_)
* [DeliveryService](#Delivery-Service) for converting SKitLs messages to API ones via declared interfaces (see: _(TODO: add ref)_)
* Some others

_[Back to architecture](#Architecture)_

## Chat Scanner

Meanwhile BotManager is used to process global logic, Chat Scanners work only with certain updates (depending on thier [Chat Type](https://core.telegram.org/bots/api#chat)). It helps to split logic into parts and save code clear.

Each ChatType needs its own ChatScanner. But one ChatScanner can be subscribed for several ChatTypes.

Chat Scanner consists of several Update Handlers. Each Update Handler only works with its own update type (`TUpdate : ICastedUpdate`). 

| Modif   | Type                       | Element                                | Description
| ------- | -------------------------- | -------------------------------------- | ---------------
| public  | ChatType                   | ChatType                               | Determines Chat Type that this scanner works with.
| public  | IUsersManager?             | [UsersManager](#Users-Management)      | Determines UsersManager.
| public  | Func<long, IBotUser>       | [GetDefaultBotUser](#Users-Management) | Alternative to User Manager.
| public  | IUpdateHandlerBase<T>\*    | [CallbackHandler](#Update-Handlers)    | Specific handlers used to handle updates of a type `T : ICastedUpdate`.

\* Better to see [ChatScanner source code](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/blob/master/SKitLs.Bots.Telegram.Core/Model/ChatScanner.cs).
_Would be updated in further versions (Generic Dictionary<UpdateType, Handler>)._

_[Back to architecture](#Architecture)_

## Update Handlers

   Update Handlers are realized via some default classes (ex: `DefaultCallbackHandler`), derived from `IUpdateHandlerBase<TUpdate>` where `TUpate` is a type of handling update (ex: `DefaultCallbackHandler : IUpdateHandlerBase<SignedCallbackUpdate>`).
   
   To sum up, each Update Handler is able to process updates of a certain `TUpdate` type and only from certain chats, depending on `ChatScanner` settings.

   > Note: Callback and Message updates are realized by default, but other Update Handlers looks like
   >```C#
   > public class ChatScanner
   > {
   >       public IUpdateHandlerBase<CastedUpdate>? ChatJoinRequestHandler { get; set; }
   > }
   >```
   > which means that you should be more patient, assigning these handlers and overriding handlers interior.
   > 
   > _This thing would be updated in future versions by adding all possible strongly typed casted updates._

   Update Handlers are final step of a global 'casting and handling' logic. At this moment updates are finally casted to specified `ICatedUpdate` types such as `SignedCallbackUpdate` and prepared to be passed to next steps.

---

Overall this three steps can be presented as a fork or a tree, where step by step raw server update is being unpacked and simplified. In that form they are ready to raise a certain action, declared by end-user.

![Bots Telegram Architecture inf](https://github.com/Sargeras02/SKitLs.Bots.Telegram/assets/38318884/1e4fb01b-ba05-45d1-aa23-545f6e431fc2)

Though previous parts were focused on preparing incoming data for the work, fourth and fifth parts were created to make the process of programming more like an art rather than a routine. They include: Actions and Action Managers.

---

4. **Step four: Management.**

   Since an update was finally prepared in a certain Update Handler it could be sent to an Action Manager.

   Action Managers can be added to your custom Update Handler class. Default Update Handlers contains `IActionManager<TUpdate>` properties (`IActionManager<TUpdate> where TUpdate : ICastedUpdate`).
   
   ```C#
   public class DefaultSignedMessageTextUpdateHandler : IUpdateHandlerBase<SignedMessageTextUpdate>
   {
         public IActionManager<SignedMessageTextUpdate> CommandsManager { get; set; }
         public IActionManager<SignedMessageTextUpdate> TextInputManager { get; set; }
   }
   ```
   
   `IActionManager<TUpdate>` can be realized via `DefaultActionManager<TUpdate> : ILinearActionManager<TUpdate> where TUpdate : ICastedUpdate` by default.

   Default Action Managers are designed as **a collection of Actions** (see: _"Step Five"_), which are able to work with update of a type `TUpdate`. Manager can check an update and pass it to one or several valid Actions (validated by specified Action's checkers).
   
   ```C#
   public async Task ManageUpdateAsync(TUpdate update)
   {
      foreach (IBotAction<TUpdate> callback in Actions)
         if (callback.ShouldBeExecutedOn(update))
         {
            await callback.Action(update);
            // break;
         }
   }
   ```
   
   > **For example:** manager contains Сommand-Actions _'/start'_, _'/reset'_ and _'/rebuild'_. An incoming update is a Message Text with _**'/re'**_ content.
   > 
   > If Action's checker is 'Equality' (ex. `update.Text == action.ActionBase`) then none of Actions will be executed.
   >
   > But in case Action's checker is 'StartsWith' (ex. `action.ActionBase.StartsWith(update.Text)`), _'/**re**set'_ and _'/**re**build'_ commands will be executed.
  
5. **Final step: Actions.**

   Actions are used to make two things together: an action that should be **executed** and a rule **when** it should be to. This principle is illustrated in the previous example.

   All actions are derived from `IBotAction<TUpdate> : IBotAction where TUpdate : ICastedUpdate`, where `TUpdate` is an update this action should react on.

   > **For example:** callback action should react only on callback updates. So its realization is:
   > 
   > `DefaultCallback : DefaultBotAction<SignedCallbackUpdate>`

   Some defaults are `DefaultCallback` or `DefaultCommand`. But across the solution you can find such actions as
   ```C#
   public class BotArgCommand<TArg> : DefaultCommand, IArgedAction<TArg, SignedMessageTextUpdate> where TArg : notnull, new() { }
   public abstract class DefaultProcessBase : IBotProcess, IStatefulIntegratable<SignedMessageTextUpdate>, IBotAction<SignedMessageTextUpdate> { }
   ```
   Though they contain more complex logic, Action Managers are still able to handle them properly.

---

Probably, this funnel looks a bit scary and complex, but if are not interested in diving into library interior you are still able to use prewritten defaults in your project and only code Actions logic to launch your bot. Their functionality covers all the basic needs.

## Casted Updates

```C#
namespace SKitLs.Bots.Telegram.Core.Model.UpdatesCasting;
```

All the casted updates are implemented from `ICastedUpdate` interface that describes main information about an update.

For updates, that have a certain sender, an `ISignedUpdate : ICastedUpdate` interface is declared. 

At the moment only Message and Callback update classes are realized. Anyway any casted update can be realized directly in your project in the next way:

```C#
public class MyCustomUpdate : CastedUpdate, ISignedUpdate
{
     // Your properties go here...
}
```

For more information check *"Custom Updates"* section in *"Applications"*.

_[Back to contents](#Contents)_

## Handlers

```C#
namespace SKitLs.Bots.Telegram.Core.Model;
namespace SKitLs.Bots.Telegram.Core.Model.UpdateHandlers;
namespace SKitLs.Bots.Telegram.Core.Model.Management;
namespace SKitLs.Bots.Telegram.Core.Model.Interactions;
```

Bot's architecture flow
![Overall info](https://github.com/Sargeras02/SKitLs.Bots.Telegram/assets/38318884/f5692a0d-2ec7-4736-8df2-a7f56d717f6a)

Bot's architecture colored by their openness
![Review info](https://github.com/Sargeras02/SKitLs.Bots.Telegram/assets/38318884/0701b233-d261-45d3-ad15-dad16d7103b3)

***

_[Back to contents](#Contents)_

# Services

_WIP_

_[Back to contents](#Contents)_

# Interceptors

_WIP_

_[Back to contents](#Contents)_

# Users Management

_WIP_

_[Back to contents](#Contents)_

# Features

## Settings

You can explore bot settings via BotManager.Settings property and using BotBuilder.DebugSettings.

## Localization
All solution projects support mechanics of localization. They are nested in _*.external_ namespace and will be moved to a special stand-alone SKitLs project.

With Localization Service you can do both: localize debugging process or bot's behavior.

Localized strings are loaded from a specific directory (you can set it via `DebugSettings.UpdateLocalsPath(string)`) by the next pattern: all *.json files are collected and splitted into groups by their leading characters. Each group is put in accordance with some language by filename's first characters. After that file is parsed, unpacked and integrated in localization service.

While creating your own files, you can name them as you want. The only rule is following next search pattern: `{lang}.*.json`.

> **For example:** all the files _"en.data.json"_, _"en.admin.json"_, _"en.review.json"_, placed in localization directory, would be added to English 'EN' dictionary.

To access Localiztor just resolve appropriate interface or use a shortcut:

```C#
myBotManager.ResolveService<ILocalizator>().DoAction();
// or
myBotManager.Localizator.DoAction();
```

## Exceptions

Exception are based on `SKTgExcpetion` class and go with Localizator.

Exceptions are marked as Internal, External or Inexternal by their origin type.
1. Internal - thrown as a result of some internal processes. For example, some data was not defined.
2. Inexternal  - thrown either by some internal processes or external actions.
3. External - thrown as a result of some external actions. For example, user tried to add duplication.

To simplify debugging process, `SKTgExcpetion` does not contain exception message, but carries a reference to its localization string.
Exceptions' messages and captions are hosted in localization files.

**For example**

`en.core.json`
```JSON
{
  "system.ExternalExcep": "This exception is marked as External. It means that it occurred because of external actions and code. Please make sure your code is safe.",
  "system.InexternalExcep": "This exception can be both: Internal or External. Please make sure your code is safe. If you are sure it's ok - add an issue via GitHub.",
  "system.InternalExcep": "This exception is marked as Internal. It means that it occurred because of internal library problems. Please save info about exception context and share it via GitHub.",

  "exceptionCap.NullOwner": "Null Owner",
  "exceptionMes.NullOwner": "Was not able to access an owner of a type {0}.",
}
```

`NullOwnerException.cs`

```C#
public class NullOwnerException : SKTgException
{
    public Type SenderType { get; private set; }
    public NullOwnerException(Type senderType) : base("NullOwner", SKTEOriginType.Inexternal, senderType.Name)
    {
        SenderType = senderType;
    }
}
```

Every exception is printed with help of `CustomLoggingExtension` extension class, so the code is:

```C#
if (exception is SKTgException sktg)
{
    errorMes += "SKitLs.Bots.Telegram Error\n";
    errorMes += $"\n{Local(logger, sktg.CaptionLocalKey)}\n";
    errorMes += $"{Local(logger, sktg.MessgeLocalKey, sktg.Format)}";

    warn = sktg.OriginType switch
    {
      SKTEOriginType.Internal => Local(logger, "system.InternalExcep"),
      SKTEOriginType.Inexternal => Local(logger, "system.InexternalExcep"),
      SKTEOriginType.External => Local(logger, "system.ExternalExcep"),
      _ => null,
    };
}
```

Thrown by ChatScanner NullOwnerException would have next output if settings language is 'EN':

```
Exception was thrown: SKitLs.Bots.Telegram Error

Null Owner
Was not able to access an owner of a type ChatScanner.
This exception can be both: Internal or External. Please make sure your code is safe. If you are sure it's ok make - pull request via GitHub.
```

## Owning
```C#
namespace SKitLs.Bots.Telegram.Core.Model.Building;
```
Though in 99 of 100 cases your project will have the only one object of a type `BotManager` (until you are nesting several bots in one solution), BotManager is not created as a static one class to keep solution flexible and generic.

So how can you access Bot Manager's interior during runtime process? For these needs 'Owners System' is realized.

But BotManager's constructor is an internal one and a new object can be only created with a `BotBuilder` after all classes and services that need their Owner are already initialized. It means that instead of
```C#
BotBuilder.NewBuilder(token)
   .EnablePrivates(privates)
   .Build("Bot name")
   .Listen();
```
you will have to assign your .Build(...) object to some variable and then step-by-step reassign each Owner property, what is quite messy.

To prevent it, Dynamic Compilation is realized. Just implement `IOwnerCompilable` interface to your class, that should be owned.

You can do it in the next way:
```C#
public class YourService : IOwnerCompilable
{
   private BotManager? _owner;
   public BotManager Owner
   {
      get => _owner ?? throw new NullOwnerException(GetType());
      set => _owner = value;
   }
   public Action<object, BotManager>? OnCompilation => null;
}
```
**How does it work?**

When `BotManager BotBuilder.Build()` is summoned, `BotManager.ReflectiveCompile()` is raised:
```C#
internal void ReflectiveCompile()
{
   GetType()
      .GetProperties()
      .Where(x => x.GetCustomAttribute<OwnerCompileIgnoreAttribute>() is null)
      .Where(x => x.PropertyType.GetInterfaces().Contains(typeof(IOwnerCompilable)))
      .ToList()
      .ForEach(refCompile =>
      {
         var cmpVal = refCompile.GetValue(this);
         if (cmpVal is IOwnerCompilable oc)
            oc.ReflectiveCompile(cmpVal, this);
      });

   Services.Values.Where(x => x is IOwnerCompilable)
      .ToList()
      .ForEach(service => (service as IOwnerCompilable)!.ReflectiveCompile(service, this));
}
```
and then in `IOwnerCompilable`:
```C#
public BotManager Owner { get; set; }
public Action<object, BotManager>? OnCompilation { get; }
public void ReflectiveCompile(object sender, BotManager owner)
{
   Owner = owner;
   OnCompilation?.Invoke(sender, owner);
   sender.GetType().GetProperties()
      .Where(x => x.GetCustomAttribute<OwnerCompileIgnoreAttribute>() is null)
      .Where(x => x.PropertyType.GetInterfaces().Contains(typeof(IOwnerCompilable)))
      .ToList()
      .ForEach(refCompile =>
      {
         var cmpVal = refCompile.GetValue(sender);
         if (cmpVal is IOwnerCompilable oc)
            oc.ReflectiveCompile(cmpVal, owner);
      });
}
```
all the necessary work would be done automatically.

To prevent your `IOwnerCompilable` from automatic assigning for some reason, you can use `OwnerCompileIgnoreAttribute`:
```C#
[OwnerCompileIgnore]
public ILocalizator Localizator => ResolveService<ILocalizator>();
```

## Users Manager
By default your bot would not collect and save any data about users. Necessary data would be created during runtime based on incoming update to handle it and all the resources would be released as soon as update is handled.

To be able to save this data an `IUserManager` interface is declared. Users Manager is stand-alone prototype that could be implemented in your project and added to your bot with ChatDesigner:
```C#
ChatDesigner chatDesigner = ChatDesigner.NewDesigner()
    .UseUsersManager(/*your manager*/);
```
Users Manager has default realization in *.DataBases project.

# Full Documentation

## General Abstractions

### IDebugNamed

### IBotActionsHolder

WIP

### IBotUser

The `IBotUser` interface represents a fundamental building block for bot user instances. It is designed to allow developers to extend user functionality as needed. Here's a brief overview:

* Purpose: The primary purpose of this interface is to provide a structured way to interact with bot user data within your application.
* Structure: The IBotUser interface includes a single property
    * `long TelegramId`: This property retrieves the Telegram ID of the user. It's particularly useful for sending messages directly to a specific user instead of relying on chat IDs.
* Usage: When implementing this interface, you can extend it to include additional properties and methods that are specific to your bot user's needs. This flexibility allows you to tailor user objects to suit your application's requirements.

By implementing IBotUser, you can create and manage user instances efficiently and enhance their functionality as your bot application evolves.

Extension: IStateful User (.Stateful), IRoledUser (.Roles), IPermitteUser (.Roles)

### IUsersManager

The `IUsersManager` interfaces provide a powerful toolkit for managing user data within a bot application. Here's an overview of these interfaces:

* Purpose: These interfaces are designed to simplify and streamline the management of user data, catering to the specific type of user data your application requires.
* Structure: There are two interfaces in this family:
    * IUsersManager\<T\>: This generic interface allows you to manage user data of a specific type T, which is typically expected to implement the IBotUser interface.
    * IUsersManager: This non-generic interface is a convenient extension of IUsersManager<T> with a default type of IBotUser. It inherits the methods and events from IUsersManager\<T\> for managing users of the default type.

    Both include several methods:
    * SignedUpdateHandled: An event that occurs when a signed update is handled, providing user data for the sender.
    * CheckIfRegisteredAsync(long telegramId): Asynchronously checks if a user with a specified Telegram ID is registered.
    * GetUserByIdAsync(long telegramId): Asynchronously retrieves user data for a given Telegram ID.
    * RegisterNewUserAsync(ICastedUpdate update): Asynchronously registers a new user using incoming update data.

* Usage: Implementing these interfaces in your bot application allows you to create, update, and manage user data efficiently. You can tailor these interfaces to handle your specific user data requirements, making it a versatile solution for user management.

By utilizing the IUsersManager interfaces, you can ensure a robust and customizable user management system within your bot application, accommodating different user data types and use cases.

Realization: DbUserManager (.DataBases) - allows to base your UM on IBotDataSet.

### IApplicant<T>

WIP