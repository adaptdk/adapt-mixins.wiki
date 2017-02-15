Welcome to the **Adapt Mixins** wiki!

* [Coller](#coller-grid-system---inline-block) - Grid system based on inline-blocks (Only works with minified html (which you should use))
* [CollerFloat](#collerfloat-grid-system---float) - Grid system based on floats
* [Dyncol](#dyncol-dynamic-columns---inline-block)
* [DyncolFloat](#dyncolfloat-dynamic-columns---float)
* [Media](#media-media-queries)
* Tablefix (Needs documentation)
* Clearfix (Needs documentation)

# Coller (Grid system - Inline-block)
_Author: [Mads Thines](https://github.com/mads-thines)_

#### How to use
Include on the parent of the elements where you want to create the grid system. (Everythings optional)

`@include coller;`

or

`@include coller(4, 3, 2, 1, 2%, *, alignement, $large, $medium, $small);`
* **Columns** 4,3,2,1 - is the amount of columns that will be created on the different breakpoints.
* **Margin** 2% is the margin between the rows (If you're using PostCSS autoprefixer it'll be 100% compatible when using percentage)
* **Selector** The selector's element (Only useful if there's other html tags in the same parent)
* **Alignment** The [vertical-alignment](https://developer.mozilla.org/en-US/docs/Web/CSS/vertical-align) property being used with the inline-block.
* **Breakpoints** $large, $medium, $small - The different breakpoints in pixels (Like "768px").

# CollerFloat (Grid system - Float)
_Author: [Mads Thines](https://github.com/mads-thines)_

#### How to use
Include on the parent of the elements where you want to create the grid system. (Everythings optional)

`@include collerFloat;`

or

`@include collerFloat(4, 3, 2, 1, 2%, *, $large, $medium, $small);`
* **Columns** 4,3,2,1 - is the amount of columns that will be created on the different breakpoints.
* **Margin** 2% is the margin between the rows (If you're using PostCSS autoprefixer it'll be 100% compatible when using percentage)
* **Selector** The selector's element (Only useful if there's other html tags in the same parent)
* **Breakpoints** $large, $medium, $small - The different breakpoints in pixels (Like "768px").

# Dyncol (Dynamic Columns - Inline-block)
_Author: [Mads Thines](https://github.com/mads-thines)_

#### Purpose:
Makes all elements inside of the parent to be in one row.

#### How to use
Include on the parent of the elements where you want to create the grid system. (Everythings optional)

`@include dyncol;`

or

`@include dyncol(2%, *);`
* **Margin** 2% is the margin between the rows
* **Selector** The selector's element (Only useful if there's other html tags in the same parent)

# DyncolFloat (Dynamic Columns - Float)
_Author: [Mads Thines](https://github.com/mads-thines)_

#### Purpose:
Makes all elements inside of the parent to be in one row.

#### How to use
Include on the parent of the elements where you want to create the grid system. (Everythings optional)

`@include dyncolFloat;`

or

`@include dyncolFloat(2%, *);`
* **Margin** 2% is the margin between the rows
* **Selector** The selector's element (Only useful if there's other html tags in the same parent)


# Media (Media Queries)
_Author: [Mads Thines](https://github.com/mads-thines)_

#### Purpose:
Creates media queries

#### How to use
Include on the selector where you want the media querie to work.

**With Variables**

```
$medium: 768px;   // Tablet Horizontal (iPad)`

// Medium
$medium-up: "min-width: $medium + 1px";
$medium-down: "max-width: $medium";`

body {
  @include media($medium-up) {
    background: hotpink;
  }
}
```