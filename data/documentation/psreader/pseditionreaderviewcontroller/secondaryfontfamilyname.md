<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/PSEditionReaderViewController/secondaryFontFamilyName",
  "metadataVersion" : "0.1.0",
  "role" : "Instance Property",
  "symbol" : {
    "kind" : "Instance Property",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader29PSEditionReaderViewControllerC23secondaryFontFamilyNameSSSgvp"
  },
  "title" : "secondaryFontFamilyName"
}
-->

# secondaryFontFamilyName

The font family name templated pages get in place of the
`{{{Theme.SecondaryFont}}}` placeholder.

```
@MainActor var secondaryFontFamilyName: String? { get set }
```

## Discussion

It follows the same rules as [`primaryFontFamilyName`](/documentation/PSReader/PSEditionReaderViewController/primaryFontFamilyName), falling back
to the secondary font of the app configuration’s theme.