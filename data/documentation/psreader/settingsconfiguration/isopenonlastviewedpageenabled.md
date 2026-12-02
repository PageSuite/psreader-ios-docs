<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/SettingsConfiguration/isOpenOnLastViewedPageEnabled",
  "metadataVersion" : "0.1.0",
  "role" : "Instance Property",
  "symbol" : {
    "kind" : "Instance Property",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader21SettingsConfigurationV29isOpenOnLastViewedPageEnabledSbvp"
  },
  "title" : "isOpenOnLastViewedPageEnabled"
}
-->

# isOpenOnLastViewedPageEnabled

Determines whether the open editions on last viewed page option appears in the settings menu.

```
var isOpenOnLastViewedPageEnabled: Bool
```

## Discussion

When set to `false`, this preference is hidden from users and every
edition opens on its first page. When set to `true`, users can toggle
whether editions reopen on the page they last viewed.

> Replica: The legacy replica reader, chosen by
> ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderConfiguration/useLegacyReplicaReader``, always reopens on the
> page last viewed.