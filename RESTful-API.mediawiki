<div style="float:right;">
__TOC__
</div>

== Generic response ==
=== OK ===
The generic format for the response is

 { "status": "OK", ...}

=== Error ===
The generic format for the error response is

 { "status": "ERROR", "msg": "Error message", ...}


== GET method ==
=== General ===
==== culebra ====
Invokes the main culebra UI.

[[images/culebra-ui.png]]

==== help ====
Shows some help about the basic commands.
Help can also be obtained from the UI.

=== Assets ===
Gets the Android asset specified by the path that follows.

For example:
<code>/Assets/path/to/file.txt</code>

=== Device ===
==== getArt ====
Gets the device art.
{|
! parameter !! description !! example 
|-
| model     || The device model || <code>model=nexus_4</code>
|}
==== getDisplayMetrics ====
==== getDisplayRealSize ====
Gets some information about the real size of the device display and other useful information.

For example the response is:

 { "device": "mako", "x": 768, "y": 1280, "artWidth": 428, "artHeight": 830, "screenshotWidth": 384, "screenshotX": 21, "screenshotY": 93 }

=== Javascript ===
=== Storage ===
=== Template ===
=== UiAutomatorHelper ===
==== quit ====
Quits the Instrumentation and Service.

=== UiDevice ===
==== click ====
===== using coordinates =====
Clicks at the specified position.

{|
! parameter !! description !! example 
|-
| x    || x             || <code>x=100</code>
|-
| y    || y             || <code>y=100</code>
|}

===== using oid =====
Clicks on the specified object. The target object should have been found using [[RESTful-API#findObject]].

{|
! parameter !! description !! example 
|-
| oid    || the OID            || <code>oid=100</code>
|}
==== dumpWindowHierarchy ====
Dumps the window hierarchy. If format is not specified the dump is XML.

{|
! parameter !! description !! example 
|-
| format    || the dump format            || <code>format=JSON</code>
|}

This is an example of a JSON dump

<pre><nowiki>{"id":"hierarchy","text":"Window Hierarchy","children":[{"id":0,"resourceId":"","contentDescription":"","text":"android.widget.LinearLayout__","bounds":[0,1184,768,1280],"children":[{"id":1,"resourceId":"com.android.systemui:id/rot0","contentDescription":"","text":"android.widget.FrameLayout_com.android.systemui:id/rot0_","bounds":[0,1184,768,1280],"children":[{"id":2,"resourceId":"com.android.systemui:id/deadzone","contentDescription":"","text":"android.view.View_com.android.systemui:id/deadzone_","bounds":[0,1184,768,1280],"children":[]}</nowiki></pre>

==== findObject ====
Finds an object. The object found, if any, can be later used in other call like [[RESTful-API#click]].

===== using resourceId =====
{|
! parameter !! description !! example 
|-
| resourceId    || the resource id            || <code>resourceId=com.android.calendar:id/d0_label</code>
|}

For example the response if found is

 { "status": "OK", "oid": 1, "className": "android.widget.TextView"}

===== using selector =====
Sets the resource name criteria for matching. A UI element will be considered a match if its resource name exactly matches the '''selector''' parameter and all other criteria for this selector are met.

{|
! parameter !! description !! example
|-
| selector || the selector || <code>selector=res@com.android.calendar:id/d0_label</code>
|}

The format of the selector string is

     sel@[$]value,...

Where '''sel''' can be one of
* clickable
* depth
* desc
* res
* text
* scrollable

'''@''' replaces the '''=''' sign that is used to separate parameters and values in the URL.
If the first character of value is '''$''' then a Pattern is created.

For example the response if found is

 { "status": "OK", "oid": 1, "className": "android.widget.TextView"}

==== getCurrentPackageName ====
For example a response could be

 {"currentPackageName":"com.android.calendar"}

==== getDisplayHeight ====
For example a response could be

 {"displayHeight":1776}

==== getDisplayRotation ====
For example a response could be

 {"displayRotation":0}

==== getDisplaySizeDp ====
For example a response could be

 {"displaySizeDpX":360,"displaySizeDpY":640}

==== getDisplayWidth ====
For example a response could be

 {"displayWidth":1080}

==== getLastTraversedText ====
For example a response could be

 {"lastTraversedText":""}

==== getProductName ====
For example a response could be

 {"productName":"aosp_hammerhead"}

==== pressBack ====
Presses the BACK key.

==== pressHome ====
Presses the HOME key.

==== pressKeyCode ====
Presses a specific key code.

{|
! parameter !! description !! example 
|-
| keyCode    || the key code int value as specified in http://developer.android.com/reference/android/view/KeyEvent.html            || <code>keyCode=8</code>
|-
| metaState    || the meta state             || <code>metaState=0</code>
|}

==== pressRecentApps ====
Press the RECENT APPS button.

==== swipe ====
Produces a swipe gesture on the device.
Swipe can be invoked with 2 different set of parameters.

===== using start and end point =====
{|
! parameter !! description !! example 
|-
| startX    || origin x             || <code>startX=100</code>
|-
| startY    || origin y             || <code>startY=100</code>
|-
| endX      || finishing x          || <code>endX=500</code>
|-
| endY      || finishing y          || <code>endY=500</code>
|-
| steps     || number of steps      || <code>steps=25</code>
|}

===== using segments =====
{|
! parameter !! description !! example 
|-
| segments    || sequence of point coordinates             || <code>segments=0,0,100,100,100,500,...</code>
|-
| segmentSteps || steps between points || <code>segmentSteps=20</code>
|}

These are 3 examples of different segmentSteps

   segments = [100, 400, 300, 700, 300, 1000, 600, 1000, 800, 100]
   for s in [3, 10, 30]:
       self.vc.swipe(segments=segments, segmentSteps=s)

[[images/swipe-segmentSteps-3.png|200px]]
[[images/swipe-segmentSteps-10.png|200px]]
[[images/swipe-segmentSteps-30.png|200px]]

==== takeScreenshot ====
Takes the current screenshot of the device.

{|
! parameter !! description !! example 
|-
| scale     || the scale of the image (not supported bu UiAutomator yet) || <code>scale=0.5</code>
|-
| quality   || the quality of the image (not supported bu UiAutomator yet) || <code>quality=100</code>
|}

==== waitForWindowUpdate ====
Waits for a window content update event to occur. If a package name for the window is specified, but the current window does not have the same package name, the function returns immediately.

{|
! parameter !! description !! example 
|-
| packageName     || the package name or null || <code>packageName=com.android.calculator2</code>
|-
| timeout   || the timeout in ms || <code>timeout=1000</code>
|}
=== UiObject ===
==== setText ====
=== UiObject2 ===
==== click ====
Clicks on the specified object. The target object should have been found using [[RESTful-API#findObject]].
==== setText ====

== PUT method ==

== POST method ==
=== Javascript ===

== DELETE method ==
