## Concept of Packages

There are a couple of very particular use-cases that the author have found to be a limitation of what he wanted to do in RequireJS, which is the main reason why **Modul R** was created.

Please see the detailed explanation on the [Home](Home#why-not-just-use-requirejs) page.

Also, RequireJS has too much configuration, and a lot more case-specific setup that isn't really need for the website the author is currently architecting. 

The needs:

* A simple AMD loader

* Applications as packages that can communicate with other packages without being dependent

* Be able to have multiple applications/packages spanning on different files

* Be CDN-first friendly

***As of this writing:*** Modul R is being rolled out incrementally at this author's current occupation, replacing legacy applications.