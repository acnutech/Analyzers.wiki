#  ACNU0003: Combine similar method calls found in conditional branches

## Description
Suggests combining repeated method calls where:
- All arguments are **identical except one**
- Calls appear in conditional blocks (`if`/`else` or ternary `?:`)
- The differing argument can be expressed as a conditional expression

## When it triggers
``` csharp
if (condition)
{
  RunMethod(33);
}
else
{
  RunMethod(100);
}
```
Suggested fix:
``` csharp
RunMethod(condition ? 33 : 100);
```
## Ignored cases
- Any branch contains anything else than a single method call.
- Different number of arguments are used.
- Different overloads are called.
- Not the same optional arguments are used.
- All arguments match.
- More than one argument is different.
- Method has no arguments.

