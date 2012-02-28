This page describes how package-less SDK and may look like & steps
required to get there.

## Rationale

  - Packages seem to be too heavy weight.
  - Packages require tools like package managers.
  - Packages require repositories for publishing them.
  - Package identifiers / names may conflict with each other.
  - Modules are light & encourage minimalism.
  - Modules don't require much tools since they are just URLs to actual code.
  - Modules don't need central repository, web is the a one.
  - Modules are similar to script tags and that's [what we'll have on the web]
(http://wiki.ecmascript.org/doku.php?id=harmony:modules)

## What is an add-on

Add-on is just a directory with a package descriptor and an entry point module in it. In a common
case this will look as follows:

```
${PWD}/package.json
     ./main.js
     ./data/icon.png
     ./tests/all.js
```

## Module dependencies

Any module may require other modules. There are several form of modules:

#### standard library

These modules have a special require form (`@` prefix) in order to signify the
fact that they are part of platform:

```
require("@${name}/${path}[.js][;${version}]")
```
        
(`${name}` is a unique identifier for a groups of modules. Since firefox
features may eventually be developed using SDK, it will be useful to group
feature related modules in a group).
  
```js      
require('@jetpack/system')
require('@jetpack/window/events')
require('@jetpack/panel;1.5')
```

Also note that last example uses optional `;1.5` version, which may be
used by platform to allow smoother transition from deprecated APIs. This
form should be used rarely if ever.

This form equivalent of harmony's standard library form:

```js
module stdlib at '@std'; // => var stdlib = require('@std')
```

#### local
    
This are modules located somewhere near their requirer module and can be
referenced via given relative path. All such modules are required via
require form that takes id starting with `.` character (`'./foo', '../bar'`).

```js       
require('./foo')
require('./utils/bar')
require('../../outside/of/the/addon/dir')
```

#### remote
        
User space / third party modules are modules that are  developed by 
community and have persistent URL:

```js  
require('!git.io/streamer')
require('https!raw.github.com/gist/1733262/d98dd3f854eed5deb129122e2459de10a5e609a0/recovery.js')
```
            
*Note: Id's map to a URL they are located at. Both protocol
(http, https, ..) and file extension (.js) are optional. Also
`://` is replaced by `!`*

This form is somewhat equivalent of harmony's remote modules:

```
module _ at 'http://underscorejs.org/underscore.js'; // => var _ = require('!underscorejs.org/underscore')
```

Difference is that unlike harmony's remote modules (that are loaded at
runtime) this modules just look like URLs and are bundled with
an add-on. Also keep in mind that `!` prefix is just a simple convention
that automates process of manually downloading file from the associated
url and saving it into a place that is guaranteed to don't have any
conflicts with other modules. 

*Note: While full url may feel too long, remember that that's the
way web works today and will work with harmony modules. Also issues
of lengthy names can be easily fixed with module registries for example:
`!js.io/underscore'*

#### glue / adapters

glue / adapter modules is a group of modules that have a following form:

```js
require('fs')
require('socket')
```
Such modules are discouraged, but possible for providing an adapters to other
CommonJS-ish environments. Also some tools may use them to provide alternative
more `npm` like code sharing mechanics.   

## Assets

Remote modules written for third party consumption may depend on other assets.
Such dependencies may be declared via special require form:

```js
var iconURI = require('asset!./icon.png')
```

## Mechanics

Add-on may be build by running `cfx xpi` command  from the add-on directory.
When XPI is build all `.js` files in `${PWD}` and it's nested directories
(except  `${PWD}/tests/` and `${pwd}/@modules/`) will be included into XPI
in exact same layout as presented on filesystem. In addition `data` folder
with all it's assets will be included.

#### local modules

All the local modules (any file with `.js` extension in the add-on directory
and it's nested directories) are included in a xpi with a same layout as
presented in the add-on folder. Such modules will be available under associated
resource URIs:

```js        
require('./foo/bar')  // =>         resource://jid/foo/bar.
require('../../baz')  // =>         resource://jid/@modules/__/__/baz.js
```

Local modules that are out of the add-on folder will be copied into special
`@modules` directory. And path will be transformed as shown in example above.
        
#### standard library modules
    
Standard library modules in a future will be shipped with a firefox and will
directly map to an associated URIs:

```            
@${name}/${path/to}[;${version}] => resource://${name}[;${version}]/${path/to}.js
```
    
```js        
require('@addon-kit/panel;1.4')  //=> resource://addon-kit;1.4/panel.js
require('@api-utils/system')     //=> resource://api-utils/system.js
```

Untill then standard library modules will be included into XPI and will be
available under special URIs:

```js         
require('@addon-kit/panel')   //=> resource://jid/@modules/@addon-kit/panel.js
require('@api-utils/system')  //=> resource://jid/@modules/@api-utils/system.js
```

Note: STD modules are copied to a special `@modules` folder along with other
dependencies. Also, they won't conflict with other dependencies since only STD
modules start with `@` character.

#### Remote modules

Remote module dependencies are also included into XPI and are copied to a special
`@modules` folder. Since third party modules are prefixed with `!` `http!` or
`https!` the won't conflict with other dependencies. also they will be available
under associated URLs:

```js
require('!git.io/streamer')         // => resource://jid/@modules/!git.io/streamer.js
require('http!host.com/module.js')  // => resource://http!host.com/module.js
```

#### Glue / adapter modules

All adapter / glue modules are expected to be available under the `@modules` folder:

```js
require('foo/bar')         // => resource://jid/@modules/foo/bar.js
```

Also note that remote modules are just a conventional form of glue modules, community
may build alternative tools like "npm" to manage their dependencies in the `@modules`
in a different ways.

## TODO:
 
- Move all SDK modules into `${SDK}/lib/`
- Make all SDK library modules require-able as follows:

```js
require("@${name}/${path}[.js][;${version}]")
require('@addon/panel;1.4')
require('@addon/system')
```

## Backwards compatibility

- Make it possible to omit `@` in which case cfx will
   perform search:

  1. `${SDK}/lib/` (normalization `panel -> @panel`)
  2. If require term starts with `addon-kit/` or `api-utils/` it will
     be stripped out and searched again in `${SDK}/lib/` (normalization `api-utils/system - @system`)
  3. In `${PWD}` (normalization `foo -> ./foo`)
  4. In folders one level up to current one (to support case of packages folder ?)
     
If module is found print out deprecation warning explaining the normalization
and encouraging use of new standard.
     
- Support third party module dependencies by locating it in a `@modules` folder.
Requirement in form of `require(!host.com/module/path')` will have to be located
under the following location: `${ADDON}/@modules/!host.com/path/to/module.js`

If requirement is not found it will be downloaded to:
`${ADDON}/@modules/!host.com/path/to/module.js`
from one of the following locations:

  1. https://git.io/streamer
  2. http://git.io/streamer
  3. ftp://git.io/streamer
  4. https://git.io/streamer.js
  5. http://git.io/streamer.js
  6. ftp://git.io/streamer.js
   
*Note: That that if require term contains protocol scheme `http!git.io/streamer` then
discovery will be limited to given protocol only.*

- Support third party assets by locating them in a special `@modules` folder
or by downloading them there in a same exact way as in case of modules.