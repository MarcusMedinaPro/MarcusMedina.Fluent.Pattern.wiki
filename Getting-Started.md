# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Fluent.Pattern
```

**Requirements:** .NET 10.0+, C# 14.0+

## How it's shaped

Everything lives as extension methods on `string`, in a single namespace: `MarcusMedina.Fluent.Pattern`. There is no builder, no fluent chain object to configure — you call the method you need directly on the string, and most methods take an optional `caseSensitive` parameter (default `false`) so you rarely need to normalise casing yourself first.

The library is split conceptually into four groups, all reachable from the same `using`:

- SQL-style matching (`IsLike`, `In`, `Between`, ...)
- Fuzzy/distance matching (`LevenshteinDistance`, `JaroWinklerSimilarity`, ...)
- Validation and type detection (`IsEmail`, `DetectStringType`, ...)
- Text analysis (`IsPalindrome`, `IsAnagramOf`, `IsPangram`, `PhoneticKey`)

Zero external dependencies — pure .NET under the hood, so it's safe to drop into an existing project without pulling in a dependency tree.

## First example

```csharp
using MarcusMedina.Fluent.Pattern;

// SQL LIKE-style matching, with % and _ wildcards
bool matches = "hello world".IsLike("hello%");   // true

// Fuzzy comparison for near-matches (e.g. user input, typos)
double similarity = "Kalle".SimilarityTo("Kålle"); // ~0.8
bool closeEnough = "Kalle".IsSimilarTo("Kålle", threshold: 0.7); // true

// Detecting what a string actually is
StringType type = "hej@example.com".DetectStringType(); // StringType.Email
```

See [API Overview](API-Overview) for the full method list, or [Advanced Usage](Advanced-Usage) for tuning `JaccardSimilarity`'s n-gram size and how `DetectStringType` resolves ambiguous input.
