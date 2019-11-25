## Overview
The typography system focuses on the existence of a typographical scale based on one or more ratios. It also encourages calculated line heights to simulate a baseline grid / establish vertical rhythm.

## Configuration
We'll look at 2 sections of the configuration object to learn how to manipulate the output of the typography mixins.
### Global settings
In the top level config key, there are a few settings related to typography. The first is a boolean in the `global` key:
```
'config': (
    'global': (
      'use-dynamic-scale': false
    )
```
The `use-dynamic-scale` option tells Stratus if it should print css variables in it's type-setting mixin. This setting defaults to `false`, but we'll look at this more later.

The next set of options are also in the top level `config` key under the `type` settings. Here there are 3 options, all of which take a unitless number.
* `text-size` should equal the desired font size of the body text in `px`
* `line-height` should equal the desired line height of the body text
* `rem-size` should equal the value of 1rem, used to calculate the correct measurements. This value should be understood as being in `px` as well.
```
    'type': (
      'text-size': 16,
      'line-height': 1.6,
      'rem-size': 16
    ),
```

### Type Settings
These settings help control the actual functionality of the system. The first option to look at is the `ratio` key under the `type` sub map.
```
  'type': (
    'ratio': $major-third
  )
```
This will control the ratio between each "step" of the scale. With a high ratio, the contrast in font size between the body text and header will be much greater. The best way to get a feel for ratios is to play around with it.

Next is the `scale` map. This map defines the names of each step in your type scale and how they relate to one another. We'll come back to this after we look at the `type-setting` mixin.
```
'type': (
    'scale': (
      'xlarge': 3,
      'large': 2,
      'medium': 1,
      'normal': 0,
      'small': -1,
      'xsmall': -2
    ),
```
## Type-Setting
The bread and butter of the typographical system is the `type-setting` mixin. This is used to output the calculated font size and line height of the text.
```
p {
  @include type-setting(normal);
}
```
The primary argument this mixin takes is the `$name` parameter. This will be a string and by default should reference a key from the type scale map above. This will return `x * y^z` where `x` ix the base font size, `y` is the ratio, and `z` is the value of the `$name` key in the type scale.

### Advanced options
Using SCSS maps to store name / value pairs referenced in the mixin is how the system was meant to be used. The other 2 parameters in the `type-setting` mixin exist for debugging and testing purposes.

`$step` can be used to define the step used in the calculations without referencing a map. In this case, the `$string` parameter exists to name the css variables generated if they are configured to print.

`$print-variables` can be used to override the global `use-dynamic-scale` option and force the mixin to print or ignore css variables

## Dynamic Scale
You can add a key to the configuration object to set up a secondary scale or ratio that can be used to change the typography of the project on the fly using css custom properties / css variables.

First, change the `use-dynamic-scale` option to `true`. Next, define an alternate scale or ratio:
```
$stratus-default: (
  'config': (
    'global': (
      'use-dynamic-scale': true
    )
  ),
  'type': (
    'scale': (
      'xlarge': 3,
      'large': 2,
      'medium': 1,
      'normal': 0,
      'small': -1,
      'xsmall': -2
    ),
    'scale-alt': (
      'xlarge': 5,
      'large':3
      'medium': 1,
      'normal': 0;
      'small': -1;
      'xsmall': -2
    ),
    'ratio': $major-third,
    'ratio-alt: $minor-third
  ),
);
```
It is not necessary to add both an alternate scale and ratio, and you can add as many scales and ratios as you want. Note: scales must have the same number of keys as the original `scale` map, and must have the same name to work properly.
### Implementation
To use a dynamic scale in your project, initialize each scale in their intended use. For example, we can use a different ratio on portrait and landscape screens.
```
:root {
  @include type-init;
}
@media (orientation: landscape) {
  :root {
    @include type-init($ratio: ratio-alt);
  }
}
```
The `type-init` mixin takes two parameters:
* `$scale` - determines what scale to use when calculating font sizes and line heights
* `$ratio` - determines what ratio to use when calculating font sizes and line heights

The `type-init` mixin generates css variables with the correct font sizes and line heights. By using the `type-setting` mixin as normal, it will output the font size and line height as calculated normally, but it will also print the css variable to be used too. This ensures there is a fallback if css variables are not supported.

## Thats all!
Sorry thats kind of confusing and hard to explain. I'll work on better documentation with examples in the future. If you can help make the project or its documentation better, feel free to contribute! Thanks all!