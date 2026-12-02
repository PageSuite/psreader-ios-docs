<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/ArticleCloseDestination/openingPage",
  "metadataVersion" : "0.1.0",
  "role" : "Case",
  "symbol" : {
    "kind" : "Case",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader23ArticleCloseDestinationO11openingPageyA2CmF"
  },
  "title" : "ArticleCloseDestination.openingPage"
}
-->

# ArticleCloseDestination.openingPage

The page the reader was on before opening an article.

```
case openingPage
```

## Discussion

Closing returns there even after swiping to other articles. An
article opened directly, such as from a bookmark or search, has no
such page and closes as [`ArticleCloseDestination.articlePage`](/documentation/PSReader/ArticleCloseDestination/articlePage) does.