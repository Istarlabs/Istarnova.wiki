# Features

What each package holds, by area. Examples are on [[Examples]].

## Extensions

- **StringExtensions** — URL conversion, data-URL handling, shortening, joining (`JoinBy`)
- **DateTimeExtensions** — age, date arithmetic, period helpers
- **NumberExtensions** — numeric conversions and formatting
- **ColorExtensions** — colour utilities
- **ByteExtensions** — Base45 encoding and data URLs, with the media type read from the bytes
- **ObjectExtensions** — general conversions

## Source generators

See [[Source generators|Source-generators]].

## Data export (`Istarnova.Export`)

- **FileExporter** — Excel (`.xlsx`, via ClosedXML) and CSV (via CsvHelper, UTF-8 without BOM, RFC 4180
  line endings), async, with a chosen separator
- CSV cells that start with `=`, `+`, `-` or `@` get a leading `'` in the header and in text columns, so
  a spreadsheet app does not run them as a formula. Numbers, dates, enums and GUIDs are left alone, so
  `-5` stays a number.

## Collections

- **ArrayExtensions**, **CollectionExtensions**, **LinqExtensions**
- **HtmlAttributesDictionary** — a dictionary made for HTML attributes

## Comparing and sorting

- **AlphanumComparator** — natural order, so `file2` sorts before `file10`; span-based
- **RangeExtensions** — range utilities

## Security

- **ClaimsPrincipalExtensions** — claims access, localized
- **ClaimTypesConstants** — the standard claim types as constants
- **StringCrypter** — AES string encryption

## UI

- **BootstrapColors** — the theme colours as `System.Drawing.Color` and as HTML hex strings
- **FontAwesome icons** — solid and brands, as char codes and strings
- **ImageMagicNumbers** — identify an image format from its first bytes

## Text

- **JsonHelper** with **DateFormatConverter** and **JsonStringEnumMemberConverter**
  (`[EnumMember]`-aware serialisation)
- **RegularExpressions** — common patterns, `GeneratedRegex`-backed
- **InvalidXmlCharacterValidator** — find and strip characters XML cannot carry

## Globalization

- **LocalizedTimeSpan** — a TimeSpan in words
- **EnumEx\<T\>** — reflection-based enum helpers, kept for callers that need them at runtime;
  for anything compile-time reachable, `[EnumExtras]` ([[Source generators|Source-generators]]) is the faster path
- Resources in English (default), German, Spanish, French, Italian, Japanese, Polish, Portuguese (Portugal), Turkish and
  Ukrainian (`ja-JP` in the older areas, the neutral `ja` in the newer ones)

## Compression and IO

- **ZipCreator** — ZIP archives through the native .NET APIs
- **MimeFileType** — MIME types as an enum, with generated extensions
- **ByteUnitConverter** — byte sizes both ways, see [[Examples]]

## Encoding

- **Base45** — encoding/decoding, as used by the EU Digital COVID Certificate
- **EnumKeyValue** — a key/value pair for enum values

## Mathematics

- **MathCompare** — tolerant floating-point comparison
