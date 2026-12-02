<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/PSEditionReaderViewController/articleDateFormat",
  "metadataVersion" : "0.1.0",
  "role" : "Instance Property",
  "symbol" : {
    "kind" : "Instance Property",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader29PSEditionReaderViewControllerC17articleDateFormatSSSgvp"
  },
  "title" : "articleDateFormat"
}
-->

# articleDateFormat

The format of the article dates that templated pages show in place of
the `{{{Articles.FormattedDate.N}}}` placeholder.

```
@MainActor var articleDateFormat: String? { get set }
```

## Discussion

A format is plain text mixed with tokens:

- `{DATE:pattern}` gives the date itself, where `pattern` is a Unicode
  date pattern: `{DATE:d MMM yyyy}` renders “22 Sep 2026”.
- `{TIME} {UNIT} {AGO}` gives the time since the date, such as
  “5 hrs ago”. Its words come from the `timestamp` cases of
  ``doc://com.pagesuite.PSReader/documentation/PSReader/LocalizedStringKey``.

When `nil` or empty, the reader uses the format in the app
configuration passed to [`open(edition:openingPage:application:)`](/documentation/PSReader/PSEditionReaderViewController/open(edition:openingPage:application:)),
and without one, the medium date style of the reader’s locale, such
as “Sep 22, 2026”. An article with no creation date shows no date.

Applies to pages loaded after it is set, so set it before opening an
edition.