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
            * [[PulseAnimation]]
    * [[PropertyAnimation]]
        * [[DiscreteAnimation]]
        * [[InterpolatedAnimation]]
            * [[ColorAnimation]]
            * [[LengthAnimation]]
            * MoveAnimation
            * [[ResizeAnimation]]
    * [[ScaleAnimation]]
    * [[Action]]
        * [[EnableAction]]
        * [[HideAction]]
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# MoveAnimation (inherits [[ParallelAnimation]])

 The MoveAnimation is used to move the target element. If the relative flag is set to true, then it treats the horizontal and vertical properties as offsets to move the element. If the relative flag is false, then it will treat the horizontal and vertical properties as coordinates on the page where the target element should be moved. It is important to note that the target must be positioned (i.e. absolutely) so that settings its top/left style attributes will change its location. 



## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, horizontal, vertical, relative, unit)](#constructortarget-duration-fps-horizontal-vertical-relative-unit) | <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |


## Client methods

### constructor(target, duration, fps, horizontal, vertical, relative, unit)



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


* **horizontal**
    * _Type:_ Number
    * _Description:_ If relative is true, this is the offset to move horizontally. Otherwise this is the x coordinate on the page where the target should be moved.


* **vertical**
    * _Type:_ Number
    * _Description:_ if relative is true, this is the offset to move vertically. Otherwise this is the y coordinate on the page where the target should be moved.


* **relative**
    * _Type:_ Boolean
    * _Description:_ true if we are moving relative to the current position, false if we are moving absolutely.


* **unit**
    * _Type:_ String
    * _Description:_ Unit of the interpolated values. The default value is 'px'.


### onStart()

 The onStart method is called just before the animation is played each time. 
