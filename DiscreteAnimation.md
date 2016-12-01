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
        * DiscreteAnimation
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



# DiscreteAnimation (inherits [[PropertyAnimation]])

 The DiscreteAnimation inherits from Sys.Extended.UI.Animation.PropertyAnimation and sets the value of the property to the elements in a provided array of values. 



## Client properties

| Name | Description |
| --- | --- |
| [values](#values) |  Array of possible values of the property that will be iterated over as the animation is played <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, property, propertyKey, values)](#constructortarget-duration-fps-property-propertykey-values) | <br> |
| [getAnimatedValue(percentage)](#getanimatedvaluepercentage) |  Assign the value whose index corresponds to the current percentage. <br> |


## Client properties

### values

 Array of possible values of the property that will be iterated over as the animation is played 

_Getter name:_ get_values()<br>_Setter name:_ set_values(value)

## Client methods

### constructor(target, duration, fps, property, propertyKey, values)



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


* **values**
    * _Type:_ Object
    * _Description:_ Array of possible values of the property that will be iterated over as the animation is played.


### getAnimatedValue(percentage)

 Assign the value whose index corresponds to the current percentage. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.

