# Finding the component/mixin/template you need

Tags (use Ctrl/Cmd+F to find these in the page):
* [component
* [mixin
* [template
* [movement
* [OpenGL
* [layout
* [nodraw
* [alignment
* [text
* [color
* [3D
* [tiled
* [border
* [texture
* [item
* [tooltip
* [input








---
### GlMixin.pushPopMatrix <sup>no JavaDocs</sup>
[mixin [OpenGL

Calls `GlStateManager.pushMatrix()` before drawing, pops after drawing.

---
### GlMixin.pushPopAttrib <sup>no JavaDocs</sup>
[mixin [OpenGL

Calls `GlStateManager.pushAttrib()` before drawing, pops after drawing.

---
### GlMixin.color <sup>no JavaDocs</sup>
[mixin [OpenGL [color

(includes [GlMixin.pushPopAttrib](#glmixinpushpopattrib-no-javadocs))

Changes the OpenGL color before drawing the component or it's children. Returns an `Option<Color>` that you use to specify the color

---
### GlMixin.transform <sup>no JavaDocs</sup>
[mixin [OpenGL [movement [3D

(includes [GlMixin.pushPopMatrix](#glmixinpushpopmatrix-no-javadocs))

Translates by the specified amount before drawing. Returns an `Option<Vec3d>` that you use to specify the translation.

---
### GlMixin.scale <sup>no JavaDocs</sup>
[mixin [OpenGL [movement [3D

(includes [GlMixin.pushPopMatrix](#glmixinpushpopmatrix-no-javadocs))

Scales by the specified amount before drawing. Returns an `Option<Vec3d>` that you use to specify the scale.

---
### GlMixin.rotate <sup>no JavaDocs</sup>
[mixin [OpenGL [movement [3D

(includes [GlMixin.pushPopMatrix](#glmixinpushpopmatrix-no-javadocs))

Rotates by the specified amount before drawing. Returns an `Option<Vec3d>` that you use to specify the scale.

---
### ComponentVoid <sup>no JavaDocs</sup>
[component [layout [nodraw

A void component. It has no functionality beyond what's common to all GuiComponents. Usually used to store other components. Such as this hierarchy `contents (CompVoid) -> sidebar (CompVoid) -> list (CompList) -> listItem (CompVoid) -> thumbnail (CompSprite)`

---
### ComponentText <sup>no JavaDocs</sup>
[component [text [color [alignment 

A text component. It draws text, can change the color, can wrap, can align horizontally and vertically, can draw in unicode mode, and can draw shadows.

---
### ComponentStructure <sup>no JavaDocs</sup>
[component [color [3D [blocks

A structure model component. It draws a 3D structure and can have a color multiplier. It is generally used inside a [Component3DView](#component3dview)

---
### ComponentSpriteTiled <sup>no JavaDocs</sup>
[component [color [sprite [texture [tiled [border

A tiled textured component with a border. Draws an arbitrarily sized textured area with a border.

---
### ComponentSpriteCapped <sup>no JavaDocs</sup>
[component [sprite [texture [tiled

A tiled textured component that has caps. Draws an arbitrarily long textured area with sprites at the ends.

---
### ComponentSprite <sup>no JavaDocs</sup>
[component [sprite [texture [color

A sprite component. Draws a sprite at an arbitrary size on the screen. Stretches or squishes as necessary.

---
### ComponentSlot <sup>no JavaDocs</sup>
[component [item [stack [tooltip

A slot component. Draws an itemstack and enqueues it's tooltip. Tooltip and stack size text are customizable.

---
### ComponentSliderTray <sup>no JavaDocs</sup> <sup>move out of gui API into book API</sup>
[component [nodraw [movement

A component that slides out to the left of the screen and slides back once invalidated.

---
### ComponentSlider <sup>no JavaDocs</sup>
[component [nodraw [movement [input





