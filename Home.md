# An idea behind
Since I had discovered Telgram.Bot library I have reduced the time necessary for bot creation in times. But also I have faced the problem that my code becomes really complex and consists of numerous if-else constructs and repeating checkers of update's nullable content.

At that very moment I decided to review, collect and unify my fragmented code to build one generic solution for the most spread problems I have faced.
This library allows you not to waste your time for copy-pasting all the checkers and creating an architecture for your bot, but focus on designing its interior.

# Introduction
This project is a collection of libraries developed in C# with the aim of simplifying the process of creating bots for interacting with the Telegram messenger using the Telegram API. The main emphasis is placed on facilitating code writing and improving its readability.

By itself, the project does not provide any interaction with Telegram through its API and does not directly handle API requests.
The project depends on the _**Telegram.Bot**_ library, which is used to work with the Telegram API and provides the basic functionality for processing server messages.

The primary contribution of this project lies in the functionality of typing nullable fields, allowing end-users of the library to create class objects representing specific actions, rather than relying on numerous if-else constructs. The internal components of the project handle all necessary checks and data processing, streamlining bot development and simplifying program logic.

Ultimately, this project provides developers using C# with tools to create Telegram bots more quickly and efficiently. It reduces the amount of code required and enhances program readability by adopting an object-oriented approach and introducing field typing.

# Overview
This solution consists of next projects:
1. **[[Core|SKitLs Core]] (Stable)** - An essential core module that contains main architecture and logic that handles and casts incoming updates. All the basics can be used and implemented in other modules to extend basic functionality.
2. **[[ArgedInteractions|SKitLs ArgedInteractions]] (Released)** - helps to create more complicated actions with arguments and other. Especially perfect for callbacks.
3. **[[AdvancedMessages|SKitLs AdvancedMessages]] (Released)** - helps to organize more complicated messages sending, inc. Messages Editing, Dynamic Messages (depending on update's content), enabling menus and other.
4. **[[Stateful|SKitLs Stateful]] (Released)** - allows you to define Stateful Users, which means you can split your logic into independent parts, that would be executed only if user's state matches action condition _(kinda of a simplified Orleans model)_. 
5. **[[PageNavs|SKitLs PageNavs]] (Stable)** - allows to create custom menus, using inline keyboards and callbacks.
6. _BotProcesses (Messy, unstable)_ - with a help of this module you can realize simple step-by-step input. Just create some holder class and push it to Process. Interior code will ask user for info until input is completed.
7. _DataBases (Needs refactor)_ - powerful tool that can help you to create
8. _Tester (WIP)_ - Demo Project that will illustrate facilities of the solution