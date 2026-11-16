# Examples

## Strings

```csharp
using Istarnova.Extensions;

Uri uri = "https://example.com".AsUri();
string shortened = longText.DisplayShortText(50);
byte[] imageBytes = "data:image/png;base64,iVBORw0KG...".ToBytes();
```

## File export with the source generator

```csharp
using Istarnova.Data.FileExporter;
using Istarnova.SourceGenerator.Attributes.Data.FileExporter;

[FileExportable]
public class Person
{
    [ColumnHeader("Name")]
    public string Name { get; set; }

    [ColumnHeader("Age")]
    public int Age { get; set; }
}

var data = new List<Person>
{
    new() { Name = "Max", Age = 30 },
    new() { Name = "Anna", Age = 25 },
};

byte[] excelFile = await FileExporter.ExportToExcelAsync(data);
byte[] csvFile = await FileExporter.ExportToCsvAsync(data, CsvSeparator.Semicolon);

// Adds the extension itself: report.xlsx without a separator, report.csv with one (.tsv for Tab)
await FileExporter.SaveToFileAsync(data, "report", CsvSeparator.Semicolon);
```

## Byte sizes, read and written

```csharp
using Istarnova.Units;

var size = ByteUnitConverter.Parse("1.5 GiB", CultureInfo.InvariantCulture);
size.TotalBytes;    // 1610612736
size.ToString();    // "1.50 GiB" - the largest unit the value fills

ByteUnitConverter.TryParse(userInput, CultureInfo.InvariantCulture, out var parsed);
```

Unit symbols are case-insensitive and cover both families: decimal (`KB`, `MB`, `GB`, …) and binary
(`KiB`, `MiB`, `GiB`, …). A bare number is read as bytes. The type implements `ISpanParsable<T>`, so it
also works wherever the BCL asks for one.

**Pass a format provider for text that is not user input.** The numeric part goes through
`double.TryParse` with the provider given, defaulting to `CurrentCulture` — so `"1.5 GB"` is one and a
half gigabytes under `en-US` and fifteen under `de-DE`, where the dot groups thousands. Configuration
files, protocols and test data want `CultureInfo.InvariantCulture`; only something a person typed into
this machine wants the current culture.

## Natural sorting

```csharp
using Istarnova.Generics.Comparer;

var files = new[] { "file10.txt", "file2.txt", "file1.txt" };
Array.Sort(files, AlphanumComparator.Instance);
// ["file1.txt", "file2.txt", "file10.txt"]
```

## Bootstrap colours

```csharp
using System.Drawing;
using Istarnova.Drawing.Bootstrap;

Color primary = BootstrapColors.BootstrapPrimary;
string danger = BootstrapColors.BootstrapDangerHtml;  // "#E74C3C"
```

## Base45

```csharp
using Istarnova.Common;
using Istarnova.Extensions;

string encoded = "Hello World"u8.ToArray().ToBase45();
byte[] decoded = Base45.Decode(encoded);
```
