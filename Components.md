# Components

Components `GuiComponent` are individual objects on a GUI. You can add them to a GUI by extending `GuiBase` and adding them to the base `components` component.

## Concepts

### Tags
Components can have any number of objects as tags. You can use `.addTag(tag)` to add a tag if it doesn't exist yet, `.removeTag(tag)` to remove one if it exists, `.hasTag(tag)` to check if the component has a given tag, and `.getTags()` to get an unmodifiable set with all the component's tags.

### Data
Data is stored in a component by class, so two objects can exist with the same key as long as they are different classes. Add data using `.setData(dataClass, key, dataInstance)` and get it back using `.getData(dataClass, key)`.

### Subcomponents
Any component can have subcomponents. Subcomponents are other components nested within itself. You can add or remove subcomponents using the `.add(component)`, `.remove(component)`, and `.remove(tag)` methods. You can also process all children (does not search recursivly) that have a given tag by using `.getByTag(tag, consumerLambda)`.

### Positioning
Components can be positioned by using `.setPos(pos)` method. The position is relative to the parent component and can be negative. You can retrieve the position by using `.getPos()`.

### Size
Components can have their size changed using the `.setSize(size)` method. The use of the size is up to the component itself, though unless you set `shouldCalculateOwnHover` to false (`get/setShouldCalculateOwnHover()`) it will use the size variable to calculate whether the mouse is over the component.

### Logical size
Components also have a _logical_ size. The logical size is a bounding box instead of just a width/height. The logical size is the size of the actual content (including children) instead of the size variable which really is just a suggestion. The logical size can't be set explicitly, though you could easily make a handler to override it. <br>**Override `getContentSize()` not `getLogicalSize()` in your components, the latter calls `getContentSize()` and does further calculations on the child components**

*Note: The logical size will be used for automatic layout once that becomes a thing*

### Focused and Enabled
Focused and Enabled are two fields that do nothing to base components, but will be used to standardize some common interfaces. Focused components are components that the user is activly interacting with, such as a text field or a dropdown selector. Input-like components that aren't enabled should disable interaction. Such as a button being greyed out and unresponsive, or a text field becoming non-editable.

### Visibility
Visible is a field that toggles the visibility (gasp!) of a component. If it is false, then the component won't be drawn or recive input of any kind. It also won't be considered in logical size calculations or hover calculations.

### Invalidation
Invalidating a component means that before it's drawn the next frame it will be removed from the parent. This is mostly a method for components to self-destruct.

## Use

### Component initialization
The setup function allows you to set up a component without using temporary variables. The `.setup()` function takes a lambda as a parameter and runs it immediatly with the component as a parameter.

```java
components.add(new ComponentText(x, y).setup( (c) -> {
    /* add initialization code here */
} ));
```