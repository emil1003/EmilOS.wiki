# Framework
Framework is the main underlying API in EmilOS, containing event handling, menu controlling etc.

### List of Functions
* framework.eventHandler( _bool_ Force load settings): The main event listener and handler, returns in the same manner as os.pullEvent().
* framework.menu( _table_ Entries, _table_ Disabled entries, _bool_ Render clock): Draws and controls a menu, returns _num_ of the selected entry.
* framework.message( _string_ Title, _string_ Text on line 1, _string_ Text on line 2, _bool_ Draw a popup, _string_ Path of the associated app): Creates a message and, if told to, creates a popup, lasting for 5 seconds.
* framework.delayedMessage( _string_ Title, _string_ Text on line 1, _string_ Text on line 2, _bool_ Draw a popup, _string_ Path of the associated app): Runs framework.message() with the arguments, the next time framework.eventHandler() is called.
* framework.registerEvent( _string_ App Name, _string_ Event, _string or "-any"_ Argument 1, _string or "-any"_ Argument 2, _string or "-any"_ Argument 3, _string or "-any"_ Argument 4, _string or "-any"_ Argument 5): Creates a rule for framework.eventHandler(), it will return "framework_customEvent" if a registered event happens, putting the returned elements in the "calledEvent" table. If EmilOS receives the event, it will start the app with the argument "-calledEvent". This is useful for receiving data in the background.
* framework.endProgram(): Must be called before the app returns to avoid false crash detection.
* framework.clearPopup(): Closes a popup. Must be called when drawing in the same space as a popup.