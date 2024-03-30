# Contents

* Add Serialize Service
* Convert Rules
    * [Function-Oriented (ConvertRule TOut)](#Function-Oriented-ConvertRule-TOut)
    * Class-Oriented (ConverterBase<TOut>)
* Implementation Examples
    * Using Args Serializer
        * BotArgedCallback

# Add Serialize Service

To use project's facilities add new [`IArgsSerializeService`](https://github.com/SKitLs-dev/SKitLs.Bots.Telegram/wiki/SKitLs-ArgedInteractions#IArgsSerializeService) to Bot's Services:

```C#
BotBuilder.NewBuilder("your_token")
    // ...
    .AddService<IArgsSerilalizerService>(new ArgsSerilalizerService())
    .Build();
```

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