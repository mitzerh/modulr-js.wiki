## Concept of Packages

There are a couple of very particular use-cases that I have found to be a limitation of what I wanted to do in RequireJS, which is the main reason why I created **Modul R** -- and that is communicating between instances from different files.

Please see my detailed explanation on the [Home](Home#why-not-just-use-requirejs) page.

Another aspect of RequireJS that I do not like is too much configuration, and a lot more case-specific setup that I really do not need on a project. 

The needs:

* A simple AMD loader

* Applications as packages that can communicate with each other without being dependent

* Be able to have multiple applications/packages spanning on different files

* Be CDN friendly

***As of this writing:*** Modul R is being rolled out incrementally at this author's current occupation, replacing legacy applications.