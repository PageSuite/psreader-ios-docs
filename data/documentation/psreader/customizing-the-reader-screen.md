<!--
{
  "documentType" : "article",
  "framework" : "PSReader",
  "identifier" : "/documentation/PSReader/Customizing-the-Reader-Screen",
  "metadataVersion" : "0.1.0",
  "role" : "collectionGroup",
  "title" : "Customizing the Reader Screen"
}
-->

# Customizing the Reader Screen

Configure the prebuilt reader’s navigation bar, content browser, splash screen, and settings menu, and add rows of your own.

## Overview

The prebuilt reader screen opens whenever the user picks an edition in
the carousel or a prebuilt screen, and whenever you present a
[`FeedReaderViewController`](/documentation/PSReader/FeedReaderViewController). A [`ReaderConfiguration`](/documentation/PSReader/ReaderConfiguration) sets up all of it.
Create one from your global configuration, change what you need, and give
it to whatever opens the reader:

```swift
var readerConfig = ReaderConfiguration(globalConfig: globalConfig)
readerConfig.backgroundColor = .black
readerConfig.navigationBar.itemSelectedBackgroundColor = .systemRed
readerConfig.settings.isDoublePageEnabled = false

var archiveConfig = ArchiveConfiguration(globalConfig: globalConfig)
archiveConfig.readerConfig = readerConfig
```

Building your own reader screen? See [Hosting the Reader](/documentation/PSReader/Hosting-the-Reader).

**iPhone:**

![The prebuilt reader showing a classic PDF edition, with callouts naming the navigation bar items.](images/com.pagesuite.PSReader/reader-classic-pdf-annotated~dark@2x.png)

**iPad:**

![The prebuilt reader showing a classic PDF edition, with callouts naming the navigation bar items.](images/com.pagesuite.PSReader/reader-classic-pdf-ipad-annotated~dark@2x.png)

The screen shows the edition’s pages with a navigation bar on top. From
the bar, the user opens the content browser to jump between sections,
pages, and articles, and the settings menu for their reading
preferences. A splash screen covers the wait while an edition loads.

Archive, bookmarks, and downloads configurations each carry a reader
configuration at `readerConfig`, and [`FeedReaderViewController`](/documentation/PSReader/FeedReaderViewController) takes one
as `readerConfig`. To give every reader the same settings, share one
configuration between them; see
[Sharing One Reader Configuration](/documentation/PSReader/Configuring-the-Prebuilt-UI#Sharing-One-Reader-Configuration).

## The Navigation Bar

From the leading edge, the navigation bar holds a close button and a
Contents button, which opens the content browser. The trailing edge holds
Listen, Share, Bookmark, and Settings buttons. Some appear only when they
apply to the current page:

- **Listen** appears when your ``doc://com.pagesuite.PSReader/documentation/PSReader/AudioDelegate`` says the page can be read
  aloud. Without one, it never appears. See <doc://com.pagesuite.PSReader/documentation/PSReader/Text-to-Speech>.
- **Share** appears when your ``doc://com.pagesuite.PSReader/documentation/PSReader/ShareDelegate`` says the page can be
  shared. See <doc://com.pagesuite.PSReader/documentation/PSReader/Sharing>.
- **Bookmark** appears on pages that can be bookmarked, filled in when the
  page already is.

[`ReaderNavigationBarConfiguration`](/documentation/PSReader/ReaderNavigationBarConfiguration), at
[`navigationBar`](/documentation/PSReader/ReaderConfiguration/navigationBar), styles the buttons: their label
font, background and foreground colors in the normal and selected states,
and the divider beneath the bar. By default the bar hides as the user
scrolls down through an article and returns when they scroll up; set
[`hidesBarsOnSwipe`](/documentation/PSReader/ReaderNavigationBarConfiguration/hidesBarsOnSwipe) to `false` to keep it
in place:

```swift
readerConfig.navigationBar.itemLabelFont = UIFont(name: "Georgia", size: 14)!
readerConfig.navigationBar.hidesBarsOnSwipe = false
```

The buttons’ icons come from the [`AssetDelegate`](/documentation/PSReader/AssetDelegate). Returning `nil` for a
button’s icon removes the button, which is how you drop the bookmark
button from an app without bookmarks, for example. See
[Icons](/documentation/PSReader/Theming#Icons).

## The Onboarding Walkthrough

The reader introduces its controls with a sequence of tooltips, one per
control on screen, left to right across the navigation bar: Contents,
Listen, Share, Bookmark, then Settings, and last the comment bar along
the bottom of an article. It runs twice on a device: the first time the
reader opens on a page, for the edition view, and again the first time
an article is on screen, for the article view, which adds Listen and the
comment bar. Each tooltip points at its control and shows a short label,
a title, body text, progress dots, a Next button, and a close button.
Next moves to the following tooltip, the last tooltip’s button, Done,
finishes the walkthrough, and the close button or a tap outside the
tooltip ends it early. Once a view’s walkthrough has appeared, it doesn’t
appear on the device again, even if the user leaves part-way. Controls the
reader isn’t showing are skipped: buttons without an icon from the
[`AssetDelegate`](/documentation/PSReader/AssetDelegate), Listen, Share, and Bookmark on pages that can’t be
listened to, shared, or bookmarked, and the comment bar on pages without
commenting.

If the reader also asks whether to download editions while reading (see
[Downloads and Offline Reading](/documentation/PSReader/Downloads-and-Offline-Reading)), the walkthrough waits for the
answer.

[`ReaderOnboardingConfiguration`](/documentation/PSReader/ReaderOnboardingConfiguration), at [`onboarding`](/documentation/PSReader/ReaderConfiguration/onboarding),
turns the walkthrough off, replaces its text, and styles the tooltips.
Every string has a default that translations in your app can change like
the SDK’s other strings (see [Localization](/documentation/PSReader/Localization)). Set a string in the
configuration to replace the default outright, for example with wording
from your server:

```swift
readerConfig.onboarding.eyebrow = "WELCOME TO THE E-EDITION"
readerConfig.onboarding.contents = .init(
    title: "Jump around",
    body: "Browse sections, pages, and articles from here."
)
readerConfig.onboarding.doneButtonTitle = "Start reading"
readerConfig.onboarding.buttonBackgroundColor = .systemIndigo
```

To never show the walkthrough:

```swift
readerConfig.onboarding.isEnabled = false
```

The settings menu also offers a “Get to know your reader” row that plays
the current view’s walkthrough again. [`isSettingsMenuItemEnabled`](/documentation/PSReader/ReaderOnboardingConfiguration/isSettingsMenuItemEnabled)
removes the row; turning the walkthrough off removes it too. Its title is
[`LocalizedStringKey.readerOnboardingSettingsMenuItem`](/documentation/PSReader/LocalizedStringKey/readerOnboardingSettingsMenuItem) and its icon
[`ImageResourceName.onboarding`](/documentation/PSReader/ImageResourceName/onboarding), so translations and the
[`AssetDelegate`](/documentation/PSReader/AssetDelegate) change them like any other row’s.

## The Content Browser

The Contents button opens the content browser over the pages. It lists
the edition’s sections, with thumbnails of their pages and the articles
on them, and marks the user’s place. For a classic PDF edition, a toggle
switches between pages and articles.

**iPhone:**

![The reader's content browser listing sections, pages, and articles, with callouts for each part.](images/com.pagesuite.PSReader/reader-content-browser-annotated~dark@2x.png)

**iPad:**

![The reader's content browser listing sections, pages, and articles, with callouts for each part.](images/com.pagesuite.PSReader/reader-content-browser-ipad-annotated@2x.png)

[`ReaderBrowserConfiguration`](/documentation/PSReader/ReaderBrowserConfiguration), at [`contentBrowser`](/documentation/PSReader/ReaderConfiguration/contentBrowser),
sets its fonts and colors. Each section is drawn in the color the
edition gives it, unless you set one color for them all:

```swift
readerConfig.contentBrowser.sectionBackgroundColor = .darkGray
readerConfig.contentBrowser.sectionLabel.font = UIFont(name: "Georgia", size: 16)!
```

To open the browser automatically when an edition first loads, set
[`showContentBrowserOnFirstLoadDefault`](/documentation/PSReader/SettingsConfiguration/showContentBrowserOnFirstLoadDefault) to `true`.
Users can change it in the settings menu.

## The Splash Screen

While an edition loads, the splash screen shows its cover thumbnail, the
edition’s name and date, progress, and your logo if you supply one. If
loading fails, it shows an error the user can tap to retry.

![The splash screen shown while an edition opens, with callouts for the cover thumbnail, edition labels, and progress.](images/com.pagesuite.PSReader/reader-splash-annotated~dark@2x.png)

[`ReaderSplashConfiguration`](/documentation/PSReader/ReaderSplashConfiguration), at [`splashScreen`](/documentation/PSReader/ReaderConfiguration/splashScreen),
styles the labels, progress bar, and error, and sets how the thumbnail
fits ([`ImageContentMode.fitToHeight`](/documentation/PSReader/ImageContentMode/fitToHeight) by default) and how the date reads
(see [Date Formatting](/documentation/PSReader/Theming#Date-Formatting)). The logo comes from your
[`AssetDelegate`](/documentation/PSReader/AssetDelegate):

```swift
struct BrandAssets: AssetDelegate {
    func headerLogo(for published: PSEPublished, currentTraitCollection: UITraitCollection?) -> URL? {
        let isDark = currentTraitCollection?.userInterfaceStyle == .dark
        return URL(string: isDark ? "https://example.com/logo-dark.png" : "https://example.com/logo.png")
    }
}
```

## Navigation Bar Buttons

Set [`pageToolbarItems`](/documentation/PSReader/ReaderConfiguration/pageToolbarItems) and
[`articleToolbarItems`](/documentation/PSReader/ReaderConfiguration/articleToolbarItems) to choose, order, hide and
re-icon the buttons of the navigation bars. Each bar shows only the kinds it
supports:

|Bar                                         |Kinds                                                                                                                                                                                                                                                                                                                                                                                                     |
|--------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Legacy replica reader, pages                |``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/doublePage``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/bookmark``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/share``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/print``|
|Legacy replica reader, articles             |``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/textSize``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/bookmark``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/share``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/print``  |
|Feed and replica readers, pages and articles|``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/listen``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/share``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/bookmark``, ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderToolbarItem/Kind-swift.enum/settings`` |

The legacy replica reader’s article bar also applies to bookmarked replica
articles. The bookmarks feed and replica readers keep their built-in buttons. The feed and
replica readers have one bar for pages and articles, so articles follow the
page order for buttons both lists share.

## The Settings Menu

The Settings button opens a menu of the user’s reading preferences:

|Row                                                |Shows when                                                                                                          |Controlled by                                                                                                                                       |
|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
|Text size                                          |The page has resizable text, such as an article                                                                     |                                                                                                                                                    |
|Print                                              |Always                                                                                                              |                                                                                                                                                    |
|Search                                             |The reader has a search delegate                                                                                    |``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderConfiguration/search``; see <doc://com.pagesuite.PSReader/documentation/PSReader/Search>|
|Reader Settings: fit to width                      |Always                                                                                                              |``doc://com.pagesuite.PSReader/documentation/PSReader/SettingsConfiguration/pdfLayoutModeDefault`` sets the default                                 |
|Reader Settings: double page mode                  |``doc://com.pagesuite.PSReader/documentation/PSReader/SettingsConfiguration/isDoublePageEnabled``                   |                                                                                                                                                    |
|Reader Settings: show content browser on first load|``doc://com.pagesuite.PSReader/documentation/PSReader/SettingsConfiguration/isShowContentBrowserOnFirstLoadEnabled``|``doc://com.pagesuite.PSReader/documentation/PSReader/SettingsConfiguration/showContentBrowserOnFirstLoadDefault`` sets the default                 |
|Reader Settings: open editions on last viewed page |``doc://com.pagesuite.PSReader/documentation/PSReader/SettingsConfiguration/isOpenOnLastViewedPageEnabled``         |``doc://com.pagesuite.PSReader/documentation/PSReader/SettingsConfiguration/openOnLastViewedPageDefault`` sets the default                          |
|Data Settings: download rows                       |Each row’s own property                                                                                             |<doc://com.pagesuite.PSReader/documentation/PSReader/Downloads-and-Offline-Reading#Download-Settings-in-the-Prebuilt-Reader>                        |
|Get to know your reader                            |The onboarding walkthrough is on                                                                                    |``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderOnboardingConfiguration/isSettingsMenuItemEnabled``                                     |
|Your rows                                          |You add them                                                                                                        |``doc://com.pagesuite.PSReader/documentation/PSReader/SettingsConfiguration/additionalItems``                                                       |

![The reader's settings menu, with a callout on a custom row added with a settings menu item.](images/com.pagesuite.PSReader/reader-settings-menu-annotated~dark@2x.png)

To change the order of the built-in rows, set
[`menuOrder`](/documentation/PSReader/SettingsConfiguration/menuOrder): on each screen (the menu, Reader
Settings and Data Settings) listed rows come first, and rows you leave out
follow in their default order. To remove rows, add them to
[`hiddenMenuItems`](/documentation/PSReader/SettingsConfiguration/hiddenMenuItems); a screen with every row hidden
loses its row in the menu. Neither adds a row that wouldn’t otherwise show,
and your own rows always come last. Unlike the properties above, hiding a
row this way keeps what it controls working with its saved or default value.

The user’s choices are saved on the device and shared by every prebuilt
reader; the defaults apply until the user changes a setting. Turning off
[`isDoublePageEnabled`](/documentation/PSReader/SettingsConfiguration/isDoublePageEnabled),
[`isShowContentBrowserOnFirstLoadEnabled`](/documentation/PSReader/SettingsConfiguration/isShowContentBrowserOnFirstLoadEnabled) or
[`isOpenOnLastViewedPageEnabled`](/documentation/PSReader/SettingsConfiguration/isOpenOnLastViewedPageEnabled) also turns off what
the row controls: no double-page spreads, no content browser on first load,
or every edition opening on its first page. Turning off
[`isAllowCelluarDownloadEnabled`](/documentation/PSReader/SettingsConfiguration/isAllowCelluarDownloadEnabled) only hides its row;
downloads over cellular stay allowed unless the user turned them off earlier.

Data Settings holds the download rows: download while reading, mobile
data downloads, clearing edition data, and deleting old editions. The
first time the reader opens, it also asks the user whether to download
editions while reading. [Downloads and Offline Reading](/documentation/PSReader/Downloads-and-Offline-Reading) explains each
row, the question, and how to make the choice for your users.

### Adding Your Own Rows

Add a [`SettingsMenuItem`](/documentation/PSReader/SettingsMenuItem) for anything else your app needs in the
reader, such as Help or Sign Out. Rows appear after the built-in ones, in
order. A tap calls the item’s handler on the main thread with a
[`SettingsMenuContext`](/documentation/PSReader/SettingsMenuContext), which presents over the menu or closes the
reader:

```swift
var readerConfig = ReaderConfiguration(globalConfig: globalConfig)
readerConfig.settings.additionalItems = [
    SettingsMenuItem(title: "Help", image: UIImage(systemName: "questionmark.circle")) { context in
        context.present(HelpViewController())
    },
    SettingsMenuItem(title: "Sign Out", image: UIImage(systemName: "rectangle.portrait.and.arrow.right"), role: .destructive) { context in
        let alert = UIAlertController(title: "Sign out?", message: nil, preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "Cancel", style: .cancel))
        alert.addAction(UIAlertAction(title: "Sign Out", style: .destructive) { _ in
            context.dismissReader {
                AccountManager.shared.signOut()
            }
        })
        context.present(alert)
    }
]
```

`HelpViewController` and `AccountManager` stand for your own code. Close
the reader with [`dismissReader(animated:completion:)`](/documentation/PSReader/SettingsMenuContext/dismissReader(animated:completion:))
before leaving it, and act in the completion, as Sign Out does. The
context works only while the menu is open, so don’t keep it for later.

Give the reader configuration to every reader that should show the rows.
The archive, bookmarks, and downloads screens each open their own reader,
so set it on each of their configurations, and pass those to the
carousel’s sections or to the screens you place yourself:

```swift
var archiveConfig = ArchiveConfiguration(globalConfig: globalConfig)
archiveConfig.readerConfig = readerConfig

var bookmarksConfig = BookmarksConfiguration(globalConfig: globalConfig)
bookmarksConfig.readerConfig = readerConfig

var downloadsConfig = DownloadsConfiguration(globalConfig: globalConfig)
downloadsConfig.readerConfig = readerConfig

let carousel = CarouselViewController(
    globalConfig: globalConfig,
    sections: [
        .dynamicArchive("Editions", shortcode: "SHORTCODE", config: archiveConfig),
        .subsections("My Content", [
            .init(name: "Bookmarks", type: .bookmarks(type: .all, config: bookmarksConfig)),
            .init(name: "Downloads", type: .downloads(type: .all, config: downloadsConfig))
        ])
    ]
)
```

[`FeedReaderViewController`](/documentation/PSReader/FeedReaderViewController) takes the reader configuration directly, as
`readerConfig`, and search opens results with the one its search delegate
supplies, such as the `readerConfig` you give an
[`ApplicationSearchDelegate`](/documentation/PSReader/ApplicationSearchDelegate).

## Closing an Article

Closing an article returns to the page it was opened from, such as a
story’s continuation on a later page. After swiping to another article,
closing goes to the page that article starts on. To return to the page
the reader was on before opening an article, even after swiping, set
[`articleCloseDestination`](/documentation/PSReader/ReaderConfiguration/articleCloseDestination):

```swift
var readerConfig = ReaderConfiguration(globalConfig: globalConfig)
readerConfig.articleCloseDestination = .openingPage
```

The legacy replica reader always returns to the page the article starts
on.

## Article Dates

Templated pages can show the date each article was created, in the format
chosen in the PageSuite portal, which the reader reads from
[`remoteConfig`](/documentation/PSReader/GlobalConfiguration/remoteConfig). To choose the format in code
instead, set [`articleDateFormat`](/documentation/PSReader/ReaderConfiguration/articleDateFormat):

```swift
var readerConfig = ReaderConfiguration(globalConfig: globalConfig)
readerConfig.articleDateFormat = "{DATE:d MMM yyyy}"
```

Your format is used ahead of the portal’s. With neither, the reader shows
the date in the locale’s medium style, such as “Sep 22, 2026”. For the
tokens a format can use, see
[Formatting Article Dates](/documentation/PSReader/Hosting-the-Reader#Formatting-Article-Dates).

## Theme Fonts in Templates

Templated pages can use the theme fonts set in the PageSuite portal,
which the reader reads from [`remoteConfig`](/documentation/PSReader/GlobalConfiguration/remoteConfig). To name
the fonts in code instead, set
[`primaryFontFamilyName`](/documentation/PSReader/ReaderConfiguration/primaryFontFamilyName) and
[`secondaryFontFamilyName`](/documentation/PSReader/ReaderConfiguration/secondaryFontFamilyName):

```swift
var readerConfig = ReaderConfiguration(globalConfig: globalConfig)
readerConfig.primaryFontFamilyName = "Merriweather"
readerConfig.secondaryFontFamilyName = "Lato"
```

Your names are used ahead of the portal’s. They are separate from
[`primaryFont`](/documentation/PSReader/ReaderConfiguration/primaryFont) and
[`secondaryFont`](/documentation/PSReader/ReaderConfiguration/secondaryFont), which style the reader’s own
interface. See [Using Your Fonts in Templates](/documentation/PSReader/Hosting-the-Reader#Using-Your-Fonts-in-Templates).

## Tracking What Users Read

To know which editions users open and what they read, subscribe to the
prebuilt UI’s analytics events. The reader reports `feedEditionLaunch`
when an edition opens, then a page view for every page. See
[Analytics](/documentation/PSReader/Analytics).

## Replica Editions

> Replica: Replica editions open in the modern replica reader, which
> shares this reader’s navigation bar, settings menu, and delegates, so
> the two look and behave alike. To open them in the legacy replica
> reader instead, set ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderConfiguration/useLegacyReplicaReader`` to
> `true`. That reader has its own navigation bar and icons. Set its bar
> buttons, share templates, and status bar in
> ``doc://com.pagesuite.PSReader/documentation/PSReader/ReaderConfiguration/legacyReader``, and its icons with
> ``doc://com.pagesuite.PSReader/documentation/PSReader/AssetDelegate/legacyImageResource(for:)``. It doesn’t show
> ``doc://com.pagesuite.PSReader/documentation/PSReader/SettingsConfiguration/additionalItems``. See <doc://com.pagesuite.PSReader/documentation/PSReader/Edition-Platforms>.

> Replica: ``doc://com.pagesuite.PSReader/documentation/PSReader/NavigationDelegate``, set at
> ``doc://com.pagesuite.PSReader/documentation/PSReader/GlobalConfiguration/navigationDelegate``, hears about replica editions
> only. It gets ``doc://com.pagesuite.PSReader/documentation/PSReader/NavigationDelegate/willPresentReplicaReader()`` before a
> replica edition opens from an archive, whichever reader opens it, and
> ``doc://com.pagesuite.PSReader/documentation/PSReader/NavigationDelegate/willDismissReplicaReader()`` when the legacy
> replica reader closes.

## Topics

### Reader Configuration

[`ReaderConfiguration`](/documentation/PSReader/ReaderConfiguration)

Configuration object for customizing the prebuilt reader.

### Navigation Bar

[`ReaderNavigationBarConfiguration`](/documentation/PSReader/ReaderNavigationBarConfiguration)

Configuration object for customizing reader navigation bars.

### Onboarding Walkthrough

[`ReaderOnboardingConfiguration`](/documentation/PSReader/ReaderOnboardingConfiguration)

Configuration object for the reader’s onboarding walkthrough.

### Content Browser

[`ReaderBrowserConfiguration`](/documentation/PSReader/ReaderBrowserConfiguration)

Configuration object used to customize the appearance of the reader content browser.

### Navigation Bar Buttons

[`ReaderToolbarItem`](/documentation/PSReader/ReaderToolbarItem)

One button of a reader navigation bar, for [`pageToolbarItems`](/documentation/PSReader/ReaderConfiguration/pageToolbarItems) and
[`articleToolbarItems`](/documentation/PSReader/ReaderConfiguration/articleToolbarItems). Each bar shows only the kinds it supports;
see [Navigation Bar Buttons](/documentation/PSReader/Customizing-the-Reader-Screen#Navigation-Bar-Buttons).

### Splash Screen

[`ReaderSplashConfiguration`](/documentation/PSReader/ReaderSplashConfiguration)

Configuration object for customizing the splash screen displayed when opening
a published edition. The splash screen provides visual feedback during content
loading transitions, displaying the edition’s thumbnail, name, date, loading status.

### Closing an Article

[`ArticleCloseDestination`](/documentation/PSReader/ArticleCloseDestination)

Where closing an article returns the reader.

### Settings Menu

[`SettingsConfiguration`](/documentation/PSReader/SettingsConfiguration)

Configuration object used to customize the reader’s settings menu.

[`SettingsMenuItem`](/documentation/PSReader/SettingsMenuItem)

A row your app adds to the reader’s settings menu.

[`SettingsMenuContext`](/documentation/PSReader/SettingsMenuContext)

Lets a settings menu item’s handler present over the menu, or close the
menu and the reader beneath it.

### Replica Editions

[`LegacyReaderConfiguration`](/documentation/PSReader/LegacyReaderConfiguration)

Configuration object for customizing the appearance, behavior, and sharing
strategies of the legacy replica reader.

[`NavigationDelegate`](/documentation/PSReader/NavigationDelegate)

A delegate for the prebuilt UI’s replica reader lifecycle.

