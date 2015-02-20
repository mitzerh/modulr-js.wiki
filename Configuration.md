## Configuration options

* ###**`instance`**

   **(required)** The unique identifier of your application package. This is what you will define in other package configs for importing.

```js
// requirement: string; alphanumeric; 
// special characters allowed: underscores (_), dashes (-), and dots (.) only
instance: "ex.ample"
```

* ###**`baseDomain`**
  
  **(optional)** The domain for your js files. This is useful for CDN hosted assets. When not defined, its relative to what domain your page is.

```js
// requirement: valid url prefix
baseDomain: "//cdn.mysite.com/"
```

* ###**`baseUrl`**

  **(optional)** The base path of your package. This is where your base folder for your application package. Useful if your application is in levels-deep of folder path

```js
// requirement: valid path
baseUrl: "/projects/amd/packages/deep/levels/"
```

* ###**`paths`**

  **(optional)** Shortcuts to paths on your packages. Useful when the folder paths gets too long.

```js
// recommendation: to avoid unwanted override,
// prefix your path declarations with a special character.
// In this example, an @ character
paths: {
    "@mods": "/path/to/my/modules/from/baseUrl/too-long/modules"
}
```