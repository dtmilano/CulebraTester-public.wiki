# UI Features

## Device representation

### Touch

Touching on the device representation sends the touch event to the device connected and if *RECORDING* is active it will generate the line to reproduce such event when the test is run.

Feedback about the touched View or Point is showed on the device representation screen.

Also, feedback about the screen being updated after the event was sent is indicated by the blue mask that covers the screen while finishing the operation.

![](images/features-touch.png)

### Long touch

A *long touch* can be produced by long clicking with the mouse on the device representation or using the context menu.

![](images/features-long-touch.png)

### Touch and long touch a point

Sometimes, there are applications that create there own custom Views and handle the touch events inside.

Then, if we touch using the normal [[Features#Touch]], the touch even will be generated in the center of the View and the custom View may understand it differently.

For such cases, *touch point* and *long touch point* allow more precise control of the event.

![](images/features-touch-point.png)

In this case, *SIGN UP* is not an extra button so we can use *touch point* to touch it.

### Swipe

![](images/features-swipe.png)

### Scrollables

#### Set orientation
Set the scrollable orientation so next action (i.e. fling) will use that orientation to know which direction to scroll.

![](images/features-scrollable-set-orientation.png)

#### Fling

![](images/features-scrollable-fling.png)

#### Orientation
Different orientations are supported (provided as an **In-App Purchase**).
The left menu has been collapsed to give the device representation more room.

![](images/features-orientation-landscape.png)

## Hierarchy

### Hover hierarchy

Hovering items on the hierarchy tree highlights the corresponding View on the device image.

![](images/features-hover-hierarchy.png)

If the highlight color is **magenta** the View is clickable otherwise it will be **cyan**.

This way you can even interact with **web content** which is also displayed in the hierarchy.

![](images/features-web-content.png)

## Source Code Generation

## Virtual Keyboard
### Open Notifications
Opens the Notifications bar.

![](images/features-open-notifications.png)

### Open Quick Settings
Opens Quick Settings screen.

![](images/features-open-quick-settings.png)

