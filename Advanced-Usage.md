# Advanced Usage

## `In`/`NotIn` take a sequence, not `params`

`In` and `NotIn` are declared as `In(this string value, IEnumerable<string> values, bool caseSensitive = false)` — there's no `params` overload, so you can't call `"apple".In("apple", "banana")` directly. Pass a collection:

```csharp
"apple".In(["apple", "banana", "cherry"]);        // true — collection expression
"grape".NotIn(new[] { "apple", "banana" });        // true
```

## Tuning `JaccardSimilarity`'s n-gram size

`JaccardSimilarity(other, nGramSize = 2, caseSensitive = false)` compares strings by the overlap of their n-grams (substrings of length `nGramSize`). The default of 2 (bigrams) works well for short words; a larger `nGramSize` makes the comparison stricter and more sensitive to word order:

```csharp
"hello".JaccardSimilarity("hallo");           // bigrams, default
"hello".JaccardSimilarity("hallo", nGramSize: 3);  // trigrams — fewer overlaps, lower score
```

## Choosing a fuzzy-match threshold

`IsSimilarTo(other, threshold = 0.7, caseSensitive = false)` wraps `SimilarityTo` (which is Levenshtein-based). The default `0.7` is a reasonable general-purpose cutoff, but for short strings (like single words or codes) even a couple of character edits can drop the score well below that — tune the threshold to your data:

```csharp
"Kalle".IsSimilarTo("Kålle");                       // true, default 0.7
"Kalle".IsSimilarTo("Kalle2", threshold: 0.5);       // looser match for short strings
```

For names specifically, `JaroWinklerSimilarity` tends to behave better than plain Levenshtein similarity since it rewards a shared prefix.

## `HammingDistance` requires equal length

Unlike the other distance methods, `HammingDistance` throws `ArgumentException` if the two strings differ in length — it only makes sense as a position-by-position comparison:

```csharp
"karolin".HammingDistance("kathrin");  // 3
"abc".HammingDistance("ab");           // throws ArgumentException
```

## `DetectStringType` check order matters

`DetectStringType()` runs its checks in a fixed order, which resolves ambiguity between formats that could otherwise overlap: `Guid` → `Number` → `IpAddress`/`SubnetMask` → `MacAddress` → `Email` → `Url` → `WindowsPath`/`FilePath` → `Xml` → `Json` → `Sql`, falling back to `PlainText`. Notably, every valid subnet mask is also a valid IP address, so `SubnetMask` is only returned when the IP-address check *and* the subnet-specific pattern both match — otherwise it's classified as `IpAddress`.

## Swedish-aware pangrams and phonetics

`IsPangram(includeSwedish = false)` and `PhoneticKey()` both understand å/ä/ö. Pass `includeSwedish: true` to `IsPangram` to require the Swedish alphabet (29 letters) instead of the English one (26):

```csharp
"Flygande bäckasiner söka hwila på mjuka tuvor".IsPangram(includeSwedish: true);
```

`PhoneticKey()` is always Swedish-aware (å/ä/ö map alongside a/o/e), so `"Kalle".PhoneticKey() == "Kålle".PhoneticKey()`.
