# The `Nerd_STF.Hashes` class
This static class contains 3 hash functions I currently have implemented: `Default(object obj)`, `MD5(string input)`, and `SchechterTurbulence(uint seed)`.

I made them to provide an easy way to use hashing. Certain hashes take up many lines of code, so to reduce random code in your script, I put all of that into a method, and now you only need to call the method.

## `Default(object obj)`
This is the default hashing method. 

### Code:
```csharp
public static int Default(object obj)
{
    // 1
    return obj.GetHashCode();
}
```

1. Uses the default hash function and returns that.

***

## `MD5(string input)`
This uses the `System.Security.Cryptography.MD5` class. It took me 10 lines of code to write.

### Code:
```csharp
public static string MD5(string input)
{
    // 1
    var md5 = System.Security.Cryptography.MD5.Create();

    // 2
    byte[] inputB = System.Text.Encoding.ASCII.GetBytes(input);
    byte[] hash = md5.ComputeHash(inputB);

    // 3
    var builder = new System.Text.StringBuilder();
    for (int i = 0; i < hash.Length; i++)
    {
        builder.Append(hash[i].ToString("X2"));
    }
    return builder.ToString();
}
```

1. The method creates an instance of the `System.Security.Cryptography.MD5()` by using the `MD5.Create()` method. You cannot make an instance of the `MD5` class using the `new` statement.

2. The method converts the input string to a list of bytes, and uses the MD5 algorithm to compute it into another list of bytes. Now we need to turn that into a string.

3. The method uses the `System.Text.StringBuilder` class and appends the bytes to it. Then, it turns the builder into a string and returns that.

***

## `SchechterTurbulence(uint seed)`
This method just messes with the bits a lot, but still is quite random

### Code:
```csharp
public static uint SchechterTurbulence(uint seed)
{
    // 1
    seed ^= 2747636419u;
    // 2
    seed *= 2654435769u;
    // 3
    seed ^= seed >> 16;
    // 2
    seed *= 2654435769u;
    // 3
    seed ^= seed >> 16;
    // 2
    seed *= 2654435769u;

    // 4
    return seed;
}
```

1. Raises the bits to a very large power

2. Multiplies the bits by a very large number

3. Shifts the bits of the number by a certain amount

4. Returns the new number

This might not seem like a good hashing function, but when you run the numbers, you can see it is quite random.