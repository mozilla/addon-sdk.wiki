This document describes proposal how and where add-on SDK module
should synchronize with mozilla-central and where should they
appear at runtime.


Landing to Firefox should not require changes in a development process of
Add-on SDK. This means that core SDK modules will continue to be developed
on SDK's github repository and changes landed there will be synchronized
with specific locations in mozilla-central.
  

All CommonJS style modules at runtime will be exposed under **base**
resource URI `resource:///modules/` and will have `.js` file extension
(which should help to differentiate them from existing `.jsm` style
modules). Although some modules like module loader itself, maybe
explicitly made to be also loadable as `.jsm` thorough `Cu.import`.


Core SDK modules will be exposed under `resource:///modules/sdk/`
URL. Other projects should use same pattern and expose their
CommonJS type modules in similar locations like
`resource:///modules/{{project}}/`. Separate directories per
project will avoid naming conflicts between projects. CommonJS
module loader will resolves all non-relative module requirements
relative to loader's `baseURI` by default `resource:///modules/sdk/`: 

```js
require('devtools/scratchpad')    // => resource:///modules/devtools/scratchpad.js
require('sdk/environment')        // => resource:///modules/sdk/environment.js
```

Although different projects will have an option to choose a different
resolution logic. SDK based add-on's will take advantage of this in
order to keep backwards compatibility with previous versions of SDK
and will normalize single term require statements to resolve them
relative to SDK's sub URL `resource:///modules/sdk/`:

```js
require('panel')    // => resource:///modules/sdk/panel.js
require('tabs')     // => resource:///modules/sdk/tabs.js
```

SDK's library consists of different types of modules:

- Application specific ones (Firefox, Fennec, ...)
- Shared between applications (Firefox & Fennec, Thunderbird & Firefox)
- Generic modules that belong into mozilla toolkit.

Loader will treat `toolkit` as a distinct project, making
such modules available under `toolkit` namespace:

```js
require('toolkit/promise')
require('toolkit/functional')
```

Since on some platforms toolkit code is exposed under
different `resource://gre/` URI from rest of the
application code under `resource:///` loader will have
additional `toolkitURI` option with a default value
`resource://gre/modules/` and all `toolkit/*` modules
will be resolved to it instead:

```js
require('toolkit/promise')         // => resource://gre/modules/toolkit/promise.js
require('toolkit/functional')      // => resource://gre/modules/toolkit/functional.js
```

## Synchronization 

Every commit in [SDK code repository][] triggers a hook that
pulls down changes in to the [Mozilla HG mirror][]. This should
trigger another hook (or maybe it should be invoked manually
as a part of release) synchronizing modules with a target
applications directories.

SDK modules will have a [metadata][bug metadata] indicating
target application(s). This metadata will be used to synchronize
module with a directory associated with a target location. For
example:

- `loader.js`       target mozilla-toolkit
  Will be synced with `mozilla-central/toolkit/addon-sdk/loader.js`
- `chrome-mod.js`   targets firefox, fennec
  Will be synced with `mozilla-central/browser/addon-sdk/chrome-mod.js` and
  `mozilla-central/mobile/android/addon-sdk/chrome-mod.js`
- `panel.js`        targets firefox
  Will be synced `mozilla-central/browser/addon-sdk/chrome-mod.js`

Other projects / features may employ SDK's metadata format synchronization
scheme / tool in order to be able to develop their projects in their own
repositories.

## Builds

Appropriate make files will be developed to make app specific module files
from `mozilla-central/browser/addon-sdk/` and such available under
`resource:///modules/sdk/` and toolkit modules from
`mozilla-central/toolkit/addon-sdk/` available under
`resource://gre/modules/toolkit/`. Other projects may develop similar make
files to achieve similar results.

## Feature page

https://wiki.mozilla.org/Add-on_SDK_in_Firefox

## Discussions

- https://etherpad.mozilla.org/jetpack-in-firefox
- https://etherpad.mozilla.org/jetpack-in-firefox-estimate


[bug metadata]:https://bugzilla.mozilla.org/show_bug.cgi?id=725409
[SDK code repository]:https://github.com/mozilla/addon-sdk
[Mozilla HG mirror]:https://hg.mozilla.org/projects/addon-sdk/