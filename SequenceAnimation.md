* [[Animation]]
    * [[ParentAnimation]]
        * [[ParallelAnimation]]
        * SequenceAnimation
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



# SequenceAnimation (inherits [[ParentAnimation]])

 The SequenceAnimation runs several animations one after the other. It can also repeat the sequence of animations for a specified number of iterations (which defaults to a single iteration, but will repeat forever if you specify zero or less iterations). Also, the SequenceAnimation cannot be a child of a Sys.Extended.UI.Animation.ParallelAnimation (or any animation inheriting from it). 



## Client properties

| Name | Description |
| --- | --- |
| [isInfinite](#isinfinite) |  A boolean value that determines whether or not animation runs in an infinite loop until it is explicitly stopped. <br> |
| [iterations](#iterations) |  Number of times to repeatedly play the sequence. If zero or less iterations are specified, the sequence will repeat forever. The default value is 1 iteration. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, animations, iterations)](#constructortarget-duration-fps-animations-iterations) |  The SequenceAnimation ignores the duration and fps properties, and will let each of its child animations use any settings they please. <br> |
| [onEnd()](#onend) |  The onEnd method is called just after the animation is played each time. <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |
| [onStep(percentage)](#onsteppercentage) |  Raises an invalid operation exception because this will only be called if a SequenceAnimation has been nested inside an Sys.Extended.UI.Animation.ParallelAnimation (or a derived type). <br> |
| [pause()](#pause) |  Pause the animation if it is playing. Calling play will resume where the animation left off. <br> |
| [play()](#play) |  Play the sequence of animations from the beginning or where it was left off when paused. <br> |
| [stop()](#stop) |  Stop playing the entire sequence of animations. <br> |


## Client properties

### isInfinite

 A boolean value that determines whether or not animation runs in an infinite loop until it is explicitly stopped. 

_Getter name:_ get_isInfinite()

### iterations

 Number of times to repeatedly play the sequence. If zero or less iterations are specified, the sequence will repeat forever. The default value is 1 iteration. 

_Getter name:_ get_iterations()<br>_Setter name:_ set_iterations(value)

## Client methods

### constructor(target, duration, fps, animations, iterations)

 The SequenceAnimation ignores the duration and fps properties, and will let each of its child animations use any settings they please. 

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


* **iterations**
    * _Type:_ Number
    * _Description:_ Number of times to repeatedly play the sequence. If zero or less iterations are specified, the sequence will repeat forever. The default value is 1 iteration.


### onEnd()

 The onEnd method is called just after the animation is played each time. 

### onStart()

 The onStart method is called just before the animation is played each time. 

### onStep(percentage)

 Raises an invalid operation exception because this will only be called if a SequenceAnimation has been nested inside an Sys.Extended.UI.Animation.ParallelAnimation (or a derived type). 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.


### pause()

 Pause the animation if it is playing. Calling play will resume where the animation left off. 

_**Remarks:**_ _If this animation is the child of another, you must call pause on its parent instead._

### play()

 Play the sequence of animations from the beginning or where it was left off when paused. 

_**Remarks:**_ _If this animation is the child of another, you must call play on its parent instead._

### stop()

 Stop playing the entire sequence of animations. 

_**Remarks:**_ _Stopping this animation will perform the last step of each child animation, thereby leaving their target elements in a state consistent with the animation playing completely. If this animation is the child of another, you must call stop on its parent instead._
