Check the page list on the right &rarr;

## Development

### Gulp

`gulp` to watch, livereload and auto-inject `sass`, `js`, and `svg` files.

`gulp build` to compile a minified production build to `dist`.

`gulp module` to create a new module.

### Bower

Bower is set up with Angular, standard Angular modules, Underscore, and Helios Frame Runner. Packages are installed to `src/components`.

NOTE: when you add a new bower dependency, or any JS file outside of `src/modules`, you’ll need to add its JS files to `config.json` so they can be injected into `index.html` by Gulp.
