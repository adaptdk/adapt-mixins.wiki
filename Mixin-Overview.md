Welcome to the **Adapt Mixins** wiki!

* [Coller](#coller-grid-system) - Comes in Float version `collerFloat` - [Read more](https://github.com/adaptdk/adapt-mixins/wiki/Coller)
* [Dyncol](#dyncol-dynamic-columns) - Comes in Float version `collerFloat` - [Read more](https://github.com/adaptdk/adapt-mixins/wiki/Dyncol-(Dynamic-Columns))
* [Media](#media-media-queries)
* Tablefix (Needs documentation)
* Clearfix (Needs documentation)

# Coller (Grid system)
_Author: [Mads Thines](https://github.com/mads-thines)_

#### How to use
Include on the parent of the elements where you want to create the grid system. (Everythings optional)

```scss
@include coller(4, 3, 2, 1, 2%, *, alignement, $large, $medium, $small);

or

@include coller(4, 3, 2, 1, 2%, *, $large, $medium, $small);
```

# Dyncol (Dynamic Columns)
_Author: [Mads Thines](https://github.com/mads-thines)_

#### How to use
Include on the parent of the elements where you want to create the grid system. (Everythings optional)

```scss
@include dyncol;

or

@include dyncol(2%, *);
```
* **Margin** 2% is the margin between the rows
* **Selector** The selector's element (Only useful if there's other html tags in the same parent)

# Media (Media Queries)
_Author: [Mads Thines](https://github.com/mads-thines)_

#### How to use
Include on the selector where you want the media querie to work.

```scss
/* $medium: 768px;   // Tablet Horizontal (iPad) */

/* Input */
body {
  @include media($medium up) {
    background: hotpink;
  }
}

/* Output */
@media screen and (min-width: 768px) {
  body {
    background: hotpink;
  }
}

```