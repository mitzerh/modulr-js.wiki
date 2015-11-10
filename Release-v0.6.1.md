# Release: v0.6.2

- ***config property `masterFile` added.***

Adding a master file, initial usage is for all packages path mapping, to be defined in one place instead of repeating within bootstraps.

_Example:_

```js
// bootstrap.js
{
   packages: {
       "site": "/app/site/bootstrap.js",
       "globals": "/app/globals/bootstrap.js",
       "plugins": "/app/plugins/bootstrap.js"
   }
}
```

The problem is when more and more instances/packages are created, we keep on repetitively adding this packages property to the bootstraps. If we need to change the path of a certain package, we have to go through each bootstrap file.

```js
// bootstrap.js
{
    // master file path
    masterFile: "/path/to/master.js",
    // packages already mapped in master file
    packages: ["site", "globals", "plugins"]
}
```

```js
// master.js file mapping

Modulr.loadPackageList({
    "site": "/app/site/bootstrap.js",
    "globals": "/app/globals/bootstrap.js",
    "plugins": "/app/plugins/bootstrap.js"
});
```

With a master config file, we can change package bootstrap references in one place.