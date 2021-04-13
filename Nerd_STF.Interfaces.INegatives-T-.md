# The `Nerd_STF.Interfaces.INegatives<T>` interface
This interface is meant to be used for classes or structs that can be negative numbers. It adds 4 new items, `Absolute`, `IsNegative`, `Negative`, and `Positive`

## `Absolute`
This is meant to give a version of the struct/class that has the absolute value of the one it currently is.

### Example:
`5 > 5`
`-5 > 5`

***

## `IsNegative`
This is meant to show if the value of the struct/class is in fact negative or not.

### Example:
`5 > false`
`-5 > true`

***

## `Negative`
This is meant to return a version of the struct/class that is the negative version of a positive struct/class.

### Example:
`5 > -5`
`-5 > -5`

***

## `Positive`
This is meant to return a version of the struct/class that is the positive version of a negative struct/class. Very similar to `Absolute`

### Example:
`5 > 5`
`-5 > 5`