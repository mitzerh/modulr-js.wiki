# `bootstrap.js`

Instantiating a package is pretty straight forward. This is an important file as this is the "key" to accessing the package from other packages.

Here is a basic bootstrap configuration:

```javascript
var basic = Modulr.config({
    instance: "basic",
    baseDomain: "http://my.domain.com",
    baseUrl: "/js/basic/app",
    shim: {
        "jquery": {
            src: "//ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js",
            exports: "jQuery"
        },
        "jquery.cookie": {
            deps: ["jquery"],
            src: "//cdnjs.cloudflare.com/ajax/libs/jquery-cookie/1.4.1/jquery.cookie.min.js",
            exports: "jQuery.cookie"
        }
    }
});
```

See **#configuration** for a detailed breakdown of configuration properties.
