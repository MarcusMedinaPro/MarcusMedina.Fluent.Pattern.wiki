# MarcusMedina.Fluent.Pattern

Fluent string pattern matching and analysis for .NET 10+ — SQL-style `LIKE`/`IN`/`BETWEEN`, fuzzy matching (Levenshtein, Jaro-Winkler, Jaccard), and string type detection (email, URL, IP, GUID, JSON and more).

```bash
dotnet add package MarcusMedina.Fluent.Pattern
```

## Why this exists

> I wanted to simplify pattern matching in C#. String patterns, regex, wildcards — you end up hand-rolling `LIKE`-style comparisons or fuzzy string checks over and over, and it's fiddly to get right every time. This package collects it into one fluent API so you don't have to think about the implementation each time — just `"text".IsLike("pattern%")` and move on.

## Pages

- [Getting Started](Getting-Started) — install and a first pattern match
- [API Overview](API-Overview) — the full extension method surface
- [Advanced Usage](Advanced-Usage) — n-gram size, IsSimilarTo thresholds, and StringType detection order

## Quick Example

```csharp
using MarcusMedina.Fluent.Pattern;

"hello world".IsLike("hello%");               // true
"hello world".LikeContains("world");          // true

"hello".SimilarityTo("hallo");                // ~0.8
"Marcus".JaroWinklerSimilarity("Markus");     // ~0.88

"hej@example.com".DetectStringType();         // StringType.Email
"anna".IsPalindrome();                        // true
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Fluent.Pattern/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Fluent.Pattern)
