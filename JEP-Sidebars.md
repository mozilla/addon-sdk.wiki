## Proposal

It should be possible to create sidebars for browser windows which can have remote or local content loaded into them.

### Mockup

<img src="http://people.mozilla.com/~shorlander/files/addons-in-toolbar-i01/images/05.png">

### Use Cases

Sidebars are UI real estate, just like Toolbars are, the main difference is that a Sidebar is meant to take more real estate, and therefore contain a different sort of content.  A Sidebar is more likely to contain data or communication content and have fewer controls than would be found in a toolbar for example.

* Displaying streams of data (social feed, rss, twitter, etc). Example Firefox Social
* Adding controls. Example Firebug, Devtools
* Displaying tab related information

## Implementation

The design would closely match that for Widgets, being 1-many, in other words one instance of a Sidebar would control multiple XUL elements which implement the sidebar on specific windows.

### API

#### Constructors

##### Sidebar

* options
  * id: 
  * contentURL: a remote or local url of content for the sidebar
  * contentScript/contentScriptFile: 
  * contentScriptWhen
  * position: `top`, `bottom`, `left`, `right`
  * length?: this can be done at a later time, it would control the height/width.

###### Methods

* destroy
* postMessage: sends a message to all instances of sidebar
* show/hide: shows or hides the sidebar
* on/once/off

###### Events

* attach
* destroy
* show
* hide

### Dependencies & Requirements

## Prior Art

* https://wiki.mozilla.org/Labs/Jetpack/JEP/16

## Comments

* [Discuss this JEP further on this etherpad page](https://etherpad.mozilla.org/jetpack-sidebar).

