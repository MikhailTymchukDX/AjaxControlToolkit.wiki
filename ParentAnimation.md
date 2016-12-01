* [[Animation]]
    * ParentAnimation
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
        * [[ScriptAction]]



# ParentAnimation (inherits [[Animation]])

 The ParentAnimation serves as a base class for all animations that contain children (such as Sys.Extended.UI.Animation.ParallelAnimation, Sys.Extended.UI.SequenceAnimation, etc.). It does not actually play the animations, so any classes that inherit from it must do so. Any animation that requires nested child animations must inherit from this class, although it will likely want to inherit off of Sys.Extended.UI.Animation.ParallelAnimation or Sys.Extended.UI.SequenceAnimation which will actually play their child animations. 



## Client properties

| Name | Description |
| --- | --- |
| [animations](#animations) |  Array of child animations to be played (there are no assumptions placed on order because it will matter for some derived animations like Sys.Extended.UI.Animation.SequenceAnimation, but not for others like Sys.Extended.UI.Animation.ParallelAnimation). To manipulate the child animations, use the functions add, clear, remove, and removeAt. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [add(animation)](#addanimation) |  Add an animation as a child of this animation. <br> |
| [clear()](#clear) |  Clear the array of child animations. This will dispose the cleared child animations. <br> |
| [constructor(target, duration, fps, animations)](#constructortarget-duration-fps-animations) | <br> |
| [remove(animation)](#removeanimation) |  Remove the animation from the array of child animations. This will dispose the removed animation. <br> |
| [removeAt(index)](#removeatindex) |  Remove the animation at a given index from the array of child animations. <br> |


## Client properties

### animations

 Array of child animations to be played (there are no assumptions placed on order because it will matter for some derived animations like Sys.Extended.UI.Animation.SequenceAnimation, but not for others like Sys.Extended.UI.Animation.ParallelAnimation). To manipulate the child animations, use the functions add, clear, remove, and removeAt. 

_Getter name:_ get_target()

## Client methods

### add(animation)

 Add an animation as a child of this animation. 

_Params:_

* **animation**
    * _Type:_ Object
    * _Description:_ Child animation to add.


### clear()

 Clear the array of child animations. This will dispose the cleared child animations. 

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


### remove(animation)

 Remove the animation from the array of child animations. This will dispose the removed animation. 

_Params:_

* **animation**
    * _Type:_ Object
    * _Description:_ Child animation to remove.


### removeAt(index)

 Remove the animation at a given index from the array of child animations. 

_Params:_

* **index**
    * _Type:_ Number
    * _Description:_ Index of the child animation to remove.

