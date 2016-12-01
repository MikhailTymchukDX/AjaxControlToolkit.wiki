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
            * ResizeAnimation
    * [[ScaleAnimation]]
    * [[Action]]
        * [[EnableAction]]
        * [[HideAction]]
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# ResizeAnimation (inherits [[ParallelAnimation]])

 The ResizeAnimation changes the size of the target from its current value to the specified width and height. 



## Client properties

| Name | Description |
| --- | --- |
| [height](#height) |  New height of the element. <br> |
| [unit](#unit) |  Length unit for the size of the target. The default value is 'px'. <br> |
| [width](#width) |  New width of the element. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, width, height, unit)](#constructortarget-duration-fps-width-height-unit) | <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |


## Client properties

### height

 New height of the element. 

_Getter name:_ get_height()<br>_Setter name:_ set_height(value)

### unit

 Length unit for the size of the target. The default value is 'px'. 

_Getter name:_ get_unit()<br>_Setter name:_ set_unit(value)

### width

 New width of the element. 

_Getter name:_ get_width()<br>_Setter name:_ set_width(value)

## Client methods

### constructor(target, duration, fps, width, height, unit)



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


* **width**
    * _Type:_ Number
    * _Description:_ New width of the target.


* **height**
    * _Type:_ Number
    * _Description:_ New height of the target.


* **unit**
    * _Type:_ String
    * _Description:_ Length unit for the size of the target. The default value is 'px'.


### onStart()

 The onStart method is called just before the animation is played each time. 
