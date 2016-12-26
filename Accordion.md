[Demo Page](http://ajaxcontroltoolkit.devexpress.com/Accordion/Accordion.aspx)

 The Accordion control represents a series of panes that can be viewed one at a time. The control is used to create "strongly typed" access to the AccordionBehavior. Its major purpose is to structure the content in a way that the AccordionBehavior can understand it. 



## Properties

| Name | Description |
| --- | --- |
| AutoSize |  Determines how to controll resizing of the Accordion. If it is set to None, then the Accordion can grow as large or as small as necessary. If it is set to Limit, then the Accordion will always be less than or equal to its Height. If it is set to Fill then it will always be equal to its height. The default is None. <br> |
| ContentCssClass |  The default Content CSS class <br> |
| ContentTemplate |  A template for the content of databound panes <br> |
| Controls |  Prevent the Controls property from appearing in the editor (so that people will use the Panes collection instead) <br> |
| DataMember |  A member in the DataSource to bind to <br> |
| DataSource |  The data source that provides data for populating the list of AccordionPanes <br> |
| DataSourceID |  The ID of the DataControl that this control should use to retrieve its data source. When the control is bound to a DataControl, it can retrieve a data source instance on demand, and thereby attempt to work in auto-DataBind mode. <br> |
| FadeTransitions |  Whether or not to use a fade effect when transitioning between selected Accordion Panes. The default is false <br> |
| FramesPerSecond |  The number of frames per second used in animation effects' transition. This is used to tune performance when using FadeTransition, a large number of Accordion Panes, etc. The default is 30. <br> |
| HeaderCssClass |  The default Header CSS class <br> |
| HeaderSelectedCssClass |  The default selected Header CSS Class <br> |
| HeaderTemplate |  A template for the Header of databound panes <br> |
| Panes |  A collection of child panes in the Accordion <br> |
| RequireOpenedPane |  Whether or not clicking the header will close the currently opened pane (leaving all the Accordion's panes closed). The default is true <br> |
| SelectedIndex |  Index of the AccordionPane to be displayed (this property must be set before OnPreRender). The default is 0 <br> |
| SuppressHeaderPostbacks |  Whether or not we suppress the client-side click handlers of any elements (including server controls like Button or HTML elements like anchor) in the header sections of the Accordion. The default is false <br> |
| TransitionDuration |  Length of the transition animation in milliseconds. The default is 500 <br> |


## Methods

| Name | Description |
| --- | --- |
| [DataBind()](#databind) |  Bind the Accordion to its DataSource <br> |
| [FindControl(id)](#findcontrolid) |  Override FindControl to look first at this control, then check each of its child AccordionPanes for the control <br> |


## Events

| Name | Description |
| --- | --- |
| ItemCommand |  An event to raise when a command is fired <br> |
| ItemCreated |  An event to raise when an item (i.e. Pane's Header or Content) is created during data binding <br> |
| ItemDataBound |  An event to raise when an item (i.e. Pane's Header or Content) is data bound <br> |


## Client properties

| Name | Description |
| --- | --- |
| [autoSize](#autosize) |  Determines how to control resizing of the Accordion. If it is set to None, then the Accordion can grow as large or as small as necessary. If it is set to Limit, then the Accordion will always be less than or equal to its available space. If it is set to Fill, then it will always be equal to its available space. <br> |
| [fadeTransitions](#fadetransitions) |  Whether or not to fade the accordion panes when transitioning <br> |
| [framesPerSecond](#framespersecond) |  A number of steps per second in transition animations. The default value is 30 frames per second. <br> |
| [headerCssClass](#headercssclass) |  The CSS class applied to the header. <br> |
| [headerSelectedCssClass](#headerselectedcssclass) |  The CSS class applied to the selected header. <br> |
| [requireOpenedPane](#requireopenedpane) |  Whether or not clicking the header will close the currently opened pane (which leaves all the Accordion's panes closed). <br> |
| [selectedIndex](#selectedindex) |  An index of currently selected pane. <br> |
| [suppressHeaderPostbacks](#suppressheaderpostbacks) |  Whether or not we suppress the client-side click handlers of any elements (including server controls like Button or HTML elements like anchor) in the header sections of the Accordion. <br> |
| [transitionDuration](#transitionduration) |  Length of time to transition between Accordion sections in milleseconds. The default value is 250ms. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [addPane(header, content)](#addpaneheader-content) |  Create a new Accordion pane given references to its header and content divs and add it to the \_panes collection. We also wrap the content div in a new container div, add a click handler to the header div, etc. <br> |
| [getCount()](#getcount) |  Panes count. <br> |
| [getPane(index)](#getpaneindex) |  Get a specific Accordion pane given its index. If no index is provided, get the currently selected pane. <br> |


## Client events

| Name | Description |
| --- | --- |
| [selectedIndexChanged](#selectedindexchanged) |  Fires when an Accordion pane is clicked, but after Accordion changes the pane. <br> |
| [selectedIndexChanging](#selectedindexchanging) |  Fires when an Accordion pane is clicked, but before Accordion changes the pane. <br> |


## Client properties

### autoSize

 Determines how to control resizing of the Accordion. If it is set to None, then the Accordion can grow as large or as small as necessary. If it is set to Limit, then the Accordion will always be less than or equal to its available space. If it is set to Fill, then it will always be equal to its available space. 

_Getter name:_ get_autoSize()

### fadeTransitions

 Whether or not to fade the accordion panes when transitioning 

_Getter name:_ get_fadeTransitions()<br>_Setter name:_ set_fadeTransitions(value)

### framesPerSecond

 A number of steps per second in transition animations. The default value is 30 frames per second. 

_Getter name:_ get_framesPerSecond()<br>_Setter name:_ set_framesPerSecond(value)

### headerCssClass

 The CSS class applied to the header. 

_Getter name:_ get_headerCssClass()<br>_Setter name:_ set_headerCssClass(value)

### headerSelectedCssClass

 The CSS class applied to the selected header. 

_Getter name:_ get_headerSelectedCssClass()<br>_Setter name:_ get_headerSelectedCssClass(value)

### requireOpenedPane

 Whether or not clicking the header will close the currently opened pane (which leaves all the Accordion's panes closed). 

_Getter name:_ get_requireOpenedPane()<br>_Setter name:_ set_requireOpenedPane(value)

### selectedIndex

 An index of currently selected pane. 

_**Remarks:**_ _The selectedIndex property is used to track the currently visible content pane. The variable behind it is persisted via ClientState so that it can be restored on postback. If 0 <= selectedIndex < panes.Length is not true, then no pane is selected (and they all appear collapsed). While any index outside the bounds of the panes array indicates that no pane is selected, we don't automatically set the value to a sentinel like -1 (especially on the server) because it's possible for additional panes to be added at any time. We abstract this problem using the getPane() function which returns the selected pane when it's called with no arguments (and returns null when the current selected index is invalid)._

_Getter name:_ get_selectedIndex()<br>_Setter name:_ set_selectedIndex(value)

### suppressHeaderPostbacks

 Whether or not we suppress the client-side click handlers of any elements (including server controls like Button or HTML elements like anchor) in the header sections of the Accordion. 

_Getter name:_ get_suppressHeaderPostbacks()<br>_Setter name:_ set_suppressHeaderPostbacks(value)

### transitionDuration

 Length of time to transition between Accordion sections in milleseconds. The default value is 250ms. 

_Getter name:_ get_transitionDuration()<br>_Setter name:_ set_transitionDuration(value)

## Methods

### DataBind()

 Bind the Accordion to its DataSource 

### FindControl(id)

 Override FindControl to look first at this control, then check each of its child AccordionPanes for the control 

_Params:_

* **id**
    * _Type:_ String
    * _Description:_ ID of the control to find


## Client methods

### addPane(header, content)

 Create a new Accordion pane given references to its header and content divs and add it to the \_panes collection. We also wrap the content div in a new container div, add a click handler to the header div, etc. 

_Params:_

* **header**
    * _Type:_ Object
    * _Description:_ header element of the new Accordion pane


* **content**
    * _Type:_ Object
    * _Description:_ content element of the new Accordion pane


### getCount()

 Panes count. 

### getPane(index)

 Get a specific Accordion pane given its index. If no index is provided, get the currently selected pane. 

_Params:_

* **index**
    * _Type:_ Number
    * _Description:_ index of the desired Accordion pane. If the index is not provided, we use the currently selected index. In the event the provided index (or the currently selected index) is outside the bounds of the panes collection, we return null.


## Client events

### selectedIndexChanged

 Fires when an Accordion pane is clicked, but after Accordion changes the pane. 

_Add event handler method:_ add_selectedIndexChanged(handler)<br>_Remove event handler method:_ remove_selectedIndexChanged(handler)<br>_Raise event method:_ raise_selectedIndexChanged()



### selectedIndexChanging

 Fires when an Accordion pane is clicked, but before Accordion changes the pane. 

_Add event handler method:_ add_selectedIndexChanging(handler)<br>_Remove event handler method:_ remove_selectedIndexChanging(handler)<br>_Raise event method:_ raise_selectedIndexChanging()


