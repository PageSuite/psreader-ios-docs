<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/ReaderConfiguration/articleDateFormat",
  "metadataVersion" : "0.1.0",
  "role" : "Instance Property",
  "symbol" : {
    "kind" : "Instance Property",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader19ReaderConfigurationV17articleDateFormatSSSgvp"
  },
  "title" : "articleDateFormat"
}
-->

# articleDateFormat

The format of the article dates that templated pages show in place of
the `{{{Articles.FormattedDate.N}}}` placeholder, such as
`{DATE:d MMM yyyy}` for “22 Sep 2026”.

```
var articleDateFormat: String?
```

## Discussion

When `nil` or empty, the reader uses the format in
[`remoteConfig`](/documentation/PSReader/GlobalConfiguration/remoteConfig), and without one, the medium date
style of the reader’s locale. See
[`articleDateFormat`](/documentation/PSReader/PSEditionReaderViewController/articleDateFormat) for the tokens a
format can use.