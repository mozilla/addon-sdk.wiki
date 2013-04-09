# Places API JEP (WIP)

## Overview

An API for Firefox [Places](https://developer.mozilla.org/en-US/docs/Places) (History and Bookmarks).

[Current Hacking](https://github.com/jsantell/addon-sdk/tree/places-api)

## Goals

* **Phase 1**
	* Provide easy to use API for CRUD, querying, and tagging behaviour for bookmarks (must have)
	* Hook Bookmark instances to platform observers
* **Phase 2**
	* Provide easy to use API for CRUD, querying History and Bookmarks (nice to have)
* ~~Integration with awesomebar?~~

## Questions/Concerns

* Goals?
* [How are keywords used?](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavBookmarksService#getKeywordForURI%28%29)
* Think about how events will hook into Folder/Bookmark via UI, and also from addon [nsINavBookmarkObserver](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavBookmarkObserver)
* Separater support?
* Should Folder/Bookmark constructor also take just an ID instead of options so we can retrieve **ID**s from queries and create new Bookmark/Folder objects to return? May be too heavy.
* Should Backup/Restore be implemented? [backup/restore](https://developer.mozilla.org/en-US/docs/Places_Developer_Guide#Backup.2FRestore)

## Proposed API


### Bookmarks

**Bookmarks** contains classes for `Bookmark` and `Folder`.

#### Class

##### Constructor

###### `constructor Bookmark(Object options)`

Instantiates a new Bookmark. `options` can take the following arguments:

* `name`: *required* The name of the bookmark
* `url`: *required* the url (either as a `String` or `URL` instance)
* `parent`: The parent folder where the bookmark should live. Takes either a `Folder` instance, or a constant of the `Folder` object.
* `index`: The position of the Folder within its parent. Defaults to `-1`, the last position. *(Default: -1)*

##### Methods

* `remove()` [docs](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavBookmarksService#removeItem%28%29)
* `move(index, [parent])` Can just change index, or index and parent [docs](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavBookmarksService#moveItem)
* `addTag(String|Array tag)` Adds tag/s to bookmark (adds tags to all bookmarks that share this URI)
* `removeTag(String|Array tag)` Removes tag/s from bookmark (removes tags from all bookmarks that share this URI)

##### Properties

* `id`
* `dateAdded`
* `name` (get/setable)
* `isReadOnly` (get/setable)
* `index` (get/setable)

#### Functions

* `Bookmark.getBookmarksByURL(String|URL url)`
* `Bookmark.isBookmarked(String|URL url)`

### Folders

**Bookmarks** contains classes for `Bookmark` and `Folder` -- separate here for documentation purposes.

#### Class

##### Constructor
###### `constructor Folder(Object options)`

Instantiates a new Folder. `options` can take the following arguments:
	
* `name`: *required* The name of the folder
* `parent`: The parent folder where the parent lives. Takes either another `Folder` instance, or a default folder constant on `Folder`. *(Default: Menu Folder)*)
* `index`: The position of the Folder within its parent. Defaults to `-1`, the last position. *(Default: -1)*

##### Methods

* `remove()` [docs](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavBookmarksService#removeItem%28%29)
* `move(parent, index)` [docs](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavBookmarksService#moveItem)
* `removeAllChildren()` [docs](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavBookmarksService#removeFolderChildren%28%29)

##### Properties

* `id`
* `name` (get/setable)
* `index` (get/setable)

#### Properties

These constants store the IDs of default folders and are used in other methods in `Folder` and `Bookmark`

* `Folder.MENU`
* `Folder.PLACES`
* `Folder.TAGS`
* `Folder.TOOLBAR`
* `Folder.UNSORTED`


### Tags

Tags are URL based, so if several bookmarks of `http://mozilla.com` exist, adding a tag of `moz` to this URL would add it to all bookmarks with that URL. This can be a utility to be used standalone for querying/editing tags, and also used within the **Bookmarks** module to tag bookmarks.

##### Functions
* `void Tags.tag(String|URL url, String|Array tags)`
Tags `url` with `tags`

* `void Tags.untag(String|URL url, String|Array tags)`
Removes `tags` from `url`

* `[String] Tags.getURLsWithTag(String tag)`
Returns an array of URLs that are tagged with `tag`

* `[String] Tags.getTagsFromURL(String|URL url)`
Returns an array of tags that match `url`

```js
var { Tags } = require('sdk/places/tags');
var url = 'http://mozilla.com';

Tags.tag(url, ['mozilla', 'javascript', 'jetpacks']);

Tags.untag(url, 'javascript');

Tags.getURLsWithTag('mozilla'); // ['http://mozilla.com']
Tags.getTagsFromURL(url); // ['mozilla', 'jetpacks']

```



### History

## Resources

* [Places Developer Guide](https://developer.mozilla.org/en-US/docs/Places_Developer_Guide)
* Bookmarks
	* [nsINavBookmarksService [docs]](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavBookmarksService)
	* [Manipulating Bookmarks Using Places](https://developer.mozilla.org/en-US/docs/Manipulating_bookmarks_using_Places)
* History
	* [nsINavHistoryService [docs]](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsINavHistoryService)
	* [nsIGlobalHistory2 [docs]](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsIGlobalHistory2)
	* [nsIBrowserHistory [docs]](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsIBrowserHistory)
	* [mozIAsyncHistory [docs]](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/mozIAsyncHistory)
	* [Using Places History Service](https://developer.mozilla.org/en-US/docs/Using_the_Places_history_service)
* [Original JEP 22, Places API](https://wiki.mozilla.org/Labs/Jetpack/JEP/22)
* [PlacesQueryAPIRedesign](https://wiki.mozilla.org/Firefox/Projects/PlacesQueryAPIRedesign)
