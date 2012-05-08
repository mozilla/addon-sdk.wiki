This document describes proposal of where SDK modules should appear in
Firefox and how should it be placed there. 

## Rationale

Landing SDK into Firefox means exposing core library modules under some
URIs such that each add-on's loader will remain capable of loading them
as necessary. Landing to Firefox should not require changes to a
development process of Add-on SDK, which means that core SDK modules
will have to be pulled from SDK repo at build time or synced with Mozilla
central on push in SDK repo.

## Exposing modules

All CommonJS type modules will be exposed under some base resource URI
like `resource:///modules/` and will have `.js` file extension. Core
SDK modules will be exposed under `{{baseURI}}/sdk/`. Different projects
will be able to expose their CommonJS type modules in similar way by
maintaining their own `{{baseURI}}/project-name/` directory. SDK's
CommonJS module loader will resolves non-relative module requirements
relative to loader's `{{baseURI}}`:

```js
require('devtools/scratchpad')    // => resource:///modules/devtools/scratchpad.js
require('sdk/functional')         // => resource:///modules/sdk/functional.js
```

In order to keep backwards compatibility SDK will treat single term
require specially and will resolve it relative to SDK's own directory:

```js
require('panel')    // => resource:///modules/sdk/panel.js
require('tabs')     // => resource:///modules/sdk/tabs.js
```

## Synchronization 

Every commit in SDK's repository will invoke a hook, that will pull changes
from SDK's repository to an associated directory
[mozilla-central/browser/modules/sdk](https://github.com/Gozala/mozilla-central/tree/master/browser/modules/sdk/)
Each SDK branch will synchronization with an associated repository:
 
[addon-sdk/master](https://github.com/mozilla/addon-sdk/tree/master/) =>
[Firefox Nightly](https://hg.mozilla.org/mozilla-central/)  
[addon-sdk/stabilization](https://github.com/mozilla/addon-sdk/tree/stabilization) =>
[Firefox Aurora](https://hg.mozilla.org/releases/mozilla-aurora/)  
[addon-sdk/release](https://github.com/mozilla/addon-sdk/tree/release) =>
[Firefox Beta](https://hg.mozilla.org/releases/mozilla-beta/)  

## Toolkit modules

Some modules in SDK and possibly in other projects may be generic
enough to be more appropriate under Mozilla toolkit. Such SDK modules
will be placed under distinct `SDK/lib/toolkit/`. These modules will
be moved from `/browser/modules/sdk/toolkit/` to `/browser/modules/toolkit/`
at firefox build-time and will be treated by loader as yet another
project directory under `baseURI`. Also, other projects may have distinct
directories for toolkit modules that can be merged to `/browser/modules/toolkit/`
at build time.

## Platform specific modules

SDK may contain platform specific modules which in a future will contain
compatibility metadata as described in
[Bug 725409](https://bugzilla.mozilla.org/show_bug.cgi?id=725409). At application
build time modules incompatible with it will be removed. Other projects
providing such modules will be able to use same metadata format and tooling
to archive same result.