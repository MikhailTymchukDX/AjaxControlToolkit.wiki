* [[Animation]]
    * [[ParentAnimation]]
        * [[ParallelAnimation]]
        * [[SequenceAnimation]]
        * [[SelectionAnimation]]
            * [[ConditionAnimation]]
            * [[CaseAnimation]]
    * [[FadeAnimation]]
        * [[FadeInAnimation]]
        * [[FadeOutAnimation]]
            * PulseAnimation
    * [[PropertyAnimation]]
        * [[DiscreteAnimation]]
        * [[InterpolatedAnimation]]
            * [[ColorAnimation]]
            * [[LengthAnimation]]
            * [[MoveAnimation]]
            * [[ResizeAnimation]]
    * [[ScaleAnimation]]
    * [[Action]]
        * [[EnableAction]]
        * [[HideAction]]
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# PulseAnimation (inherits [[SequenceAnimation]])

 The PulseAnimation fades an element in and our repeatedly to create a pulsating effect. The iterations determines how many pulses there will be (which defaults to three, but it will repeat infinitely if given zero or less). The duration property defines the duration of each fade in or fade out, not the duration of the animation as a whole. 



## Client properties

| Name | Description |
| --- | --- |
| [forceLayoutInIE](#forcelayoutinie) |  Whether or not we should force a layout to be created for Internet Explorer by giving it a width and setting its background color (the latter is required in case the user has ClearType enabled). The default value is true. This is obviously ignored when working in other browsers. <br> |
| [maximumOpacity](#maximumopacity) |  Maximum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 1\. <br> |
| [minimumOpacity](#minimumopacity) |  Minimum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 0. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, iterations, minimumOpacity, maximumOpacity, forceLayoutInIE)](#constructortarget-duration-fps-iterations-minimumopacity-maximumopacity-forcelayoutinie) | <br> |
| [setDuration(value)](#setdurationvalue) |  Override the duration property. <br> |
| [setFps(value)](#setfpsvalue) |  Override the fps property. <br> |


## Client properties

### forceLayoutInIE

 Whether or not we should force a layout to be created for Internet Explorer by giving it a width and setting its background color (the latter is required in case the user has ClearType enabled). The default value is true. This is obviously ignored when working in other browsers. 

_Getter name:_ get_forceLayoutInIE()<br>_Setter name:_ set_forceLayoutInIE(value)

### maximumOpacity

 Maximum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 1\. 

_Getter name:_ get_maximumOpacity()<br>_Setter name:_ set_maximumOpacity(value)

### minimumOpacity

 Minimum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 0. 

_Getter name:_ get_minimumOpacity()<br>_Setter name:_ set_minimumOpacity(value)

## Client methods

### constructor(target, duration, fps, iterations, minimumOpacity, maximumOpacity, forceLayoutInIE)



_Params:_

* **target**
    * _Type:_ Object
    * _Description:_ Target of the animation.


* **duration**
    * _Type:_ Number
    * _Description:_ Length of the animation in seconds. The default is 1.


* **fps**
    * _Type:_ Number
    * _Description:_ Number of steps per second. The default is 25.


* **iterations**
    * _Type:_ Number
    * _Description:_ Number of times to repeatedly play the sequence. If zero or less iterations are specified, the sequence will repeat forever. The default value is 1 iteration.


* **minimumOpacity**
    * _Type:_ Number
    * _Description:_ Minimum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 0.


* **maximumOpacity**
    * _Type:_ Number
    * _Description:_ Maximum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 1.


* **forceLayoutInIE**
    * _Type:_ Boolean
    * _Description:_ whether or not we should force a layout to be created for Internet Explorer by giving it a width and setting its background color (the latter is required in case the user has ClearType enabled). The default value is true. This is obviously ignored when working in other browsers.


### setDuration(value)

 Override the duration property. 

_Params:_

* **value**
    * _Type:_ Number
    * _Description:_ Length of the animation in seconds.


### setFps(value)

 Override the fps property. 

_Params:_

* **value**
    * _Type:_ Number
    * _Description:_ Number of steps per second..

