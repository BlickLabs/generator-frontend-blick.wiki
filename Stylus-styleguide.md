# Stylus styleguide

## Braces, colons and semicolons
Altough stylus has its own syntax, which is a bit different from the pure css one, you can still write your code as if you were using css and even mix both syntaxes. However, in order to avoid potencial errors whith the stylus compiler, and to make your code easier to mantain, you have to choose between the stylus syntax and css syntax, but never mix them.

```
// Do
.element
  color white
  margin-top 10px

// Do
.element {
  color: white;
  margin-top: 10px;
}

// Don't!
.element {
  color white
  margin-top 10px
}

// Don't!
.element
  color white;
  margin-top: 10px
```

## Indentation and breaklines
If you decided to use the stylus syntax, indentation is obligatory (you will have compilation errors if you don't indent your code properly), but if you chose the css one, this is not necessary. However, to keep your code legible you have to indent your code, whatever syntax you prefer to use. The prefered indentation is 2 spaces.

```
// Do
.element
  color white

// Don't!
.element
color white

// Do
.element {
  color: white;
}

// Don't!
.element {
color: white;
}
```

Additionally, add a breakline after the last declared property of a block:

```
// Do
.element
  color white

.other-element
  color white
```

```
// Don't!
.element
  color white
.other-element
  color white
```
```
// Do
.element
  color white

  .other-element
    color white
```

```
// Don't!
.element
  color white
  .other-element
    color white
```

## Variables
All variables should be declared inside **vars.styl** file and start with the $ symbol.

## Mixins
Mixins are declared with the following syntax:
```
mixin-name(parameter1, parameter2, ...) // Parameters are optional
  code
```
Once that they are declared you can use them by either parenthesis syntax or css-alike syntax.
```
// Parenthesis
.some-class
  mixin-name(parameter1, parameter2, ...)

// Css-alike
.some-class
  mixin-name parameter1 parameter2
```
There are two types of mixin, one that returns a value and the other that doesn't.
The first one must be used as a css property value and with **parenthesis syntax**, and the second one as a css propery name.
```
// If mixin returns a value
.some-class
  css-property mixin-name(parameter1, parameter2, ...)

// If mixin doesn't return a value
.some-class
  mixin-name(parameter1, parameter2, ...)
  // or
  mixin-name parameter1 parameter2
```

## Sections and media queries
Create a stylus file inside src/styl/sections/ for every nunjucks file you create in src/templates/sections/.
Try to avoid media queries inside code blocks, and instead add all your media queries at the end of the file.

```
/* index.styl */
// DO
.element
  color white
...
...
...
@media screen and (max-width: 600px)
  .element
    color black
```

```
/* index.styl */
// You can do it, but it'd be better if you don't
.element
  color white
  
  @media screen and (max-width: 600px)
    color black
```

If for any reason your media queries become too long, you can write them in a different file. If you do this, you should create a third subfolder inside src/styl/ called responsive.

```
src/
  styl/
    partials/
    responsive/
    sections/
```
Then, you have to import that file inside main.styl

```
@import 'vars'
@import 'mixins'
@import 'fonts'
@import 'utils'

@import 'base'

import_tree('./sections')
import_tree('./responsive')
```

## The remify() trick
In order to reduce the amount of code related to responsive styles, you can (and should) use the remify() mixin included in this generator. It will scale all font-sizes at certain breakpoints (you can see them inside base.styl). There are just two exceptions where you should use a pixel based font-size, since they will look too big or too small in mobile devices:

* If the font-size is less than 12px
* If the font-size is greater than 38px

For both cases, you will need to modify the font-size manually using a media query (however, you can use remify() in that media query so that you just have to change the size once and not twice or more).

If, for any reason, the calculated size doesn't look well, you will have to modify it manually.

## Inputs' padding
Since the padding of input elements should look proportional to the text inside it, you should never use pixel based paddings (you'd need to modify them manually). Instead, use **em** units. You can also use the remify() mixin, but you have to be careful with the exceptions mentioned in the previous section.

Additionally, you can use this method with a lot of paddings and margins (but not all of them) to avoid writing lots of media queries.

## Declaring custom fonts
You have to create a @font-face declaration for every font variation that you need, all of them with different attributes (inside fonts.styl). Don't use a different font-family name for each variation (they are part of the same family).

```
/* fonts.styl */
// Do
@font-face
  font-family 'Open Sans'
  font-style normal
  font-weight $normal
  src url('#') format('#')

@font-face
  font-family 'Open Sans'
  font-style italic
  font-weight $normal
  src url('#') format('#')

@font-face
  font-family 'Open Sans'
  font-style normal
  font-weight $bold
  src url('#') format('#')
```

```
/* fonts.styl */
// Don't!
@font-face
  font-family 'Open Sans Regular'
  font-style normal
  font-weight normal
  src url('#') format('#')

@font-face
  font-family 'Open Sans Regular italic'
  font-style normal
  font-weight normal
  src url('#') format('#')

@font-face
  font-family 'Open Sans Bold'
  font-style normal
  font-weight normal
  src url('#') format('#')
```
## Nested styles and !important
Try not to have more than 3 levels of nested styles and avoid using !important. If you don't follow this advice, you will have problems when trying to override styles (like in media queries).

## Vendor prefixes
You don't need to add vendor prefixes. The build:styles gulptask includes stylus-autoprefixer.