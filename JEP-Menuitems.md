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
  * `Array` `Integer` or `String` attachTo: describes the parent for the menuitem.  If a array is used then the first valid parent in the array will be used.
  * `Boolean` [enabled]: this should be `false` if you want the menuitem to be displayed and unclickable.
  * `Boolean` [visible]: this should be `false` if you want the menuitem to be hidden, default is `true`.
  * `String` [type]: possible value is `checkbox`. (not in first round)
  * `Boolean` [checked]: this should be `true` if you want a check mark displayed beside the menuitem (type must be `checkable`). (not in first round)

###### Properties

  * `String` id  (only getter): the id for the menuitem.
  * `String` label (only getter): the text displayed in the menuitem.
  * `Boolean` enabled (getter and setter):: the enabled state of the menuitem.
  * `Boolean` visible (getter and setter):: the visible state of the menuitem.
  * `String` type (only getter?): the type of the menuitem. (not in first round)
  * `Boolean` checked (getter and setter):: the checked state menuitem. (not in first round)

##### Methods

 * destroy: destroys the menuitem

###### Events

* click
* change*

### Examples

#### Using `Menuitem` constants for `attachTo`

```javascript
var { Menuitem } = require('sdk/ui');

var menuitem = Menuitem({
  label: "Not Checked",
  attachTo: [ Menuitem.FILE_MENU, Menuitem.APP_MENU ],
  type: "checkbox",
  checked: false,
  onClick: function() {
    menuitem.checked = !menuitem.checked;
    menuitem.label = (menuitem.checked  ? "" : "Not ") + "Checked";
  }
})
```

#### Using Strings in `attachTo`

```javascript
var { Menuitem } = require('sdk/ui');

var menuitem = Menuitem({
  label: "Not Checked",
  attachTo: [ 'file', 'application' ],
  type: "checkbox",
  checked: false,
  onClick: function() {
    menuitem.checked = !menuitem.checked;
    menuitem.label = (menuitem.checked  ? "" : "Not ") + "Checked";
  }
})
```

## Prior Art

* https://github.com/voldsoftware/menuitems-jplib


