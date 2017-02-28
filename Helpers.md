## Helper Functions


* ###**`Modulr.version`**
  The version your page is using.

  > Note that in the case the the page tries to load multiple **Modulr** instances, the first loaded instance is used, the rest are ignored.

* ###**`Modulr.getLoadedScripts()`**

  You can use this to keep track of what files are loaded for which packages. You can simply run this function on your browser `console`.

  ![](https://github.com/mitzerh/ModulR/blob/master/img/helper-getloadedscripts.png)

  This can also help during [[Optimization]] to include specific files in your aggregation, the files found in other different paths of shim files you host.

* ###**`Modulr.setReady()`**

  You can use this to execute Modulr `ready` state prior to the DOM ready event. Useful if you want to execute inline, at the bottom of your `<body>` tag.

* ###**`Instance.loadPackage([packages], [callback])`**

  In case-specific scenarios where you need to load a package not defined in your Instance's `config.packages`, you can use this function.
  
  ```js
  // example
  Instance.loadPackage({
      "Another.Instance": "/path/to/instance/bootstrap.js"
  }, function(){
  	  Instance.require(["Another.Instance:modules/foo"], function(){
          console.log("Another.Instance is available!");
      });
  });
  ```

* ###**`Modulr.setGlobalCacheParam([string_value])`**

  When you need to append a query parameter to all scripts loaded by Modulr. By default, when defined, it will use "v" query parameter. You can use in combination with [`@cacheParam`](//github.com/mitzerh/modulr-js/wiki/Configuration#cacheparam) to use custom parameter name.

* ###**`Modulr.getGlobalCacheParam()`**

  Returns the value from setting it up @ `setGlobalCacheParam()`.
