* [[Animation]]
    * [[ParentAnimation]]
        * ParallelAnimation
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
        * [[ScriptAction]]



# ParallelAnimation (inherits [[ParentAnimation]])

 The ParallelAnimation plays several animations simultaneously. It inherits from Sys.Extended.UI.Animation.ParentAnimation, but makes itself the owner of all its child animations to allow the use a single timer and syncrhonization mechanisms shared with all the children (in other words, the duration properties of any child animations are ignored in favor of the parent's duration). It is very useful in creating sophisticated effects through combination of simpler animations. 



## Client methods

| Name | Description |
| --- | --- |
| [add(animation)](#addanimation) |  Add an animation as a child of this animation and make ourselves its owner. <br> |
| [constructor(target, duration, fps, animations)](#constructortarget-duration-fps-animations) | <br> |
| [onEnd()](#onend) |  Finish playing all of the child animations. <br> |
| [onStart()](#onstart) |  Get the child animations ready to play. <br> |
| [onStart(percentage)](#onstartpercentage) |  Progress the child animations through each frame. <br> |


## Client methods

### add(animation)

 Add an animation as a child of this animation and make ourselves its owner. 

_Params:_

* **animation**
    * _Type:_ Object
    * _Description:_ Child animation to add.


### constructor(target, duration, fps, animations)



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
    * _Description:_ Array of child animations.


### onEnd()

 Finish playing all of the child animations. 

### onStart()

 Get the child animations ready to play. 

### onStart(percentage)

 Progress the child animations through each frame. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.

