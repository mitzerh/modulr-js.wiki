## Optimization Recommendations

There is no need for a specific optimizer script. You can simply use any of your concat or aggregation build processes. 

An example concat process from this author's generated aggregates in the [demo](https://github.com/mitzerh/ModulR/tree/master/demo/js/aggregate), is using GruntJS `grunt-contrib-concat`:

```js
concat: {

    demo: {
        options: {
            separator: ';'
        },
        // just include all the js files in the application folder!
        files: {
            "demo/js/aggregate/basic.js": [
                "demo/js/basic/**/*.js"
            ],
            "demo/js/aggregate/globals.js": [
                "demo/js/package/globals/**/*.js"
            ],
            "demo/js/aggregate/plugins.js": [
                "demo/js/package/plugins/**/*.js"
            ],
            "demo/js/aggregate/site.js": [
                "demo/js/package/site/**/*.js"
            ]
        }
    }
}
```

