There are a few ways to parse an expression from string.

## With FromString

```cs
using AngouriMath;

var expr = MathS.FromString("1 + 1");
```

It will throw an exception if input is bad.

## With implicit cast

```cs
using AngouriMath;

Entity expr = "1 + 1";
```

It will also throw an exception in case of bad input.

## With method Parse

Unlike others, this one won't throw. However, it returns an object which requries validation:

```cs
var expr5 = Parse("a + b").Switch(
    res => res,
    failure => failure.Reason.Switch<object>(
        unknown => throw new("Unknown reason"),
        missingOp => throw new("Missing operator"),
        internalError => throw new("Internal error") 
    )
);
```