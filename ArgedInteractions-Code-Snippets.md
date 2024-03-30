# Contents

* [Add Serialize Service](#Add-Serialize-Service)
* [Convert Rules](#Convert-Rules)
    * [Function-Oriented (ConvertRule TOut)](#Function-Oriented-ConvertRule-TOut)
    * [Class-Oriented (ConverterBase TOut)](#Class-Oriented-ConverterBase-TOut)
* [Using Arged Actions](#Using-Arged-Actions)
* [Implementation Examples](#Implementation-Examples)
    * [Using Args Serializer](#Using-Args-Serializer)
        * [BotArgedCallback](#BotArgedCallback)


# Add Serialize Service

To use project's facilities add new [`IArgsSerializeService`](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-ArgedInteractions#IArgsSerializeService) to Bot's Services:

```C#
BotBuilder.NewBuilder("your_token")
    // ...
    .AddService<IArgsSerilalizerService>(new ArgsSerilalizerService())
    .Build();
```

_Last review: .ArgedInteractions v1.5.3_
_[Back to contents](#Contents)_


# Convert Rules

## Function-Oriented (ConvertRule TOut)

```C#
var fooRule = new ConvertRule<Foo>(
    (input) =>
    {
        if (string.IsNullOrEmpty(input))
            return ConvertResult<MyCustomDataType>.NullInput();

        MyCustomDataType customDataInstance;
        // Custom logic to convert the string input into MyCustomDataType
        // ... (implementation details)
        if (customDataInstance is null)
            return ConvertResult<MyCustomDataType>.Incorrect();
        else
            return ConvertResult<MyCustomDataType>.OK(customDataInstance);
    }),
```

## Class-Oriented (ConverterBase TOut)

```C#
public class MyCustomDataTypeConverter : ConverterBase<MyCustomDataType>
{
    public override ConvertResult<MyCustomDataType> Converter(string input)
    {
        if (string.IsNullOrEmpty(input))
            return ConvertResult<MyCustomDataType>.NullInput();

        MyCustomDataType customDataInstance;
        // Custom logic to convert the string input into MyCustomDataType
        // ... (implementation details)
        if (customDataInstance is null)
            return ConvertResult<MyCustomDataType>.Incorrect();
        else
            return ConvertResult<MyCustomDataType>.OK(customDataInstance);
    }
}
```

_Last review: .ArgedInteractions v1.5.3_
_[Back to contents](#Contents)_


# Using Arged Actions

To explore arged actions visit [link](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-ArgedInteractions#Arged-Actions).

To explore custom implementation check how bot's menus are realized. _(TODO: add ref)_

```C#
public class FooArgs
{
    [BotActionArgument(0)]
    public CustomUser User { get; set; } // User { UserId = 'userid' }

    [BotActionArgument(1)]
    public bool Value { get; set; } // true
}
```

```C#
private BotArgedCallback<FooArgs> ArgedCallback = new("ArgedCall", "Label", Do_ArgedAsync)

private async Task Do_ArgedAsync(FooArgs args, SignedCallbackUpdate update)
{
    // Access args.User or args.Value
}
```

_Last review: .ArgedInteractions v1.5.3_
_[Back to contents](#Contents)_


# Implementation Examples

## Using Args Serializer

### BotArgedCallback

```C#
public class BotArgedCallback<TArg> : DefaultCallback, IArgedAction<TArg, SignedCallbackUpdate> where TArg : notnull, new()
{
    public BotArgedInteraction<TArg, SignedCallbackUpdate> ArgAction { get; protected set; }

    public BotArgedCallback(string @base, string label, BotArgedInteraction<TArg, SignedCallbackUpdate> action, char splitToken = ';') : base(@base, label, null!)
    {
        Action = MiddleAction;
        ArgAction = action;
        SplitToken = splitToken;
    }

    // ...

    public ConvertResult<TArg> DeserializeArgs(SignedCallbackUpdate update, IArgsSerializeService serializer)
        => serializer.Deserialize<TArg>(update.Data[(update.Data.IndexOf(SplitToken) + 1)..], SplitToken);

    private async Task MiddleAction(SignedCallbackUpdate update)
    {
        var argService = update.Owner.ResolveService<IArgsSerializeService>();
        var args = DeserializeArgs(update, argService);
        if (args.ResultType == ConvertResultType.Ok)
        {
            await ArgAction.Invoke(args.Value, update);
        }
        else
        {
            throw new ArgedInterException("ArgedActionNullValue", SKTEOriginType.External, this, args.ResultMessage);
        }
    }
}
```

_Last review: .ArgedInteractions v1.5.3_
_[Back to contents](#Contents)_