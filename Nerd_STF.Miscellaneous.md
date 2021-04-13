# The `Nerd_STF.Miscellaneous` class
This static class contains methods and variables that can't fit in any class by themselves. I currently only have one method in this class, the `SyllableCount(string input)` method.

## `SyllableCount(string input)`
This method counts the syllables in a string based on the rules of syllables in the English language.

### Code:
```csharp
public static int SyllableCount(string input)
{
    // Starter code by KeithS on StackExchange.

    // 1
    input = input.ToLower().Trim();
    bool lastWasVowel = false;
    char[] vowels = new[] { 'a', 'e', 'i', 'o', 'u', 'y' };
    int count = 0;

    // 2
    foreach (var c in input)
    {
        if (vowels.Contains(c))
        {
            if (!lastWasVowel) count++;
            lastWasVowel = true;
        }
        else lastWasVowel = false;
    }

    // 3
    if ((input.EndsWith("e") || input.EndsWith("es") || input.EndsWith("ed")) && !input.EndsWith("le")) count--;

    // 4
    return count;
}
```

1. Defines variables and the list of vowels

2. If any letter in the string is a vowel and the previous letter was not, add 1 to the syllable count.

3. If the string ends in "e", "es", "ed", or "le", subtract the syllable count by 1

4. Returns the total syllable count

This method follows the rules of syllables fairly closely, but not perfectly. It will get the number wrong for some strings.