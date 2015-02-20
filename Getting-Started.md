# Including the Modul R file

You can choose from two flavors, the minified or unminified version of the file. They are found on the `js/` folder.

```
js/modulr.js
js/modulr.min.js
```

The latest stable release will always be at [https://github.com/mitzerh/ModulR/tree/master/js](https://github.com/mitzerh/ModulR/tree/master/js).

# Boilerplate Structure

When just starting, this is a recommended folder structure for creating a package of your application.

Demo @ [https://github.com/mitzerh/ModulR/tree/master/demo/js/basic](https://github.com/mitzerh/ModulR/tree/master/demo/js/basic):

![](https://github.com/mitzerh/ModulR/blob/master/img/basic-folder-structure.png)

```
basic/
     - app/
         + models/
         + modules/
         - main.js         			   
     - bootstrap.js         
```

You can go all out and do an MVC folder structure, but the idea behind **Modul R** is creating packages. You don't have to put all your eggs in one basket! 

Check out the `demo/js/package` for an example of creating multiple packages @ [https://github.com/mitzerh/ModulR/tree/master/demo/js/package](https://github.com/mitzerh/ModulR/tree/master/demo/js/package):

![](https://github.com/mitzerh/ModulR/blob/master/img/multiple-packages-structure.png)

From this demo sample, there are 3 separate packages: `globals`, `plugins`, and `site`.

Also, to emphasize, packages does not need to be on the same folder level, they can be anywhere. This is just for demo purposes.
