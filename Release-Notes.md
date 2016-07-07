# Release Notes

Documenting official stable release builds here.

- ## v1.0
  - from stable `v0.6.3.1` build
  - **deprecated**: `v0.7` project: add page-level call for modules.
  - minor update: remove log warning if package is not in master file

- **v0.7.1.1 / v0.6.3.1**
  - bugfix: [Pull Request #37](https://github.com/mitzerh/modulr-js/pull/37)

- **v0.7.1 / v0.6.2**
  - minor release for both ***development*** and ***stable*** version
  - add option to still include packages that are not in the `masterFile` by defining an object key-value pair.

  ```js
  packages: [
    "package-in-masterFile",
    { "package-not-in-masterFile": "/path/to/package/bootstrap.js" }
  ]
  ```

- **[v0.7.0](Release v0.7.0)**
  - **DISCONTINUED DEVELOPMENT**
  - **development:** add page-level call for modules *(documentation to follow)*

***

- **[v0.6.1](Release v0.6.1)**
  
  - add `masterFile` to config properties to access package bootstrap files in one location

***

- **[v0.5.8](Release v0.5.8)**
  
  - First production release version


