Spring is in the air & it's time to do some cleanup!
There is bunch of stuff in SDK that was there for a long time from little
to no advantage to the users. Some of this stuff has being replaced with a
better alternatives and some is not really compliant with our long term
goals. Here is a list of things that fall into that group:

## 1. exports.main

This feature is currently documented under
[Listening for Load and Unload](https://addons.mozilla.org/en-US/developers/docs/sdk/latest/dev-guide/tutorials/load-and-unload.html)
tutorial of the SDK. This feature allows authors to write an entry point
**main** function that is called on add-on startup, with several arguments
that can be used to do different things:

    #!/bin/javascript
    // called at startup
    exports.main = function (options, callbacks) {
      options.loadReason // describing the reason your add-on was loaded
      options.staticArgs // data passed as `cfx --static-args` 
      
      callbacks.print 	// prints to output
      callbacks.quit	// quits application
    };
    
    // called at shutdown
    exports.onUnload(reason) {
      reason 			// describing the reason your add-on was unloaded
    };

Now most of this can be replaced with already provided functionality:

- `options.loadReason`:`require('@packaging').loadReason` ??
  **need something better**
- `ptions.staticArgs`: This is no way an API for add-on's as users are not
  going to run `cfx run`, on the other hands it adds complexity for no benefit.
  In addition this can be accessed via `require('api-utils/system').staticArgs`.
  Most likely we'll deprecate that some time in a future as well.
- `callbacks.print`: This is redurant function as you already have `console.log`
- `callbacks.quit`: This is again not really useful for add-on's, specially in
  this forme. Also, there is more preferable laternatvie
  `require('api-utils/system').exit()`.
- `exports.onUnload`: There is `require('api-utils/unload').when(f)` for that,
  which is more preferable.

Removing this arguably useful features would allow us to start add-ons faster,
as we'll have to do load less code. That way only add-on's that depend on this
functionality will have to pay tax and load bit's of useful functionality
manually.

## 2. data & self

At the moment `self` module behavior in relation to `data` folder
is somewhat magical. What I means is that if you happen to have
another `foo` package in your packages folder that your add-on `bar`
depends upon. modules form from `bar` will get different result
when calling `require('self')` from modules of `foo`. Not only module
will be different but also a `data` folder it is associates with.
In a near future we plan to build a good system for
[module sharing](https://github.com/mozilla/addon-sdk/wiki/JEP-packageless)
module sharing without any need of packages. There for this feature
will be deprecated. Also in a future we will deprecate self module used
mainly for `require('self').data.url('./index.html')` in favor of just
`'./data/index.html'`.

## 3. traits, cortex

[Traits][traits] and [lighter][light traits] were providing an API for building
class like constructs in sdk, and [cortexs][cortex] were used to secure them,
so that they can be shared with untrasted code. Firs one will be replaced with
a newer simpler API for doing that will be used internally to implement APIs
and by users so they could subclass Panel, Widget, etc.. Also cortexs become
redurant since [namespaces][] allow string private data without risks of
exposure.

[cortex]:https://addons.mozilla.org/en-US/developers/docs/sdk/latest/packages/api-utils/cortex.html
[traits]:https://addons.mozilla.org/en-US/developers/docs/sdk/latest/packages/api-utils/traits.html
[light traits]:https://addons.mozilla.org/en-US/developers/docs/sdk/latest/packages/api-utils/light-traits.html
[heritage]:https://github.com/mozilla/addon-sdk/pull/403
[namespaces]:https://addons.mozilla.org/en-US/developers/docs/sdk/latest/packages/api-utils/namespace.html

## 4. Unified APIs

Some older low level APIs were written a long before we have being written
some of high level APIs that share same unified API for event dispatching etc..
APIs like [observer-service][] will be deprecated at some point in favor of
better alternatives implementing same event emitting APIs as rest of the code.
Also we will make sure to keep both APIs at least for one cycle so you have a
time to migrate.

[observer-service]: https://addons.mozilla.org/en-US/developers/docs/sdk/latest/packages/api-utils/observer-service.html