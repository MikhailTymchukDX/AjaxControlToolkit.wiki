* [[Animation]]
    * [[ParentAnimation]]
        * [[ParallelAnimation]]
        * [[SequenceAnimation]]
        * [[SelectionAnimation]]
            * [[ConditionAnimation]]
            * [[CaseAnimation]]
    * FadeAnimation
        * [[FadeInAnimation]]
        * [[FadeOutAnimation]]
            * [[PulseAnimation]]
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



# FadeAnimation (inherits [[Animation]])

 The FadeAnimation is used to fade an element in or out of view, depending on the provided Sys.Extended.UI.Animation.FadeEffect, by settings its opacity. The minimum and maximum opacity values can be specified to precisely control the fade. You may also consider using FadeInAnimation or FadeOutAnimation if you know the only direction you are fading. 



## Client properties

| Name | Description |
| --- | --- |
| [effect](#effect) |  Determine whether to fade the element in or fade the element out. The possible values are FadeIn and FadeOut. The default value is FadeOut. <br> |
| [forceLayoutInIE](#forcelayoutinie) |  Whether or not we should force a layout to be created for Internet Explorer by giving it a width and setting its background color (the latter is required in case the user has ClearType enabled). The default value is true. This is obviously ignored when working in other browsers. <br> |
| [maximumOpacity](#maximumopacity) |  Maximum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 1\. <br> |
| [minimumOpacity](#minimumopacity) |  Minimum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 0. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, effect, minimumOpacity, maximumOpacity, forceLayoutInIE)](#constructortarget-duration-fps-effect-minimumopacity-maximumopacity-forcelayoutinie) | <br> |
| [getAnimatedValue(percentage)](#getanimatedvaluepercentage) |  Determine the current opacity after the given percentage of its duration has elapsed. <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |
| [setStartValue(value)](#setstartvaluevalue) |  Set the start value (so that child animations can set the current opacity as the start value when fading in or out). <br> |
| [setValue(value)](#setvaluevalue) |  Set the current opacity of the element. <br> |


## Client properties

### effect

 Determine whether to fade the element in or fade the element out. The possible values are FadeIn and FadeOut. The default value is FadeOut. 

_Getter name:_ get_effect()<br>_Setter name:_ set_effect(value)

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

### constructor(target, duration, fps, effect, minimumOpacity, maximumOpacity, forceLayoutInIE)



_Params:_

* **target**
    * _Type:_ Object
    * _Description:_ Length of the animation in seconds. The default is 1.


* **duration**
    * _Type:_ Number
    * _Description:_ Length of the animation in seconds. The default is 1.


* **fps**
    * _Type:_ Number
    * _Description:_ Number of steps per second. The default is 25.


* **effect**
    * _Type:_ Object
    * _Description:_ determine whether to fade the element in or fade the element out. The possible values are FadeIn and FadeOut. The default value is FadeOut.


* **minimumOpacity**
    * _Type:_ Number
    * _Description:_ Minimum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 0.


* **maximumOpacity**
    * _Type:_ Number
    * _Description:_ Maximum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 1.


* **forceLayoutInIE**
    * _Type:_ Boolean
    * _Description:_ whether or not we should force a layout to be created for Internet Explorer by giving it a width and setting its background color (the latter is required in case the user has ClearType enabled). The default value is true. This is obviously ignored when working in other browsers.


### getAnimatedValue(percentage)

 Determine the current opacity after the given percentage of its duration has elapsed. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.


### onStart()

 The onStart method is called just before the animation is played each time. 

### setStartValue(value)

 Set the start value (so that child animations can set the current opacity as the start value when fading in or out). 

_Params:_

* **value**
    * _Type:_ Number
    * _Description:_ Opacity to start fade animation with.


### setValue(value)

 Set the current opacity of the element. 

_Params:_

* **value**
    * _Type:_ Number
    * _Description:_ Current opacity (as retreived from getAnimatedValue).

