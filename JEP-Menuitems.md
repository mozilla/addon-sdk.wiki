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
  * `String` label: the text displayed in the menuitem.
  * `Array` `Integer` or `String` parent: describes the parent for the menuitem.  If a array is used then the first valid parent in the array will be used.
  * `Boolean` [enabled]: this should be `false` if you want the menuitem to be displayed and unclickable.
  * `Boolean` [visible]: this should be `false` if you want the menuitem to be hidden, default is `true`.
  * `String` [type]: possible value is `checkable`.
  * `Boolean` [checked]: this should be `true` if you want a check mark displayed beside the menuitem (type must be `checkable`).

###### Properties

  * `String` label: the text displayed in the menuitem.
  * `Boolean` enabled: the enabled state of the menuitem.
  * `Boolean` visible: the visible state of the menuitem.
  * `String` type: the type of the menuitem.
  * `Boolean` checked: the checked state menuitem.

###### Events

* click

### Examples

```javascript
var { Menuitem } = require('sdk/ui');

var menuitem = Menuitem({
  label: "Not Checked",
  parent: [ Menuitem.FILE_MENU, Menuitem.APP_MENU ],
  type: "checkable",
  checked: false,
  onClick: function() {
    menuitem.checked = !menuitem.checked;
    menuitem.label = (menuitem.checked  ? "" : "Not ") + "Checked";
  }
})
```

## Prior Art

* https://github.com/voldsoftware/menuitems-jplib


