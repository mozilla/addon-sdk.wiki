## Proposal

It should be possible to create menuitems for browser windows on Firefox and Fennec.

### Use Cases

Sidebars and Toolbars require menuitems in the (View - > Sidebar/Toolbar) menu.  DevTools require a menuitem in Tools -> Web Developer.  Firefox itself, and many add-ons, provide toolbarbutton-menus for which other add-ons would like to extend (example: the Bookmarks toolbar button).

## Implementation

The design would closely match that for Context Menuitems, but leave out all of the extra context related events and message passing.

### API

#### Constructors

##### Menuitem

* options
  * [id]: a unique identifier, this can be optional


###### Properties


###### Methods

###### Events

* check/uncheck
* click

### Examples



## Prior Art

* https://github.com/voldsoftware/menuitems-jplib


