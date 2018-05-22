# Configuration

## MissingTryParse

```csharp
config.MissingTryParse = MissingTryParseHandling.ThrowNotSupportedException;
```

If a TryParse method is not implemented by a type `T`, `IParser<T>.TryParse` will throw `NotSupportedException`.  *This is the default behavior.*

```csharp
config.MissingTryParse = MissingTryParseHandling.ReturnFalse;
```

If a TryParse method is not implemented by a type `T`, `IParser<T>.TryParse` will return `false`.

```csharp
config.MissingTryParse = MissingTryParseHandling.WrapParseInTryCatch;
```

If a TryParse method is not implemented by a type `T`, `IParser<T>.TryParse` will call `Parse` wrapped in a try block.

## ReferenceTypesParseNullToNull

```csharp
config.ReferenceTypesParseNullToNull = true;
```

When set to `true` and `Parse` or `TryParse` is passed a null string input to be parsed as a reference type, the result will be `null`.  Otherwise, it will throw `ArgumentNullException`.

## NullableValueTypesParseNullToNull

```csharp
config.NullableValueTypesParseNullToNull = true;
```

When set to `true` and `Parse` or `TryParse` is passed a null string input to be parsed as a nullable value type, the result will be `null`.  Otherwise, it will throw `ArgumentNullException`.

## NullableValueTypesParseEmptyStringToNull

```csharp
config.NullableValueTypesParseEmptyStringToNull = true;
```

When set to `true` and `Parse` or `TryParse` is passed an empty string input to be parsed as a nullable value type, the result will be `null`.  Otherwise, it will defer error handling to the selected implementation.

## UseDefault

```csharp
config.UseDefault<int>();
```

Configures Osmotic to use the `Parse` and `TryParse` methods provided by the type.  *This is the default bahavior for any type.*  *Calling it loads the handlers at initialization instead of waiting until they're needed.*

## UseTypeConverter

```csharp
config.UseTypeConverter<int>();
```

Configures Osmotic to use the type converter assigned to the specified type.  Assigning a type converter can be done by applying the `TypeConverter` attribute directly or by seting it using `TypeDescriptor.AddAttributes`.

## UseFunc

```csharp
// Obvously, you wouldn't want to force a result of 1; this is just for demonstration.
config.UseFunc<int>(s => 1);

config.UseFunc<int>(s => 1, MissingTryParseHandling.ReturnFalse);

config.UseFunc<int>(
    s => 1,
    delegate(string s, out int result)
    {
        result = 1;
        return true;
    });
```

Configures Osmotic to use the provided delegate(s) for `Parse` and `TryParse` functionality for the specified type.  *C# syntax will generally infer the type argument.*  *Type arguments are explicit in the above code for demonstration purposes.*

The use of the `MissingTryParseHandling` argument in one overload allows one-off overriding of the default behavior specified by the `MissingTryParse` property.

## UseObject

```csharp
config.UseObject<int>(new CustomInt32Parser());
```

Configures Osmotic to use the provided implementation of `IParser<T>`.
