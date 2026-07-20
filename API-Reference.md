# API Reference

Namespace: `MarcusMedina.Fluent.Pattern`
All methods are extensions on `string`. Most accept an optional `caseSensitive` parameter (default `false`).

## SQL-style Matching

| Method | Description |
|--------|-------------|
| `IsLike(pattern, caseSensitive = false)` | SQL `LIKE` matching with `%` (any run of characters) and `_` (single character) wildcards |
| `IsNotLike(pattern, caseSensitive = false)` | Negation of `IsLike` |
| `LikeContains(searchTerm, caseSensitive = false)` | Shorthand for `LIKE '%searchTerm%'` |
| `LikeStartsWith(prefix, caseSensitive = false)` | Shorthand for `LIKE 'prefix%'` |
| `LikeEndsWith(suffix, caseSensitive = false)` | Shorthand for `LIKE '%suffix'` |
| `In(values, caseSensitive = false)` | SQL `IN` — true if the string matches any value in the sequence |
| `NotIn(values, caseSensitive = false)` | SQL `NOT IN` — negation of `In` |
| `Between(start, end, caseSensitive = false)` | SQL `BETWEEN` — ordinal range comparison |

## Fuzzy / Distance Matching

| Method | Description |
|--------|-------------|
| `LevenshteinDistance(other, caseSensitive = false)` | Edit distance — minimum inserts/deletes/substitutions to transform one string into the other |
| `DamerauLevenshteinDistance(other, caseSensitive = false)` | Levenshtein distance plus adjacent-character transpositions |
| `HammingDistance(other, caseSensitive = false)` | Position-by-position character difference (strings must be the same length) |
| `JaccardSimilarity(other, nGramSize = 2, caseSensitive = false)` | Set similarity based on shared n-grams |
| `JaroWinklerSimilarity(other, caseSensitive = false)` | Similarity score tuned for short strings such as names |
| `SimilarityTo(other, caseSensitive = false)` | Normalised similarity score (0.0–1.0), based on Levenshtein distance |
| `IsSimilarTo(other, threshold = 0.7, caseSensitive = false)` | `true` if `SimilarityTo` meets or exceeds the threshold |
| `LongestCommonSubstring(other, caseSensitive = false)` | Returns the longest substring shared by both strings |

## Validation & Type Detection

| Method | Description |
|--------|-------------|
| `IsEmail()` | Basic email address format validation |
| `IsUrl()` | Validates `http://`, `https://`, or `ftp://` URLs |
| `IsIpAddress()` | Validates IPv4 and IPv6 addresses |
| `DetectStringType()` | Inspects the string and returns the matching `StringType` value |

## Text Analysis

| Method | Description |
|--------|-------------|
| `IsPalindrome(ignoreWhitespace = false)` | `true` if the string reads the same forwards and backwards |
| `IsAnagramOf(other, caseSensitive = false)` | `true` if both strings contain the same characters in a different order |
| `IsPangram(includeSwedish = false)` | `true` if the string contains every letter of the alphabet (optionally including å/ä/ö) |
| `PhoneticKey()` | Returns a Soundex-inspired phonetic encoding of the string |

## `StringType` Enum

Returned by `DetectStringType()`.

| Value | Detects |
|-------|---------|
| `PlainText` | Unrecognised format |
| `Email` | `user@domain.tld` |
| `Url` | `http://`, `https://`, `ftp://` |
| `FilePath` | Unix-style paths (`/...`) |
| `WindowsPath` | Windows paths (`C:\...`, `\\server\...`) |
| `IpAddress` | IPv4/IPv6 |
| `SubnetMask` | `255.255.255.0`-style masks |
| `MacAddress` | `AA:BB:CC:DD:EE:FF` |
| `Json` | `{...}` or `[...]` |
| `Xml` | `<...>` |
| `Number` | Integers and decimals |
| `Guid` | UUIDs, with or without dashes/braces |
| `Sql` | SQL statements (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, ...) |
