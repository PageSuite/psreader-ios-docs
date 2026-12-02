<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/ReaderConfiguration/articleCloseDestination",
  "metadataVersion" : "0.1.0",
  "role" : "Instance Property",
  "symbol" : {
    "kind" : "Instance Property",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader19ReaderConfigurationV23articleCloseDestinationAA07ArticleeF0Ovp"
  },
  "title" : "articleCloseDestination"
}
-->

# articleCloseDestination

Where closing an article returns the reader.

```
var articleCloseDestination: ArticleCloseDestination
```

## Discussion

Defaults to [`ArticleCloseDestination.articlePage`](/documentation/PSReader/ArticleCloseDestination/articlePage). The legacy
replica reader always returns to the page the article starts on.