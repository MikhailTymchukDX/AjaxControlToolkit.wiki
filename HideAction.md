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
            * [[MoveAnimation]]
            * [[ResizeAnimation]]
    * [[ScaleAnimation]]
    * [[Action]]
        * [[EnableAction]]
        * HideAction
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# HideAction (inherits [[Action]])

 The HideAction simply hides the target from view (by setting its style's display attribute to 'none') 



## Client properties

| Name | Description |
| --- | --- |
| [visible](#visible) |  True to show the target, false to hide it. The default value is false. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [.ctor(target, duration, fps, visible)](#ctortarget-duration-fps-visible) | <br> |
| [doAction()](#doaction) |  Hides the target. <br> |


## Client properties

### visible

 True to show the target, false to hide it. The default value is false. 

_Getter name:_ get_visible()<br>_Setter name:_ set_visible(value)

## Client methods

### .ctor(target, duration, fps, visible)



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


* **visible**
    * _Type:_ Boolean
    * _Description:_ true to show the target, false to hide it. The default value is false.


### doAction()

 Hides the target. 
