Files should be grouped by feature/module, not by type: `/src/modules/<module>/file.role.ext`, ie `cats.directive.js`.

Template files should be named according to the `js` file that uses them, ie `cats.directive.html`.

Lazily create folder structure: don’t make subfolders unless there are several things that should go inside them.


Here’s an example file structure:

```
/
  [dotfiles, build tools, etc]
  README.md
  SPEC.md

  /dist

  /src

    /components    <- bower components

    /modules       <- your code here

      /core        <- the base module
        /assets
          svgdefs.svg
        /config
          routes.js
        /services
          resize.service.js
        /sass
          _variables.sass
          _functions.sass
          _base.sass
        app.js

      /small                   <- a module with just a few files,
        small.directive.js        in one folder for simplicity
        small.service.js
        small.directive.html
        small.sass
        small.css

      /big                     <- a module with lots of files, using
        /assets                   subfolders for organization
          file.jpg
        /directives
          big1.directive.js
          big2.directive.js
        /sass
          _big.sass
          _big2.sass
        /templates
          big1.directive.html
          big2.directive.html
        big.controller.js

    index.html
    style.sass
    style.css

```