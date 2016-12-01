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
        * [[HideAction]]
        * [[StyleAction]]
        * OpacityAction
        * [[ScriptAction]]



# OpacityAction (inherits [[Action]])

 OpacityAction allows you to set the opacity of the target. 



## Client properties

| Name | Description |
| --- | --- |
| [opacity](#opacity) |  The opacity value to set to the target element. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, opacity)](#constructortarget-duration-fps-opacity) | <br> |
| [doAction()](#doaction) |  Sets the target element's opacity. <br> |


## Client properties

### opacity

 The opacity value to set to the target element. 

_Getter name:_ get_opacity()<br>_Setter name:_ set_opacity(value)

## Client methods

### constructor(target, duration, fps, opacity)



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


* **opacity**
    * _Type:_ Number
    * _Description:_ Opacity to set the target.


### doAction()

 Sets the target element's opacity. 
