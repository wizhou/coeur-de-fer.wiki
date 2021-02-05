# Rotation

Rotation are `<transform-function>`s that can rotate an element. They are used inside a [transform](https://github.com/wizhou/coeur-de-fer/wiki/Transform) property. The following rotation mixins are helper mixin. 

## rotate()

Rotates an element around a **fixed point on the 2D plane**. [More information](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotate())

- `@a` is the angle of the rotation. A positive angle denotes a clockwise rotation, a negative angle a counter-clockwise one.

````less
#coeur-de-fer.rotate(@a = <angle>);
````

## rotate3d

Rotates an element around a **fixed axis in 3D space**. [More information](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotate3d())

- `@x` is a *number* between `0`and `1` describing the x-coordinate.
- `@y` is a *number* between `0`and `1` describing the y-coordinate.
- `@z` is a *number* between `0`and `1` describing the z-coordinate.
- `@a` is an <angle> representing the angle of the rotation. A positive angle denotes a clockwise rotation, a negative angle a counter-clockwise one.

````less
#coeur-de-fer.rotate3d(@x = number, @y = number, @z = number, @a = angle);
````

## rotateX

Rotates an element around the **horizontal axis**. [More informations](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotateX())

- `@a` is the angle of the rotation. A positive angle denotes a clockwise rotation, a negative angle a counter-clockwise one.

````less
#coeur-de-fer.rotateX(@a = angle);
````

## rotateY

Rotates an element around the **vertical axis**. [More informations](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotateY())

- `@a` is the angle of the rotation. A positive angle denotes a clockwise rotation, a negative angle a counter-clockwise one.

````less
#coeur-de-fer.rotateY(@a = angle);
````

## rotateZ

Rotates an element around the **z-axis**. [More informations](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotateZ())

- `@a` is the angle of the rotation. A positive angle denotes a clockwise rotation, a negative angle a counter-clockwise one.

````less
#coeur-de-fer.rotateZ(@a = angle);
````

## Exemple

We have a div that we want to transform using a rotate function.
````html
<div class="rotate">
  <p>I'm horizontally rotated</p>
</div>
````

````less
.rotate {
 #coeur-de-fer.rotateX(10deg));
}
````

Will be outputted as :
````css
-webkit-transform: rotateX(10deg);
-moz-transform: rotateX(10deg);
-ms-transform: rotateX(10deg);
-o-transform: rotateX(10deg);
transform: rotateX(10deg);
````