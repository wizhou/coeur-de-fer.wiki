# Transform

By modifying the coordinate space, CSS `transform` change the shape and position of the affected content without disrupting the normal document flow.

````less
#coeur-de-fer.transform(@transform = <transform-function>, @rest...);
````

`<transform-function>` is a transformation function, as `rotate()`, `scale()`, `skew()`… 

- About [transform property](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transforms/Using_CSS_transforms)
- About [transform-function](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function)

## Transform function stacking

The `<transform-function>` CSS data type can be stacked inside the `transform` mixin using a comma `,` separated list.

````less
#coeur-de-fer.transform(<transform-function 1>, <transform-function 2>, …);
````

## Example 

We have a `div` that we want to transform using a `rotate` function.

````html
<div class="rotate">
  <p>I'm rotated</p>
</div>
````

````less
.rotate {
 #coeur-de-fer.transform(rotate(10deg));
}
````

Will be outputted as :

````css
-webkit-transform: rotate(10deg);
-moz-transform: rotate(10deg);
-ms-transform: rotate(10deg);
-o-transform: rotate(10deg);
transform: rotate(10deg);
````

## Source 

