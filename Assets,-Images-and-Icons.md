Assets (images, fonts, etc) should be stored by module in an `assets` subdirectory, ie `src/modules/core/assets/image.png`.

### SVG Sprites

To use style-able `svg` through the `<use>` syntax, do the following:

1) Save an SVG with the prefix `icon-` to the `assets` folder in any module. (eg. `/core/assets/icon-helios-logo.svg`).

2) Run `gulp svgInject` to auto-inject svg files into `index.html`.

3) Reference the symbol definition by ID in the HTML. The ID will be the name of the file minus the filetype.

```
<svg class="icon"><use xlink:href="#icon-helios-logo"></svg>
```

4) The icon can now be styled with SASS/CSS:

```
.icon
  width: 100%
  height: 100%
  fill: black

  &:hover
    fill: orange
```

One thing to note: if you want to style the icon via CSS, make sure that there aren't any conflicting inline properties, ie `fill="#fff"`. Those properties can't be overridden.
