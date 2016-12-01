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
        * [[OpacityAction]]
        * ScriptAction



# ScriptAction (inherits [[Action]])

 The ScriptAction is used to execute arbitrary JavaScript. 



## Client properties

| Name | Description |
| --- | --- |
| [script](#script) |  JavaScript code to execute. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, script)](#constructortarget-duration-fps-script) | <br> |
| [doAction()](#doaction) |  Executes the script. <br> |


## Client properties

### script

 JavaScript code to execute. 

_Getter name:_ get_script()<br>_Setter name:_ set_script(value)

## Client methods

### constructor(target, duration, fps, script)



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


* **script**
    * _Type:_ String
    * _Description:_ JavaScript to execute.


### doAction()

 Executes the script. 
