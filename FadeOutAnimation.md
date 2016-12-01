* [[Animation]]
    * [[ParentAnimation]]
        * [[ParallelAnimation]]
        * [[SequenceAnimation]]
        * [[SelectionAnimation]]
            * [[ConditionAnimation]]
            * [[CaseAnimation]]
    * [[FadeAnimation]]
        * [[FadeInAnimation]]
        * FadeOutAnimation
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



# FadeOutAnimation (inherits [[FadeAnimation]])

 The FadeOutAnimation will fade the element out by moving from visible to hidden. It starts the animation at the element's current opacity. 



## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, minimumOpacity, maximumOpacity, forceLayoutInIE)](#constructortarget-duration-fps-minimumopacity-maximumopacity-forcelayoutinie) | <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |


## Client methods

### constructor(target, duration, fps, minimumOpacity, maximumOpacity, forceLayoutInIE)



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


* **minimumOpacity**
    * _Type:_ Number
    * _Description:_ Minimum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 0.


* **maximumOpacity**
    * _Type:_ Number
    * _Description:_ Maximum opacity to use when fading in or out. Its value can range from between 0 to 1\. The default value is 1.


* **forceLayoutInIE**
    * _Type:_ Boolean
    * _Description:_ whether or not we should force a layout to be created for Internet Explorer by giving it a width and setting its background color (the latter is required in case the user has ClearType enabled). The default value is true. This is obviously ignored when working in other browsers.


### onStart()

 The onStart method is called just before the animation is played each time. 
