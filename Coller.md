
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
