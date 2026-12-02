<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/ImageResourceName",
  "metadataVersion" : "0.1.0",
  "role" : "Enumeration",
  "symbol" : {
    "kind" : "Enumeration",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader17ImageResourceNameO"
  },
  "title" : "ImageResourceName"
}
-->

# ImageResourceName

An enumeration of asset identifiers used by the SDK’s UI components.

```
enum ImageResourceName
```

## Overview

Each case represents a customizable icon or image in the SDK. Implement
[`AssetDelegate`](/documentation/PSReader/AssetDelegate) to override any of these defaults with your own assets.
Call [`defaultImage()`](/documentation/PSReader/ImageResourceName/defaultImage()) on any case to retrieve the SDK’s built-in image.

> SeeAlso: <doc://com.pagesuite.PSReader/documentation/PSReader/Theming>

> SeeAlso: ``doc://com.pagesuite.PSReader/documentation/PSReader/AssetDelegate``

## Topics

### Getting the Built-In Image

[`defaultImage()`](/documentation/PSReader/ImageResourceName/defaultImage())

Returns the SDK’s built-in image for the asset.

### Reader Navigation Bar

[`ImageResourceName.dismiss`](/documentation/PSReader/ImageResourceName/dismiss)

Back/dismiss button in the reader navigation bar.

[`ImageResourceName.dismissGlass`](/documentation/PSReader/ImageResourceName/dismissGlass)

Back/dismiss button styled for Liquid Glass navigation bars (iOS 26+).

[`ImageResourceName.dismissArticle`](/documentation/PSReader/ImageResourceName/dismissArticle)

Close button shown when dismissing an article popover back to the PDF
page, and on the comments tooltip.

[`ImageResourceName.contents`](/documentation/PSReader/ImageResourceName/contents)

Contents button in the reader navigation bar where the system places
a vertical bar, such as on iPhone Duo. Elsewhere, or if this is
`nil`, the button shows its text.

[`ImageResourceName.editions`](/documentation/PSReader/ImageResourceName/editions)

Editions button in the reader navigation bar where the system places
a vertical bar, such as on iPhone Duo. Elsewhere, or if this is
`nil`, the button shows its text.

[`ImageResourceName.bookmarks`](/documentation/PSReader/ImageResourceName/bookmarks)

Bookmarks button in the bookmarks reader’s navigation bar where the
system places a vertical bar, such as on iPhone Duo. Elsewhere, or if
this is `nil`, the button shows its text.

[`ImageResourceName.listen`](/documentation/PSReader/ImageResourceName/listen)

Text-to-speech listen button in the reader navigation bar.

[`ImageResourceName.share`](/documentation/PSReader/ImageResourceName/share)

Share button in the reader navigation bar.

[`ImageResourceName.bookmark`](/documentation/PSReader/ImageResourceName/bookmark)

Inactive bookmark icon indicating the current page is not bookmarked.

[`ImageResourceName.bookmarked`](/documentation/PSReader/ImageResourceName/bookmarked)

Active bookmark icon indicating the current page is bookmarked, also
used for the remove-bookmark buttons in the bookmarks list.

[`ImageResourceName.settings`](/documentation/PSReader/ImageResourceName/settings)

Reader settings button in the navigation bar.

### Reader Settings Menu

[`ImageResourceName.textSize`](/documentation/PSReader/ImageResourceName/textSize)

Text size adjustment button in the reader navigation bar.

[`ImageResourceName.search`](/documentation/PSReader/ImageResourceName/search)

Search icon in the reader settings menu and the search field.

[`ImageResourceName.onboarding`](/documentation/PSReader/ImageResourceName/onboarding)

Icon of the reader settings menu row that replays the onboarding
walkthrough.

[`ImageResourceName.settingsReader`](/documentation/PSReader/ImageResourceName/settingsReader)

Reader/edition icon in the reader settings menu.

[`ImageResourceName.fitToWidth`](/documentation/PSReader/ImageResourceName/fitToWidth)

Toggle button for switching to fit-to-width page display mode.

[`ImageResourceName.doublePageMode`](/documentation/PSReader/ImageResourceName/doublePageMode)

Toggle button for switching to double page spread mode.

[`ImageResourceName.settingsDataUsage`](/documentation/PSReader/ImageResourceName/settingsDataUsage)

Data usage icon in the reader settings menu.

[`ImageResourceName.download`](/documentation/PSReader/ImageResourceName/download)

Download icon on the download rows of the reader’s Data Settings
screen and in the download animation.

[`ImageResourceName.deleteData`](/documentation/PSReader/ImageResourceName/deleteData)

Delete icon used for clearing edition data in the settings menu and
in the download animation.

### Content Browser

[`ImageResourceName.comment`](/documentation/PSReader/ImageResourceName/comment)

Comment icon in content browser.

[`ImageResourceName.trending`](/documentation/PSReader/ImageResourceName/trending)

Trending comment icon in content browser.

### Audio Overlay

[`ImageResourceName.play`](/documentation/PSReader/ImageResourceName/play)

Play button for audio playback controls.

[`ImageResourceName.pause`](/documentation/PSReader/ImageResourceName/pause)

Pause button for audio playback controls.

[`ImageResourceName.goBackward15`](/documentation/PSReader/ImageResourceName/goBackward15)

Skip backward 15 seconds button in the audio playback overlay.

[`ImageResourceName.goForward15`](/documentation/PSReader/ImageResourceName/goForward15)

Skip forward 15 seconds button in the audio playback overlay.

### Archive Date Picker

[`ImageResourceName.calendar`](/documentation/PSReader/ImageResourceName/calendar)

Calendar icon used in the archive date picker.

[`ImageResourceName.dropdown`](/documentation/PSReader/ImageResourceName/dropdown)

Dropdown chevron on the search publications button and the archive
date picker.

### Search and Bookmarks

[`ImageResourceName.closeButton`](/documentation/PSReader/ImageResourceName/closeButton)

Close button of the search screen and the edition splash screen.

[`ImageResourceName.checkmark`](/documentation/PSReader/ImageResourceName/checkmark)

Selected option in the bookmarks sort menu.

[`ImageResourceName.trash`](/documentation/PSReader/ImageResourceName/trash)

Delete-all option in the bookmarks menu.

### Page Browser

[`ImageResourceName.frontPage`](/documentation/PSReader/ImageResourceName/frontPage)

Front page button of the page browser.

[`ImageResourceName.backPage`](/documentation/PSReader/ImageResourceName/backPage)

Back page button of the page browser.

### Viewers and Sharing

[`ImageResourceName.closeViewer`](/documentation/PSReader/ImageResourceName/closeViewer)

Close button of the image gallery and of web pages opened from links.

[`ImageResourceName.videoPlay`](/documentation/PSReader/ImageResourceName/videoPlay)

Play overlay on videos in the image gallery.

[`ImageResourceName.print`](/documentation/PSReader/ImageResourceName/print)

Print row of the reader settings menu and the share sheet’s print
action.

[`ImageResourceName.disclosure`](/documentation/PSReader/ImageResourceName/disclosure)

Disclosure chevron on the rows of the reader settings menu.

### Loading Errors

[`ImageResourceName.retry`](/documentation/PSReader/ImageResourceName/retry)

Retry button when an edition fails to load.

[`ImageResourceName.refresh`](/documentation/PSReader/ImageResourceName/refresh)

Refresh image when an edition’s splash or a page fails to load.

[`ImageResourceName.pageNotFound`](/documentation/PSReader/ImageResourceName/pageNotFound)

Image shown when a page can’t be found.

[`ImageResourceName.genericError`](/documentation/PSReader/ImageResourceName/genericError)

Image shown for a general loading error.

[`ImageResourceName.offline`](/documentation/PSReader/ImageResourceName/offline)

Image shown when a loading error is caused by being offline.

