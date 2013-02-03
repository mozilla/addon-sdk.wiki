Currently there are no options to set the position of the panel within the browser window; but only the size (`width` and `height`). If is not anchored to a widget, the panel is always centered.

## Goals
- Show a panel specifying the coordinates in pixel
- Show a panel specifying the alignment (e.g. the top right corner of the content area)
- Show an anchored panel specifying the coordinates of the arrow's point
- Be consistent with the current UI behavior in Firefox (= don't break the UX guidelines)

## Proposed API

Adding four more properties to Panel's options should help us to achieve the goals above.

### Positioning and alignment

The first two properties, `x`, `y`, are used to set the position of the panel: 

```js
// Show the panel to 200px top and 400px left of the content area
require("panel").Panel({
  width: 300,
  height: 200,
  x: 200,
  y: 400
}).show();
```

The third position, is used to align the panel:

```js
// Show the panel to the bottom right corner of the content area 
require("panel").Panel({
  width: 300,
  height: 200,
  align: "bottom right"
}).show();
```
`align` can takes values as `top`, `left`, `bottom`, `right` and `center`.

*Note that all the values are related to the browser's content area.*

### Arrowed Panel
The last new property, `arrow`, is used to indicate where a panel is an arrowed/anchored panel:

```js
// Show an arrowed/anchored Panel
require("panel").Panel({
  width: 300,
  height: 200,
  x: 100,
  y: 200,
  arrow: true
}).show();
```

Notice that when `arrow` property is present, and therefore we have an arrowed panel, the `x` and `y` are referring to the arrow's point; and not the top left corner of the panel.

Due the UX guidelines, the position of the arrow related to the panel, follows specific rules, so it will be handled automatically (the panel should always to "tend" to the center of the content area).

Using a boolean value, the panel will always display an arrow on the top edge or bottom edge, and that position will be calculated internally. However, we could provide the capability to display the arrow on the left/right edge too. Therefore the API could looks like:

```js
// Show an arrowed/anchored Panel, with the arrow displayed vertically:
// top or bottom edge, depends by the space available
require("panel").Panel({
  width: 300,
  height: 200,
  x: 100,
  y: 200,
  arrow: "vertical"
}).show();

// Show an arrowed/anchored Panel, with the arrow displayed horizontally:
// left or right edge, depends by the space available
require("panel").Panel({
  width: 300,
  height: 200,
  x: 100,
  y: 200,
  arrow: "horizontal"
}).show();
```

However that could be harder to understand, and having just the boolean value could be enough.

### Temporary position

These new properties could be passed to the `show` method in order to display the panel in a different position than the ones specified in the Panel's options:

```js
// Show an arrowed/anchored Panel
let panel = require("panel").Panel({
  width: 300,
  height: 200,
  x: 100,
  y: 200
});

// show the panel to the top right corner:
panel.show({align: "top right"});

// show the panel to the default position (x: 100, y: 200)
panel.show();
```

We could include `width` and `height` too, so that the panel could adjust their size depends by certain condition; instead of modifying the default value (`panel.width` and `panel.height`).

# Relevant bugs
- [Bug 732294 - Panel constructor lacks a way to set position of panel other than "centered"](https://bugzilla.mozilla.org/show_bug.cgi?id=732294)
- [Bug 669523 - Allow panels to explicitly specify their position](https://bugzilla.mozilla.org/show_bug.cgi?id=669523)

# Discussions

- https://groups.google.com/d/topic/mozilla-labs-jetpack/hXy_9fjKmdU/discussion
- https://etherpad.mozilla.org/panel-positioning

