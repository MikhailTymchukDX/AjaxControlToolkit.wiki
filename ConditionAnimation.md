* [[Animation]]
    * [[ParentAnimation]]
        * [[ParallelAnimation]]
        * [[SequenceAnimation]]
        * [[SelectionAnimation]]
            * ConditionAnimation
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
        * [[OpacityAction]]
        * [[ScriptAction]]



# ConditionAnimation (inherits [[SelectionAnimation]])

 The ConditionAnimation is used as a control structure to play a specific child animation depending on the result of executing the conditionScript. If the conditionScript evaluates to true, the first child animation is played. If it evaluates to false, the second child animation is played (although nothing is played if a second animation is not present). 



## Client properties

| Name | Description |
| --- | --- |
| [conditionScript](#conditionscript) |  JavaScript that should evaluate to true or false to determine which child animation to play. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, animations, conditionScript)](#constructortarget-duration-fps-animations-conditionscript) | <br> |
| [getSelectedIndex()](#getselectedindex) |  Get the index of the animation that is selected to be played. If this returns an index outside the bounds of the child animations array, then nothing is played. <br> |


## Client properties

### conditionScript

 JavaScript that should evaluate to true or false to determine which child animation to play. 

_Getter name:_ get_conditionScript()<br>_Setter name:_ set_conditionScript(value)

## Client methods

### constructor(target, duration, fps, animations, conditionScript)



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


* **animations**
    * _Type:_ Object
    * _Description:_ Array of child animations to be played.


* **conditionScript**
    * _Type:_ Object
    * _Description:_ JavaScript that should evaluate to true or false to determine which child animation to play.


### getSelectedIndex()

 Get the index of the animation that is selected to be played. If this returns an index outside the bounds of the child animations array, then nothing is played. 
