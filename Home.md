# Modul R

An asynchronous module definition framework loosely based on the principles of [AMDJS](https://github.com/amdjs/amdjs-api/wiki/AMD) and similar in configuration and application to [RequireJS](http://requirejs.org/). 


## Differences from AMDJS

A quick rundown of the differences of **Modul R** based on the AMDJS documentation:

1. Module id's are defined explicitly; defining modules anonymously are not allowed.

	> **Why:** For simplistic **[[Optimization]]**. Aggregate your files, and you're done with optimization. The author also do believe explicit declaration of the module identifier is a better practice.

2. With respect to the AMDJS implementation, it does not create a `define.amd` property.

3. Global variables `define` and `require` are not reserved.  The script uses `Modulr.define` and `Modulr.require`.


## Why not just use RequireJS?

**Modul R introduces the concept of packaged instances.** Packaged instances are independent, but can communicate with other packages. Unlike RequireJS, modules/instances can be from other aggregated files included. Applications, especially large-scale implementations that requires multiple files, can benefit from this.

A large-scale development implementation example, at my current employment where we have to maintain multiple sites and sharing a global/shared file, site/channel file, and template specific files. 

```html
<!-- global files shared across multiple applications -->
<script src="//cdn.staticdomain.com/js/global.min.js"></script>
<!-- site #1 specific code -->
<script src="//cdn.staticdomain.com/js/site1.min.js"></script>
<!-- template specific code -->
<script src="//cdn.staticdomain.com/js/pages/articles.min.js"></script>
```

> **Why do you have to separate files? Can you just aggregate them all like how r.js does it for RequireJS?**
> One of the very important reasons why, is CDN delivery. As with all very high traffic sites,
>  caching is critical. In separating files, we can ensure that updates to code can propagate 
>  consistently in the CDN network. Multiple files mitigate the risk of site-wide issues in an 
>  unlikely event of bad code deployments.


**Base assumption of Modul R is that you have a CDN domain.** Advantages of CDNs are well documented, and one thing to point out here and will not really elaborate, is cookie-less requests reducing bandwidth costs. Websites with CDN typically sets up their static assets in a different dedicated domain. **Modul R** gives you an option to configure your bootstraps with a base domain where all your javascript paths will be coming from.

```js
/** example bootstrap from a site //www.hmabesa.com **/
var GlobalPackage = Modulr.config({
	// package instance name
	instance: "globalScripts",		
	// your cdn domain, different from your website domain
	baseDomain: "//cdn.hbm.com",
		
	. . .
});
```

## The Needs

A very particular use-case that the author have found to be a limitation of what he wanted to do in RequireJS, which is the main reason why **Modul R** was created, is creating multiple applications and their interaction.

Also, RequireJS has too much configuration, and a lot more case-specific setup that isn't really need for the website the author is currently architecting. 

The needs:

* A simple AMD loader

* Applications as packages that can communicate with other packages without being dependent

* Be able to have multiple applications/packages spanning on different files

* Be CDN friendly

***As of this writing:*** Modul R is being rolled out incrementally at this author's current occupation, replacing legacy applications.