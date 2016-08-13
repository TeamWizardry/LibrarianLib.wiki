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
* [navigation
* [GUIStyle




## Components
---
---
### ComponentVoid <sup>no JavaDocs</sup>
[component [layout [nodraw

A void component. It has no functionality beyond what's common to all GuiComponents. Usually used to store other components. Such as this hierarchy `contents (CompVoid) -> sidebar (CompVoid) -> list (CompList) -> listItem (CompVoid) -> thumbnail (CompSprite)`

---
### ComponentText <sup>no JavaDocs</sup>
[component [text [color [alignment [draw

A text component. It draws text, can change the color, can wrap, can align horizontally and vertically, can draw in unicode mode, and can draw shadows.

---
### ComponentStructure <sup>no JavaDocs</sup>
[component [color [3D [blocks [draw

A structure model component. It draws a 3D structure and can have a color multiplier. It is generally used inside a [Component3DView](#component3dview)

---
### ComponentSpriteTiled <sup>no JavaDocs</sup>
[component [color [sprite [texture [tiled [border [draw

A tiled textured component with a border. Draws an arbitrarily sized textured area with a border.

---
### ComponentSpriteCapped <sup>no JavaDocs</sup>
[component [sprite [texture [tiled [draw

A tiled textured component that has caps. Draws an arbitrarily long textured area with sprites at the ends.

---
### ComponentSprite <sup>no JavaDocs</sup>
[component [sprite [texture [color [draw

A sprite component. Draws a sprite at an arbitrary size on the screen. Stretches or squishes as necessary.

---
### ComponentSlot <sup>no JavaDocs</sup>
[component [item [stack [tooltip [draw

A slot component. Draws an itemstack and enqueues it's tooltip. Tooltip and stack size text are customizable.

---
### ComponentSlider <sup>no JavaDocs</sup>
[component [nodraw [movement [input

A sliding bar component. Used often as an input or scrollbar, has a child component that can be dragged along a line and a output that can be read.

---
### ComponentScrolledView <sup>no JavaDocs</sup>
[component [nodraw [movment [navigation

A scrolled view component. Allows components to be scrolled horizontally and vertically and uses a scissor test to cut off any components outside the scroll area.

---
### ComponentRect <sup>no JavaDocs</sup>
[component [color [draw

A colored rect component. Draws a colored rect with an optional gradient.

---
### ComponentMarkup <sup>no JavaDocs</sup>
[component [text [draw [layout

A markup view component. A view that lays out markup elements and draws them. Markup elements have their functionality defined by the caller, there's little pre-baked functionality.

---
### ComponentList
[component [layout [nodraw

A list layout component. Lays out all child elements vertically according to their logical size.

---
### ComponentGrid
[component [layout [nodraw

A grid layout component. Lays out all child elements based on a fixed size grid.

---
### ComponentCenterAlign
[component [layout [nodraw

A center alignment component. Aligns all it's children to be centered based on their logical size.

---
### Component3DView
[component [3D [layout [nodraw

A 3D view and navigation component. Displays child components in 3D and allows the user to navigate through the 3D space.

## Templates
---
---

### ButtonTemplate <sup>no JavaDocs</sup> <sup>unfinished</sup>
[template [GUIStyle [input [texture 

A template for a basic button. The button automatically adjusts to the size of the child components.

## Mixins
---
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
### ButtonMixin
[mixin [input

Adds events for the different states of a button and adds an easily hooked event for when the button is enabled and clicked.

---
### DragMixin
[mixin [input [movement

Adds draggable functionality to a component. Allows the component to be dragged with the mouse. 

---
### ScissorMixin
[mixin [OpenGL

Adds a scissor test to the component. The scissor test cuts off anything rendered outside the component's bounds as defined by the `getPos()` and `getSize()` methods.






