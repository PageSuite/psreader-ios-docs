<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/ReaderConfiguration/primaryFontFamilyName",
  "metadataVersion" : "0.1.0",
  "role" : "Instance Property",
  "symbol" : {
    "kind" : "Instance Property",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader19ReaderConfigurationV21primaryFontFamilyNameSSSgvp"
  },
  "title" : "primaryFontFamilyName"
}
-->

# primaryFontFamilyName

The font family name templated pages get in place of the
`{{{Theme.PrimaryFont}}}` placeholder, such as `"Merriweather"`.

```
var primaryFontFamilyName: String?
```

## Discussion

This is separate from [`primaryFont`](/documentation/PSReader/ReaderConfiguration/primaryFont), which styles the reader’s own
interface. When `nil` or empty, the reader uses the primary font of
the theme in [`remoteConfig`](/documentation/PSReader/GlobalConfiguration/remoteConfig), and without one,
replaces the placeholder with nothing. See
[`primaryFontFamilyName`](/documentation/PSReader/PSEditionReaderViewController/primaryFontFamilyName).