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
    * ScaleAnimation
    * [[Action]]
        * [[EnableAction]]
        * [[HideAction]]
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# ScaleAnimation (inherits [[Animation]])

 The ScaleAnimation scales the size of the target element by the given scaleFactor (i.e. a scaleFactor of .5 will shrink it in half and a scaleFactor of 2.0 will double it). If scaleFont is true, the size of the font will also scale with the element. If center is true, then the element's center will not move as it is scaled. It is important to note that the target must be positioned (i.e. absolutely) so that setting its top/left properties will change its location in order for center to have an effect. 



## Client properties

| Name | Description |
| --- | --- |
| [center](#center) |  Whether the target should stay centered while scaling. <br> |
| [fontUnit](#fontunit) |  Unit of the font, which is only used if scaleFont is true. The default value is 'pt'. <br> |
| [scaleFactor](#scalefactor) |  The amount to scale the target (a scaleFactor of .5 will shrink it in half and a scaleFactor of 2.0 will double it). The default value is 1, which does no scaling. <br> |
| [scaleFont](#scalefont) |  Whether the font should be scaled along with the size. <br> |
| [unit](#unit) |  Length unit for the size of the target. The default value is 'px'. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, scaleFactor, unit, center, scaleFont, fontUnit)](#constructortarget-duration-fps-scalefactor-unit-center-scalefont-fontunit) | <br> |
| [getAnimatedValue(percentage)](#getanimatedvaluepercentage) |  Get the amount to scale the target. <br> |
| [onEnd()](#onend) |  The onEnd method is called just after the animation is played each time. <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |
| [setValue(scale)](#setvaluescale) |  Scale the target by the given percentage. <br> |


## Client properties

### center

 Whether the target should stay centered while scaling. 

_Getter name:_ get_center()<br>_Setter name:_ set_center(value)

### fontUnit

 Unit of the font, which is only used if scaleFont is true. The default value is 'pt'. 

_Getter name:_ get_fontUnit()<br>_Setter name:_ set_fontUnit(value)

### scaleFactor

 The amount to scale the target (a scaleFactor of .5 will shrink it in half and a scaleFactor of 2.0 will double it). The default value is 1, which does no scaling. 

_Getter name:_ get_scaleFactore()<br>_Setter name:_ set_scaleFactore(value)

### scaleFont

 Whether the font should be scaled along with the size. 

_Getter name:_ get_scaleFont()<br>_Setter name:_ set_scaleFont(value)

### unit

 Length unit for the size of the target. The default value is 'px'. 

_Getter name:_ get_unit()<br>_Setter name:_ set_unit(value)

## Client methods

### constructor(target, duration, fps, scaleFactor, unit, center, scaleFont, fontUnit)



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


* **scaleFactor**
    * _Type:_ Number
    * _Description:_ The amount to scale the target (a scaleFactor of .5 will shrink it in half and a scaleFactor of 2.0 will double it). The default value is 1, which does no scaling.


* **unit**
    * _Type:_ String
    * _Description:_ Length unit for the size of the target. The default value is 'px'.


* **center**
    * _Type:_ Boolean
    * _Description:_ Whether the target should stay centered while scaling.


* **scaleFont**
    * _Type:_ Boolean
    * _Description:_ Whether the font should be scaled along with the size.


* **fontUnit**
    * _Type:_ String
    * _Description:_ Unit of the font, which is only used if scaleFont is true. The default value is 'pt'.


### getAnimatedValue(percentage)

 Get the amount to scale the target. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.


### onEnd()

 The onEnd method is called just after the animation is played each time. 

### onStart()

 The onStart method is called just before the animation is played each time. 

### setValue(scale)

 Scale the target by the given percentage. 

_Params:_

* **scale**
    * _Type:_ Number
    * _Description:_ Percentage to scale the target.

