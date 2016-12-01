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
        * EnableAction
        * [[HideAction]]
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# EnableAction (inherits [[Action]])

 The EnableAction changes whether or not the target is disabled. 



## Client properties

| Name | Description |
| --- | --- |
| [enabled](#enabled) |  Whether or not the target is disabled. The default value is true. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, enabled)](#constructortarget-duration-fps-enabled) | <br> |
| [doAction()](#doaction) |  Sets the enabled property of the target. <br> |


## Client properties

### enabled

 Whether or not the target is disabled. The default value is true. 

_Getter name:_ get_enabled()<br>_Setter name:_ set_enabled(value)

## Client methods

### constructor(target, duration, fps, enabled)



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


* **enabled**
    * _Type:_ Boolean
    * _Description:_ Whether or not the target is disabled. The default value is true.


### doAction()

 Sets the enabled property of the target. 
