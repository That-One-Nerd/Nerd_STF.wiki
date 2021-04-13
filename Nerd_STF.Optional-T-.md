# The `Optional<T>` struct
This struct is to represent options of items that do not always have to be there. You can detect if there is nothing set, and you can convert to a mandatory item and vice versa.

## `Exists`
This is a boolean used to detect if anything has been set in the slot. This boolean cannot be set to, just read.

### Code:
```csharp
public bool Exists
{
    get
    {
        // 1
        return Value != null;
    }
}
```

1. This boolean considers that something is set there if `Value` is not set to `null`. If `Value` is `null`, which it defaults to, this boolean will return `false`.

***

## `Value`
This is the value of this struct. It can be read, but not directly set to. You can set it using `new Optional<T>(value)`.

***

## `new Optional<T>(T input)`
This is the main constructor of the struct. This is how you indirectly set `Value`.

### Code:
```csharp
public Optional(T input)
{
    // 1
    Value = input;
}
```

1. Sets `Value` to what is given.

***

## Explicit operator `T(Optional<T> input)`
This is used to convert your optional input to a mandatory input. It is marked explicit as having a value as `null` will break some kinds of code.

### Code:
```csharp
public static explicit operator T(Optional<T> input)
{
    // 1
    return input.Value;
}
```

1. Only gives the value directly. It does not worry about if it is `null` or not. Certain code will have to check for this.

***

## Explicit operator `Optional<T>(T input)`
This operator is used to convert your mandatory input to an optional one. It is marked explicit because you may not want the value to be marked as optional.

### Code:
```csharp
public static explicit operator T(Optional<T> input)
{
    // 1
    return new Optional<T>(input);
}
```

1. Creates a new optional struct, and sets it's value to what is given.