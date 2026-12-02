<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/SettingsConfiguration/menuOrder",
  "metadataVersion" : "0.1.0",
  "role" : "Instance Property",
  "symbol" : {
    "kind" : "Instance Property",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader21SettingsConfigurationV9menuOrderSayAC10BuiltInRowOGSgvp"
  },
  "title" : "menuOrder"
}
-->

# menuOrder

The built-in rows’ order on each screen: listed rows first, the rest after in the default
order (`nil` keeps the default). It never adds a row the reader doesn’t offer, and
[`additionalItems`](/documentation/PSReader/SettingsConfiguration/additionalItems) always come last.

```
var menuOrder: [BuiltInRow]?
```