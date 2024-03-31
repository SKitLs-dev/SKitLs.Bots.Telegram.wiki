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

## Multiblock Message

## Localized Message