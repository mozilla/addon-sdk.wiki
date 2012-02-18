# Proposal

This page describes how package-less SDK and may look like & steps
required to get there.

## Rationale

  - Packages seem to be too heavy weight
  - Packages require tools like package managers
  - Packages require repositories for publishing them
  - Modules are light & encourage minimalism
  - Modules don't require much tools since they are just URLs to actual code.
  - Modules don't need repositories, web is global repository.

## What is an add-on

Add-on is just a directory with an entry point module in it. In a common
case this will look as follows:

```
${PWD}/main.js
     ./data/icon.png
     ./tests/all.js
```

Both `data` and `tests` are optional. By default entry level module name is
assumed to be `${PWD}/main.js`, but it can be different. **cfx** should be
able to use any other specified module:

```sh
cfx xpi alternative.js
```

## Module dependencies

Module may depend on other modules. There  are several type of dependencies:

#### standard library modules

These modules have a special require form:

```
require("@${name}/${path}[.js][;${version}]")
```
        
(`${name}` is a unique identifier for a groups of modules. Since firefox
features may eventually be developed using SDK, it will be useful to group
feature related modules in a group).
  
```js      
require('@jetpack/panel;1.5')
require('@jetpack/system')
require('@jetpack/window/events')
```
 
#### local modules 
    
This are modules that are located somewhere near the entry point module
and can be referenced via relative path. All such modules are required via
require form which takes id starting with `.` character.

```js       
require('./foo')
require('./utils/bar')
require('../../outside/of/the/addon/dir')
```

#### user space / third party modules
        
User space / third party modules are modules that are  developed by 
community and have persistent URL:

```js  
require('!git.io/streamer')
require('https!raw.github.com/gist/1733262/d98dd3f854eed5deb129122e2459de10a5e609a0/recovery.js')
```
            
*Note: Id's map to a URL they are located at. Both protocol and
extension is optional. Also `://` is replaced by `!`*

## Assets

Community modules that are written for being used by third parties must specify dependencies
of assets they will need. *Still not sure about this* but we may provide one of following
options to do that:

- Via special require statements:

```js
var iconURI = require('asset!./icon.png')
```

- Via JS label annotations in the source:

```js
asset: './icon.png'
asset: './index.html'
```
- Via module metadata whatever format we'll end up using.

## Mechanics

Add-on may be build by running `cfx xpi` command  from the add-on directory.
Optionally entry point module may be specified as an argument (will default
to `main.js` otherwise): `cfx xpi core.js`

When XPI is build all `.js` files in `${PWD}` and it's nested directories
(except  `${PWD}/tests/` and `${pwd}/@modules/`) will be included into XPI
in exact same layout as presented on filesystem. In addition `data` folder
with all it's assets will be included.


#### local modules

All the local modules (any file with `.js` extension in the add-on directory
and it's nested directories) are included in a xpi with a same layout as
presented in the add-on folder. They also will be available under associated
resource URIs:

```js        
require('./foo/bar')  // =>         resource://jid/foo/bar.
require('../../baz')  // =>         resource://jid/@modules/__/__/baz.js
```

Local modules that are out of the add-on folder are copied into special
`@modules` directory. And path is transformed as shown in example above.
        
#### standard library modules
    
Standard library modules will in a future live in a firefox itself and
will directly map to the associated URIs:

```            
@${name}/${path/to}[;${version}] => resource://${name}[;${version}]/${path/to}.js
```
    
```js        
require('@addon-kit/panel;1.4')  //=> resource://addon-kit;1.4/panel.js
require('@api-utils/system')     //=> resource://api-utils/system.js
```

Till then standard library modules will be included into XPI and will be available
under special URIs:

```js         
require('@addon-kit/panel')   //=> resource://jid/@modules/@addon-kit/panel.js
require('@api-utils/system')  //=> resource://jid/@modules/@api-utils/system.js
```

Note: in other words STD modules are copied to a special `@modules` folder along
with other dependencies. Also, it won't conflict with other dependencies since
only STD modules start with `@`.

#### Third party modules

Third party module dependencies are also included int XPI and are copied to a
special `@modules` folder. Since only third party modules are prefixed with `!`
`http!` or `https!` the won't conflict with other dependencies. also they will
be available under associated URLs:

```js
require('!git.io/streamer')         // => resource://jid/@modules/!git.io/streamer.js
require('http!host.com/module.js')  // => resource://http!host.com/module.js
```

## TODO:
 
- Move all SDK modules into `${SDK}/lib/`
- Make all SDK library modules require-able as follows:

```js
require("@${name}/${path}[.js][;${version}]")
require('@addon/panel;1.4')
require('@addon/system')
```
    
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
   in one of the following locations:

  1. `${PWD}/@modules/!host.com/path/to/module.js`
  2. `${PWD}/@modules/https!host.com/path/to/module.js`
  3. `${PWD}/@modules/http!host.com/path/to/module.js`
  4. `${PWD}/@modules/ftp!host.com/path/to/module.js`

If requirement is not found it will be downloaded to:
`${PWD}/@modules/!host.com/path/to/module.js` on of the
following locations:

  1. https://git.io/streamer
  2. http://git.io/streamer
  3. ftp://git.io/streamer
  4. https://git.io/streamer.js
  5. http://git.io/streamer.js
  6. ftp://git.io/streamer.js
   
*Note: That that if require term contains protocol scheme `http!git.io/streamer` then
both local / remote discovery will be limited to given protocol only.*

- Support third party assets by locating them in a special `@modules` folder
  or by downloading them there in a same exact way as in case of modules.