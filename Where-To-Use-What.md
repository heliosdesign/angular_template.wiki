This document is here to help standardize when to use what type of file or component and where to put it.

Refer to the [Angular Style Guide](https://github.com/johnpapa/angular-styleguide).

## File Organization

### Modules

A module is mostly an organizational technique. It is any feature that is spread across more than one file. Whenever it makes sense, modules should be their own eco-system and should touch other modules as little as possible.

It is important to be flexible and scale up. If a feature is going to be pretty involved, ie have several directives or a bunch of assets, start it as a module. Otherwise just add it to core, and if it becomes larger then make it a module.

See [File Structure](File Structure)

## Angular Components

### Values & Constants

These are plain old Javascript objects that can be injected into other components.

### Directives

Logic that involves interacting with the DOM.

### Services [Service/Factory]

Logic that doesn’t involve interacting with the DOM, and/or will be shared among components.

### Controllers

The glue that holds all this stuff together.

We use the `controllerAs` syntax, as it provides a cleaner, more “javascript-y” controller behaviour ([styleguide](https://github.com/johnpapa/angular-styleguide#controllers)).

Solid explanation of `controllerAs`: [Exploring Angular 1.3: Binding to Directive Controllers](http://blog.thoughtram.io/angularjs/2015/01/02/exploring-angular-1.3-bindToController.html)

Controllers use a view-model to hold view-specific state (ie which menu is open, whether a component is visible) and functions used in the DOM. Using `controllerAs`, the view-model is the `this` object of the controller. It’s good practice to bind `this` to another variable, like `vm` or `viewData`.

```
function CustomerController() {
  var vm = this;
  vm.name = {};
  vm.sendMessage = function() { };
}
```

To use `$watch` with this syntax, just do this:

```
$scope.$watch('vm.variable', function(current, previous){ });
```

### Views

