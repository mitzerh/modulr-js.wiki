## Requiring Modules

Require is pretty straight-forward, nothing different from AMDJS/RequireJS.

```js
// using Modulr.require
Modulr.require([dependencyArray], [callback]);

// using package variable
MyPackage.require([dependencyArray], []);
```

* **`dependencyArray`**

  The array list of modules dependencies

* **`callback`**

  **(optional)** The callback function to run

Check out or run the [Demo](Examples#running-the-demo) for more details.