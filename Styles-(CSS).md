## SASS

Check out the [Sass Bible](http://sass-lang.com/documentation/file.SASS_REFERENCE.html).

## Setup

All SASS files in the app get compiled down to two files: `base.min.css` and `application.min.css`.

The `base.min.css` file is inlined into the head, so keep it small. It should contain just the styles for the unsupported screen, or perhaps basic styling for a loading screen or some above-the-fold content.

The `application.min.css` file is loaded only if the browser cuts the mustard. It contains everything else

## Writing Style

We use the Trello CSS writing style. It’s specific but compact. Check out the [documentation](https://gist.github.com/bobbygrace/9e961e8982f42eb91b80). Here’s a general idea of what it looks like:

```
.component
.component.is-loading

.component-child

.component-child-grandchild
.component-child-grandchild.mod-state
```