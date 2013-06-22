This page lists some community-developed libraries / modules not included in the SDK. Feel free to link yours to share with the community!

## Browser UI ##
- [Notification Box](https://github.com/lduros/notificationbox) by @lduros
Add notification warnings to the browser.
- [Popup Notification](https://github.com/ZER0/doorhanger) by @ZER0
Add notification popup to the browser.
- [Addon Tab](https://github.com/lduros/addon-tab) by @lduros
Open a tab with any local page, hide the navigation bar and style the tab itself (color, font, ...)
- [set new-tab page content](https://github.com/autonome/Jetpack-Modules/blob/master/newtab.js) by [@autonome]
- [module for interacting with Panorama](https://bugzilla.mozilla.org/show_bug.cgi?id=615590) by [@Mitcho]
  _work in progress_
- [Badged Widgets](http://autonome.wordpress.com/2011/03/27/badged-widgets-with-the-firefox-4-add-on-sdk/) by [@autonome]
- [awesomebar](http://autonome.wordpress.com/2011/06/08/extensibly-awesome/) by [@autonome]
- [Toolbar Widgets](https://github.com/Rob--W/toolbarwidget-jplib) by [@Rob--W].
  Place Jetpack widgets on any toolbar.
- [BarButton](https://github.com/AbdullahDiaa/BarButton) by [@AbdullahDiaa](https://github.com/AbdullahDiaa).
  Adds Images to Address bar with panels.
- [UrlbarButton](https://github.com/voxpelli/moz-urlbarbutton) by [@VoxPelli](https://github.com/VoxPelli).
  Adds images to address bar.
- [Sys tray](https://github.com/ochameau/jetintray) by [@ochameau]
  Jetpack library to create system tray.
- [Chrome-mod](https://github.com/ochameau/tree-tabs/blob/master/lib/chrome-mod.js) by [@ochameau].
  Like page-mod, but for chrome documents. Allows modifying browser UI with a chrome script.
- [NativeWindow](https://gist.github.com/4093972) by [@canuckistani] a small module that allows you to add Menus, etc on Firefox for Android via the [NativeWindow](https://developer.mozilla.org/en-US/docs/DOM/window.NativeWindow) API.
- [Bottom Panel](https://github.com/yelloroadie/bottom_panel)  by @yelloroadie.
  Add a content panel below the main window. Useful if you want content to show constantly while the user is browsing, or if your content is too large for the SDK Panel module. 

## Web APIs ##

- [Add APIs to web content](https://github.com/mozilla/f1/blob/develop/extensions/firefox-share/src/modules/injector.js)
  (ie: extending the navigator object), from Mozilla F1 

## Browser Internals ##

- [Awesomebar Search](https://gist.github.com/669262) by [@autonome]
  Query the datasource that powers the Firefox awesomebar.
- [Places Query Module](https://github.com/autonome/Jetpack-Modules/blob/master/places.js) by [@autonome] and [@mak77]
  Query your bookmarks and history, with a fantastical set of options
- [Browser Commands](https://gist.github.com/709681) by [@autonome]
  search for and execute browser commands (eg: reload, zoom, bookmark page, open URL).
- [Define custom URI protocols](http://hg.mozilla.org/users/avarma_mozilla.com/atul-packages/file/793c25db8523/packages/cuddlefish-lab/lib/cuddlefish-lab.js) by [@toolness]
- [Define custom URI protocols](https://github.com/Gozala/jetpack-protocol) by [@gozala]
  Supports async protocol handlers.
- [Sync for Panorama](https://github.com/ttaubert/sync-for-panorama) by [@ttaubert]
  show synchronized devices as dedicated groups in Panorama
  (used by [Stylish](https://addons.mozilla.org/en-US/firefox/addon/stylish/)). 
- [IO](https://github.com/Gozala/jetpack-io) by [@gozala]
  Node.js-style IO for Jetpack.
- [subprocesses](https://github.com/ochameau/jetpack-subprocess) by [@ochameau]
  API to spawn and kill child processes and manipulate their stdin/out.
- [moz-js](https://github.com/ochameau/moz-js) by [@ochameau]
  Collection of low level APIs mimicking Node.js APIs.
- [resource](https://gist.github.com/3488498) by [@gozala]
  SDK API for registering new resource URIs
- [chrome](https://gist.github.com/3493210) by [@gozala]
  API for chrome URI registration
- [ShowForPage](https://github.com/voxpelli/moz-showforpage) by [@VoxPelli](https://github.com/VoxPelli).
  API for acting on page load related events.
- [Geolocation](https://github.com/ZER0/geolocation)

## Async JavaScript APIs ##

- [Actors](https://github.com/Gozala/actor) by [@gozala]
  Generators based implementation of Scala-like Actors for writing callbackless async code.
- [Q](https://github.com/Gozala/q) by [@kriskowal] _port to SDK by [@gozala]_
  Library for working with promises.
- [meta-promise](https://github.com/Gozala/meta-promise) by [@gozala]
  Experimental implementation of promises on top of
  [ES Harmony Proxies](http://wiki.ecmascript.org/doku.php?id=harmony:proxies)

## Storage/persistence ##

- [sqlite-jetpack](https://github.com/julianceballos/sqlite-jetpack) by [@julianceballos]

## Dev tools ##

- [repl](https://github.com/Gozala/jep4repl) by [@gozala] 
  Telnet based [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) for Jetpack
- [graphquire](https://github.com/Gozala/graphquire) by [@gozala]
  Dependency management (Node.js based) tool for installing third party dependencies.

## Miscellaneous ##

- [QR code utilities](https://bitbucket.org/peregrino/jetpack-packages/src/tip/packages/selection-qr-panels/) by [@peregrinogris]
- [Module for choosing and loading an external editor](https://gist.github.com/723173) by [@autonome]
  Ported from the Ubiquity add-on.
- [Socket API](https://github.com/Gozala/jetpack-net) by [@gozala]
  implements Node.js's [Socket API](http://nodejs.org/docs/v0.4.0/api/net.html#net.Socket)
- [Smarter console](https://gist.github.com/1002838) by [@ongaeshi]
  `console.log` that pretty-prints objects (for details see [blog post](http://d.hatena.ne.jp/tuto0621/20110606/1307372130))
- [Alien FX LED lights manipulation](https://github.com/ochameau/jetalienfx) by [@ochameau]
  Alien FX library for LED lights manipulation on Alienware laptops.
- [OrderedMap](http://fidesfit-client.git.sourceforge.net/git/gitweb.cgi?p=fidesfit-client/orseis-common;a=blob_plain;f=ordered_map.js;hb=HEAD) by [@madarche], a structure to hold ordered key/value mappings (like Python dict, Ruby Hash or Java HashMap) with a "max_items" option to delete oldest key/value mappings when maximum count is reached.
- [Fennec Utils](https://github.com/erikvold/fennec-utils-jplib), quickly hacked together modules for Fennec, like context menu items.

## Add-on Pathfinder

The [Add-on Pathfinder](https://github.com/erikvold/addon-pathfinder) is a collection of modules made by [@erikvold] which include:

- [`pathfinder/zip/utils`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/zip/utils.js) a collection of zip file utility functions.
- [`pathfinder/panic`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/panic.js) a module that can cause a panic!
- [`pathfinder/content/policy`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/content/policy.js)
  Allows one to reject network requests.
- [`pathfinder/content/permissions`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/content/permissions.js) Allows one to set permissions for content domains.
- [`pathfinder/addon/folder`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/addon/folder.js) Provides a folder in the user's profile directory that can be used to read and write files or more folders.
- [`pathfinder/scheme/about`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/scheme/about.js) API to create `about:what` URLs
- [`pathfinder/download`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/download.js) Easy API for downloading files to the HD.
- [`pathfinder/aom/provider`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/aom/provider.js)
  Extends the Extension Manager with a new addon type.
- [`pathdiner/ui/warning`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/ui/warning.js)
  Adds a warning tab that can be used to ask for a confirmation.
- [`pathfinder/ui/finderbar/suggestion`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/ui/findbar/suggestion.js)
  Allows one to add find bar suggestions.
- [`pathfinder/devtools/gcli`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/devtools/gcli.js)
  Makes it easy to add new gcli commands.
- [`pathfinder/xul/browser`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/xul/browser.js) A simple package to add any XUL to browser windows.
- [`pathfinder/ui/awesomebar`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/ui/awesomebar.js) add suggestions to the awesomebar
- [`pathfinder/ui/toolbarbutton`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/ui/toolbarbutton.js)
  Adds buttons (ie: `toolbarbutton`) to toolbars, instead of widgets.
- [`pathfinder/ui/menuitems`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/ui/menuitems.js)
  Adds menu items to the main menus like 'File', 'Edit', 'Tools', etc.. 
- [`pathfinder/xul/key`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/xul/key.js)
  Creates XUL `<key>` elements.
- [`pathfinder/userstyles`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/userstyles.js)
  Add CSS to any page, including chrome URIs with user styles
- [`pathfinder/userscript`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/userscript.js)
  Runs user scripts (used by Scriptish and Greasemonkey).
- [`pathfinder/redirect`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/redirect.js) allows one to setup network request redirects.
- [`pathfinder/connections`](https://github.com/erikvold/addon-pathfinder/blob/master/lib/connections.js) allows one to add request headers to network requests

## Wanted ##

- **DirectoryWatcher**
  Polls a directory, notifies listeners of events like file added, deleted, changed, etc.
- **Cookie Manager**
  Provides access to `nsICookieManager` and `nsICookieManager2`
- **Notifications**
  Provides the ability to make notifications, [see here](https://developer.mozilla.org/en-US/docs/DOM/Displaying_notifications), [and here for more information](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsIAlertsService).
- **Menu**
  [menu docs](https://developer.mozilla.org/en-US/docs/HTML/Element/menu)
- **Dominant Color**
  Given an image URI, find the most representative color for that image based on the frequency of each color, [see here](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/mozIColorAnalyzer)


[@Mcepl]:https://gitorious.org/~mcepl "Matěj Cepl"
[@autonome]:https://github.com/autonome/ "Dietrich Ayala"
[@Mitcho]:https://github.com/mitcho
[@erikvold]:https://github.com/erikvold "Erik Vold"
[@ttaubert]:https://github.com/ttaubert/ "Tim Taubert"
[@toolness]:https://github.com/toolness "Atul Varma"
[@gozala]:https://github.com/Gozala "Irakli Gozalishvili"
[@kriskowal]:https://github.com/kriskowal "Kris Kowal"
[@peregrinogris]:https://github.com/peregrinogris "Hernán Colmeiro"
[@ongaeshi]:https://github.com/ongaeshi
[@mak77]:#mak77
[@julianceballos]:https://bitbucket.org/julianceballos "Julián Ceballos"
[@ochameau]:https://github.com/ochameau "Alexandre Poirot"
[@madarche]:https://developer.mozilla.org/User:madarche "Marc-Aurèle Darche"
[@canuckistani]:https://github.com/canuckistani "Jeff Griffiths"
[@Rob--W]:https://github.com/Rob--W "Rob Wu"