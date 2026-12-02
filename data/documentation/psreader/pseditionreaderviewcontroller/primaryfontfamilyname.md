<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/PSEditionReaderViewController/primaryFontFamilyName",
  "metadataVersion" : "0.1.0",
  "role" : "Instance Property",
  "symbol" : {
    "kind" : "Instance Property",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader29PSEditionReaderViewControllerC21primaryFontFamilyNameSSSgvp"
  },
  "title" : "primaryFontFamilyName"
}
-->

# primaryFontFamilyName

The font family name templated pages get in place of the
`{{{Theme.PrimaryFont}}}` placeholder, such as `"Merriweather"`.

```
@MainActor var primaryFontFamilyName: String? { get set }
```

## Discussion

The reader writes the name into the page as you give it, with no
quotes and no fallback fonts. The page’s template supplies the CSS
around the placeholder and loads the font.

When `nil` or empty, the reader uses the primary font of the theme in
the app configuration passed to
[`open(edition:openingPage:application:)`](/documentation/PSReader/PSEditionReaderViewController/open(edition:openingPage:application:)), and without one, replaces
the placeholder with nothing, so the template’s own fallback fonts
apply.

Applies to pages loaded after it is set, so set it before opening an
edition.