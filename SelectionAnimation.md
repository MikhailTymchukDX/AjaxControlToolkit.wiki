* [[Animation]]
    * [[ParentAnimation]]
        * [[ParallelAnimation]]
        * [[SequenceAnimation]]
        * SelectionAnimation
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



# SelectionAnimation (inherits [[ParentAnimation]])

 The SelectionAnimation will run a single animation chosen from of its child animations. It is important to note that the SelectionAnimation ignores the duration and fps properties, and will let each of its child animations use any settings they please. This is a base class with no functional implementation, so consider using ConditionAnimation or CaseAnimation instead. 



## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, animations)](#constructortarget-duration-fps-animations) | <br> |
| [getSelectedIndex()](#getselectedindex) |  Get the index of the animation that is selected to be played. If this returns an index outside the bounds of the child animations array, then nothing is played. <br> |
| [onEnd()](#onend) |  The onEnd method is called just after the animation is played each time. <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |
| [onStep(percentage)](#onsteppercentage) |  The onStep method is called repeatedly to progress the animation through each frame. <br> |


## Client methods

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
    * _Description:_ Array of child animations to be played.


### getSelectedIndex()

 Get the index of the animation that is selected to be played. If this returns an index outside the bounds of the child animations array, then nothing is played. 

### onEnd()

 The onEnd method is called just after the animation is played each time. 

### onStart()

 The onStart method is called just before the animation is played each time. 

### onStep(percentage)

 The onStep method is called repeatedly to progress the animation through each frame. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.

