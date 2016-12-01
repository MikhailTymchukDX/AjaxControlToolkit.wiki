* Animation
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
        * [[ScriptAction]]



# Animation

 Animation is an abstract base class used as a starting point for all the other animations. It provides the basic mechanics for the animation (playing, pausing, stopping, timing, etc.) and leaves the actual animation to be done in the abstract methods getAnimatedValue and setValue. 



## Client properties

| Name | Description |
| --- | --- |
| [duration](#duration) |  Length of the animation in seconds. The default is 1\. <br> |
| [fps](#fps) |  Number of steps per second. The default is 25. <br> |
| [isActive](#isactive) |  A boolean value that determines whether or not animation is active. <br> |
| [isPlaying](#isplaying) |  A boolean value that determines whether or not animation is currently playing. <br> |
| [percentComplete](#percentcomplete) |  Percentage of the animation already played. <br> |
| [target](#target) |  Target Sys.UI.DomElement of the animation. If the target of this animation is null and the animation has a parent, then it will recursively use the target of the parent animation instead. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps)](#constructortarget-duration-fps) | <br> |
| [getAnimatedValue(percentage)](#getanimatedvaluepercentage) |  Determine the state of the animation after the given percentage of its duration has elapsed. <br> |
| [interpolate(start, end, percentage)](#interpolatestart-end-percentage) |  The interpolate function is used to find the appropriate value between starting and ending values given the current percentage. <br> |
| [onEnd()](#onend) |  The onEnd method is called just after the animation is played each time. <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |
| [onStep(percentage)](#onsteppercentage) |  The onStep method is called repeatedly to progress the animation through each frame. <br> |
| [pause()](#pause) |  Pause the animation if it is playing. Calling play will resume where the animation left off. <br> |
| [play()](#play) |  Play the animation from the beginning or where it was left off when paused. <br> |
| [setAnimationTarget(id)](#setanimationtargetid) |  Set the animation target by its identifier. <br> |
| [setOwner(owner)](#setownerowner) |  Makes this animation the child of another animation. <br> |
| [setValue(value)](#setvaluevalue) |  Set the current state of the animation. <br> |
| [stop(finish)](#stopfinish) |  Stop playing the animation. <br> |


## Client events

| Name | Description |
| --- | --- |
| [ended](#ended) |  Occurs each time after animation stops playing. <br> |
| [started](#started) |  Occurs each time before animation starts playing. <br> |
| [step](#step) |  Occurs on animation's each frame. <br> |


## Client properties

### duration

 Length of the animation in seconds. The default is 1\. 

_Getter name:_ get_duration()<br>_Setter name:_ set_duration(value)

### fps

 Number of steps per second. The default is 25. 

_Getter name:_ get_fps()<br>_Setter name:_ set_fps(value)

### isActive

 A boolean value that determines whether or not animation is active. 

_Getter name:_ get_isActive()

### isPlaying

 A boolean value that determines whether or not animation is currently playing. 

_Getter name:_ get_isPlaying()

### percentComplete

 Percentage of the animation already played. 

_Getter name:_ get_percentComplete()<br>_Setter name:_ set_percentComplete(value)

### target

 Target Sys.UI.DomElement of the animation. If the target of this animation is null and the animation has a parent, then it will recursively use the target of the parent animation instead. 

_**Remarks:**_ _Do not set this property in a generic Xml animation description. It should be set using either the extender's TargetControlID or the AnimationTarget property (the latter maps to Sys.Extended.UI.Animation.set\_animationTarget). The only valid way to set this property in the generic Xml animation description is to use the dynamic property TargetScript="$get('myElement')"._

_Getter name:_ get_target()<br>_Setter name:_ set_target(value)

## Client methods

### constructor(target, duration, fps)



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


### getAnimatedValue(percentage)

 Determine the state of the animation after the given percentage of its duration has elapsed. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.


### interpolate(start, end, percentage)

 The interpolate function is used to find the appropriate value between starting and ending values given the current percentage. 

_Params:_

* **start**
    * _Type:_ Number
    * _Description:_ Start of the range to interpolate.


* **end**
    * _Type:_ Number
    * _Description:_ End of the range to interpolate.


* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage completed in the range to interpolate.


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


### pause()

 Pause the animation if it is playing. Calling play will resume where the animation left off. 

_**Remarks:**_ _If this animation is the child of another, you must call pause on its parent instead._

### play()

 Play the animation from the beginning or where it was left off when paused. 

_**Remarks:**_ _If this animation is the child of another, you must call play on its parent instead._

### setAnimationTarget(id)

 Set the animation target by its identifier. 

_Params:_

* **id**
    * _Type:_ Object
    * _Description:_ ID of a Sys.UI.DomElement or Sys.UI.Control to use as the target of the animation If no Sys.UI.DomElement or Sys.UI.Control can be found for the given ID, an argument exception will be thrown.


### setOwner(owner)

 Makes this animation the child of another animation. 

_Params:_

* **owner**
    * _Type:_ Object
    * _Description:_ Parent animation.


### setValue(value)

 Set the current state of the animation. 

_Params:_

* **value**
    * _Type:_ Object
    * _Description:_ Animation state.


### stop(finish)

 Stop playing the animation. 

_**Remarks:**_ _If this animation is the child of another, you must call stop on its parent instead._

_Params:_

* **finish**
    * _Type:_ Boolean
    * _Description:_ Whether or not stopping the animation should leave the target element in a state consistent with the animation playing completely by performing the last step. The default value is true.


## Client events

### ended

 Occurs each time after animation stops playing. 

_Add event handler method:_ add_ended(handler)<br>_Remove event handler method:_ remove_ended(handler)<br>_Raise event method:_ raise_ended()



### started

 Occurs each time before animation starts playing. 

_Add event handler method:_ add_started(handler)<br>_Remove event handler method:_ remove_started(handler)<br>_Raise event method:_ raise_started()



### step

 Occurs on animation's each frame. 

_Add event handler method:_ add_step(handler)<br>_Remove event handler method:_ remove_step(handler)<br>_Raise event method:_ raise_step()


