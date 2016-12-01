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
        * InterpolatedAnimation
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



# InterpolatedAnimation (inherits [[PropertyAnimation]])

 The InterpolatedAnimation assigns a range of values between startValue and endValue to the designated property. 



## Client properties

| Name | Description |
| --- | --- |
| [endValue](#endvalue) |  Specifies the end value of the value range. <br> |
| [startValue](#startvalue) |  Specifies the start value of the value range. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, property, propertyKey, startValue, endValue)](#constructortarget-duration-fps-property-propertykey-startvalue-endvalue) | <br> |


## Client properties

### endValue

 Specifies the end value of the value range. 

_Getter name:_ get_endValue()<br>_Setter name:_ set_endValue(value)

### startValue

 Specifies the start value of the value range. 

_Getter name:_ get_startValue()<br>_Setter name:_ set_startValue(value)

## Client methods

### constructor(target, duration, fps, property, propertyKey, startValue, endValue)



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


* **property**
    * _Type:_ Object
    * _Description:_ Property of the target element to set when animating.


* **propertyKey**
    * _Type:_ Object
    * _Description:_ optional key of the property to be set (which indicates the value property[propertyKey], like style['backgroundColor']). Note that for the style property, the key must be in a JavaScript friendly format (i.e. backgroundColor instead of background-color).


* **startValue**
    * _Type:_ Object
    * _Description:_ Start of the range of values.


* **endValue**
    * _Type:_ Object
    * _Description:_ End of the range of values.

