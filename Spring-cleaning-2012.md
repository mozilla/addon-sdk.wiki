Spring is in the air & it's time to do some cleanup!
There is bunch of stuff in SDK that was there for a long time from little
to no advantage to the users. Some of this stuff has being replaced with a
better alternatives and some is not really compliant with our long term
goals. Here is a list of things that fall into that group:

### 1. exports.main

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
