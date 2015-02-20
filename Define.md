## Defining Modules

Module definitions in **Modul R** follows [AMDJS](https://github.com/amdjs/amdjs-api/wiki/AMD#api-specification) conventions for module definitions, but with certain differences (see [Home](Home#differences-from-amdjs)). 

There are 2 ways of defining modules:

**1. Using the generic `Modulr.define` function.**

```js
Modulr.define("[instanceId]:[moduleId]", [dependencyArray], [callabckFunction]);
```

* **`instanceId`**
  
  The package `instance` name that this module is a part of.

* **`moduleId`**

  The name of the module in this breakdown: `"[relativePathToFile]/[fileName]"`

  The same principles with AMDJS/RequireJS module naming convention. 

  **Q:** What's the advantage of having to explicitly name my modules vs. AMDJS/RequireJS?

  **A:** You don't have to complicate things with having to run a separate build process (**r.js**) with another set of configuration to [optimize](Optimization).

* **`dependencyArray`**

  The array list of modules dependencies

* **`callback`**

  **(optional)** The callback function to run

**2. Using the variable you have instantiated.**

```js
// your bootstrap.js file
// if you made a public variable for the package
var SamplePackage = Modulr.config({
    . . . .
});

// in your module.js file
SamplePackage.define("[moduleId]", [dependencyArray], [callabckFunction]);
```

In this method, you do not need to declare the `instanceId` since you are already using the package instance's `define()` method.


## Examples

```js
// bootstrap.js
var SamplePackage = Modulr.config({
    instance:"MyFirstPackage"
    . . .
});

// define with Modulr.define
Modulr.define("MyFirstPackage:modules/foobar", ["jquery"], function(){
    return "Hello Web!";
});

// define with package variable
SamplePackage.define("modules/foobar", ["jquery"], function(){
    return "Hello Web!";
});
```

Check out or run the [Demo](Examples#running-the-demo) for more details.
