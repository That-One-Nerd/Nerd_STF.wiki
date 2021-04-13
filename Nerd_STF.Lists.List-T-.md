# The `Nerd_STF.Lists.List<T>` class
This class is based off the built-in `System.Array`, and improves on it.

## `list`
This variable is the internal `System.Array`. It cannot be read or written to, but its information can be retrieved using the `Get(index)` method, and changed through the `Set(index, value)` method, or converting the list back into an array.

***

## `Length`
This variable will return the length of the current list. It cannot be written to, but it can be read at any time.

### Code:
```csharp
public int Length
{
    get
    {
        // 1
        return list.Length;
    }
}
```

1. Gets the internal `list` length and returns that.

***

## `this[int index]`
Is used to enable people to write `exampleList[5]` instead of `exampleList.Get(5)`, although both options are avaliable. Can be both read and written to.

### Code:
```csharp
public T this[int index]
{
    get
    {
        // 1
        return Get(index);
    }
    set
    {
        // 2
        Set(index, value);
    }
}
```

1. Uses the `Get(index)` method to get the value in that position, and returns it.

2. Uses the `Set(index, value)` method to set the value in that position with the given value.

***

## `Empty`
Used to create a list of the specified type with a length of **0**

### Code:
```csharp
public static List<T> Empty
{
    get
    {
        // 1
        return new List<T>(Array.Empty<T>());
    }
}
```

1. Uses the `System.Array.Empty<T>()` function to make an array with a length of 0, then turns it into a proper `List<T>`

***

## `List()`
This constructor is used to create a new `List<T>` with an empty internal array.

### Code:
```csharp
public List()
{
    // 1
    list = Array.Empty<T>();
}
```

1. Sets the list to be an empty `System.Array`

***

## `List(int length)`
This constructor creates a new `List<T>` with the provided length. Everything inside the list is set to its default value.

### Code:
```csharp
public List(int index)
{
    // 1
    list = new T[length];
    // 2
    for (int i = 0; i < length; i++)
    {
        list[i] = default;
    }
}
```

1. Sets the internal list to a new list with the given length.

2. For each item in the list, set it's value to the default.

***

## `List(int length, T inputAll)`
This is similar to `new List(int length)`, except instead of setting every value to `default`, it sets it to `inputAll`

### Code:
```csharp
public List(int length, T inputAll)
{
    // 1
    list = new T[length];
    // 2
    for (int i = 0; i < list.Length; i++)
    {
        list[i] = inputAll;
    }
}
```

1. Sets the internal list to a new list with the given length.

2. For each item in the list, set it's value to `inputAll`;

***

## `List(T[] input)`
This constructor will set the internal array to the given array.

### Code:
```csharp
public List(T[] input)
{
    // 1
    list = Array.Empty<T>();
    // 2
    if (input != default) list = input;
}
```

1. Sets the internal array to an empty array.

2. if the input is not its default, set the internal array to it.

***

## `List(List<T> input)`
This constructor is used to duplicate lists. It creates an identical one by setting the internal array to the given list's internal array.

### Code:
```csharp
public List(List<T> input)
{
    // 1
    list = Array.Empty<T>();
    // 2
    if (input.list != default) list = input.list;
}
```

1. Sets the internal list to an empty array.

2. if the input's internal array is not its default, set the internal array to it.

***

## `Add()`
Adds an empty item to the list

### Code:
```csharp
public void Add()
{
    // 1
    T[] before = list;

    // 2
    if (before.Length == 0)
    {
        list = new T[1];
        list[0] = default;
    }
    else
    {
        // 3
        list = new T[before.Length + 1];
        int place = 0;
        while (place < before.Length)
        {
            list[place] = before[place];
            place++;
        }
        list[place] = default;
    }
}
```

1. Makes a duplicate array and sets the internal array to it.

2. If the internal array is empty, skip the looping part, and just set it to a new array with one default item.

3. Make the internal list one item longer than it previously was, and move all the items from the previous list to the new one. Lastly, set the new added item to `default`.

***

## `Add(T add)`
This does a similar trick to the `Add()` function, except instead of adding a default item, the method will set the new item space to `add`

### Code:
```csharp
public void Add(T add)
{
    // 1
    T[] before = list;

    // 2
    if (before.Length == 0)
    {
        list = new T[1];
        list[0] = add;
    }
    else
    {
        // 3
        list = new T[before.Length + 1];
        int place = 0;
        while (place < before.Length)
        {
            list[place] = before[place];
            place++;
        }
        list[place] = add;
    }
}
```

1. Makes a duplicate array and sets the internal array to it.

2. If the internal array is empty, skip the looping part, and just set it to a new array with one default item.

3. Make the internal list one item longer than it previously was, and move all the items from the previous list to the new one. Lastly, set the new added item to `default`.

***

## `Add(T[] add)`
Will add each item in the given array.

### Code:
```csharp
public void Add(T[] add)
{
    // 1
    foreach (T input in add)
    {
        Add(input);
    }
}
```

1. Adds every item in the `add` variable using the `Add()` function.

***

## `Add(List<T> add)`
Adds each item in the `add` list.

### Code:
```csharp
public void Add(List<T> add)
{
    // 1
    Add(add.list);
}
```

1. Adds the internal array from `add` to the current list.

***

## `Check(int place)`
Will check if an item is in the given position.

### Code:
```csharp
public void Check(int place)
{
    // 1
    return list[place] != null;
}
```

1. Checks if the item in the position `place` is null, and returns it.

***

## `Compare(T input)`
Will check if any item in the list is the same as the given input. Can be used to detect duplicates.\

### Code:
```
public bool Compare(T input)
{
    foreach (T place in list)
    {
        // 1
        if (place == null) continue;
        if (place.Equals(input)) return true;
    }

    // 2
    return false;
}
```

1. If any looped item is null, ignore that item and move onto the next. If it isn't and it is the same as `input`, return `true`;

2. If no identical items are found, return false.

***

# To Be Continued
This is a big class file, and I'll extend this wiki more later.