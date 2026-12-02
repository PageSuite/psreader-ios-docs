<!--
{
  "availability" : [

  ],
  "documentType" : "symbol",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/LegacyImageResourceName",
  "metadataVersion" : "0.1.0",
  "role" : "Enumeration",
  "symbol" : {
    "kind" : "Enumeration",
    "modules" : [
      "PSReader"
    ],
    "preciseIdentifier" : "s:8PSReader23LegacyImageResourceNameO"
  },
  "title" : "LegacyImageResourceName"
}
-->

# LegacyImageResourceName

Enumeration of asset identifiers used specifically by the legacy reader.

```
enum LegacyImageResourceName
```

## Overview

Implement `AssetDelegate` to provide custom assets, replacing the legacy reader’s default images.

## Topics

### Getting the Built-In Image

[`defaultImage()`](/documentation/PSReader/LegacyImageResourceName/defaultImage())

Returns the UIImage associated with the legacy asset name.

### Reader Navigation Bar

[`LegacyImageResourceName.readerBack`](/documentation/PSReader/LegacyImageResourceName/readerBack)

The back button that closes the reader.

[`LegacyImageResourceName.pageBrowserInactive`](/documentation/PSReader/LegacyImageResourceName/pageBrowserInactive)

The page browser button while the page browser is closed.

[`LegacyImageResourceName.pageBrowserActive`](/documentation/PSReader/LegacyImageResourceName/pageBrowserActive)

The page browser button while the page browser is open.

[`LegacyImageResourceName.share`](/documentation/PSReader/LegacyImageResourceName/share)

The share button.

[`LegacyImageResourceName.print`](/documentation/PSReader/LegacyImageResourceName/print)

The print button.

[`LegacyImageResourceName.bookmarkInactive`](/documentation/PSReader/LegacyImageResourceName/bookmarkInactive)

The bookmark button when the current page or article isn’t
bookmarked.

[`LegacyImageResourceName.bookmarkActive`](/documentation/PSReader/LegacyImageResourceName/bookmarkActive)

The bookmark button when the current page or article is bookmarked.

[`LegacyImageResourceName.singlePageMode`](/documentation/PSReader/LegacyImageResourceName/singlePageMode)

The page-mode button while the reader shows double-page spreads;
tapping it switches to single pages.

[`LegacyImageResourceName.doublePageMode`](/documentation/PSReader/LegacyImageResourceName/doublePageMode)

The page-mode button while the reader shows single pages; tapping it
switches to double-page spreads.

[`LegacyImageResourceName.puzzle`](/documentation/PSReader/LegacyImageResourceName/puzzle)

The puzzles button.

[`LegacyImageResourceName.showNavigationBar`](/documentation/PSReader/LegacyImageResourceName/showNavigationBar)

The expand button, which hides the navigation bars to show pages full
screen.

### Article Navigation Bar

[`LegacyImageResourceName.articlePopOverBack`](/documentation/PSReader/LegacyImageResourceName/articlePopOverBack)

The close button in the navigation bar of an article opened from a
page.

[`LegacyImageResourceName.textSizeInactive`](/documentation/PSReader/LegacyImageResourceName/textSizeInactive)

The text size button while the text size controls are closed.

[`LegacyImageResourceName.textSizeActive`](/documentation/PSReader/LegacyImageResourceName/textSizeActive)

The text size button in an article’s navigation bar while the text
size controls are open.

[`LegacyImageResourceName.textToSpeechInactive`](/documentation/PSReader/LegacyImageResourceName/textToSpeechInactive)

The text-to-speech button while the text-to-speech controls are
closed.

[`LegacyImageResourceName.textToSpeechActive`](/documentation/PSReader/LegacyImageResourceName/textToSpeechActive)

The text-to-speech button in an article’s navigation bar while the
text-to-speech controls are open.

[`LegacyImageResourceName.exitFullScreen`](/documentation/PSReader/LegacyImageResourceName/exitFullScreen)

The button that leaves full screen and shows the navigation bars
again.

### Text Size and Text-to-Speech Controls

[`LegacyImageResourceName.textSizeSmaller`](/documentation/PSReader/LegacyImageResourceName/textSizeSmaller)

The small-text end of the text size slider.

[`LegacyImageResourceName.textSizeLarger`](/documentation/PSReader/LegacyImageResourceName/textSizeLarger)

The large-text end of the text size slider.

[`LegacyImageResourceName.textToSpeechPlay`](/documentation/PSReader/LegacyImageResourceName/textToSpeechPlay)

The play button of the text-to-speech controls.

[`LegacyImageResourceName.textToSpeechPause`](/documentation/PSReader/LegacyImageResourceName/textToSpeechPause)

The pause button of the text-to-speech controls.

[`LegacyImageResourceName.textToSpeechDownload`](/documentation/PSReader/LegacyImageResourceName/textToSpeechDownload)

The download button of the text-to-speech controls.

[`LegacyImageResourceName.textToSpeechDelete`](/documentation/PSReader/LegacyImageResourceName/textToSpeechDelete)

The delete-download button of the text-to-speech controls.

### Bottom Navigation Bar and Page Browser

[`LegacyImageResourceName.nextPage`](/documentation/PSReader/LegacyImageResourceName/nextPage)

The next-page arrow in the bottom navigation bar.

[`LegacyImageResourceName.previousPage`](/documentation/PSReader/LegacyImageResourceName/previousPage)

The previous-page arrow in the bottom navigation bar.

[`LegacyImageResourceName.frontPage`](/documentation/PSReader/LegacyImageResourceName/frontPage)

The front page button of the page browser.

[`LegacyImageResourceName.backPage`](/documentation/PSReader/LegacyImageResourceName/backPage)

The back page button of the page browser.

[`LegacyImageResourceName.deleteArticle`](/documentation/PSReader/LegacyImageResourceName/deleteArticle)

The delete button on a bookmarked article in the page browser.

### Web Pages

[`LegacyImageResourceName.webClose`](/documentation/PSReader/LegacyImageResourceName/webClose)

The close button of a web page opened from an article.

[`LegacyImageResourceName.webBack`](/documentation/PSReader/LegacyImageResourceName/webBack)

The back button of a web page opened from an article.

[`LegacyImageResourceName.webForward`](/documentation/PSReader/LegacyImageResourceName/webForward)

The forward button of a web page opened from an article.

