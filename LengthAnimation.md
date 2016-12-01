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
            * LengthAnimation
            * [[MoveAnimation]]
            * [[ResizeAnimation]]
    * [[ScaleAnimation]]
    * [[Action]]
        * [[EnableAction]]
        * [[HideAction]]
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# LengthAnimation (inherits [[InterpolatedAnimation]])

 The LengthAnimation is identical to Sys.Extended.UI.Animation.InterpolatedAnimation except it adds a unit to the value before assigning it to the property. 



## Client properties

| Name | Description |
| --- | --- |
| [unit](#unit) |  Unit of the interpolated values. The default value is 'px'. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, property, propertyKey, startValue, endValue, unit)](#constructortarget-duration-fps-property-propertykey-startvalue-endvalue-unit) | <br> |
| [getAnimatedValue(percentage)](#getanimatedvaluepercentage) |  Get the interpolated length value. <br> |


## Client properties

### unit

 Unit of the interpolated values. The default value is 'px'. 

_Getter name:_ get_unit()<br>_Setter name:_ set_unit(value)

## Client methods

### constructor(target, duration, fps, property, propertyKey, startValue, endValue, unit)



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


* **unit**
    * _Type:_ String
    * _Description:_ Unit of the interpolated values. The default value is 'px'.


### getAnimatedValue(percentage)

 Get the interpolated length value. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.

