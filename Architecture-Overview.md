# Architecture Overview

The SoV Runtime application runs in a single process but uses multiple threads for data processing and GUI interface. The main thread initialize the application and then only runs the UI interface.  
Intensive processing is executed on separate threads implemented as **modules** - general wrapper for asynchronous computational [see the module section](#asynchronous-runtime-module).

# Application Run-time Overview

## Bootstrapping
 1. Initializing OpenGL Engine and loading common resources (Main Thread)
 2. Initialize UI components with default state (Main Thread)
 3. The Controller starts each declared module in its own thread (Main Thread)
  - each module is initialized sequential
  - after the initialization phase if an UI implementation was declared, UI hooks will be added
 4. Qt GUI takes over the Main Thread
 5. Each module runs asynchronous while the UI is updated

## Graphical User Interface with Qt

* The user interface provided is implemented using the Qt library version 5.6
* After the initialization phase the main thread will only run the UI subsystem (drawing and processing UI events).
* The UI layer is a complete subsystem that can be removed at compile time if the run-time works as a background application or the application provides its own OpenGL user interface.
* The UI subsystem is designed to be completely disabled at run-time with almost no performance overhead compared to a native application without a UI layer.

## Controller

The Controller is responsible with module management and thread management
 - starts each module in a separate thread and calls the initialization directives
 - keeps references to all the declared modules
 - controls the pipeline configuration and module swapping

##### Implementation details
 - static class
 - can be access from any thread
 - provides querying for pipeline state and modules swapping

## Asynchronous Runtime Module

The **RuntimeModule** represents a wrapper for generic asynchronous computational tasks.
The whole computational model of the SoV App is based on these modules. 
Usually a module will live for as long as the application runs.

There are 2 types of modules:
* pipeline modules
  - work as part of the processing pipeline
  - expected to receive data, process it and then forward the results
* independent modules
  - don't wait for processed data but they can receive and send events

### Module Initialization

In the constructor each module implementation must be configured with a **unique name** and a `ModuleType`::type

Example for a 3D processing module:

```cpp
class A3DProcessing : public RuntimeGLModule
{
 ...
}
```

<pre>
A3DProcessing::A3DProcessing()
{
    Configure("A3DProcessing", ModuleType::M3D_PROCESSING);
}
</pre>

`ModuleType` contains a list with common module types required by the application

### Asynchronous processing loop

Each module runs asynchronous with the application for an indefinite period of time.
Processing is implemented using an infinite loop that goes through the following steps:
 1. checks if module must be paused
 2. process all the events received for this module from any other subsystem
 3. in OpenGL context is declared
  - polls OpenGL context events
  - process key/mouse events
 4. calls the user processing directive: Update()
 5. swaps OpenGL context buffer
 6. triggers an UI update event
 7. signals that a task is finished if the module runs as a task

WARNING! The processing loop for runs as fast as possible. Modules that are not part of the pipeline should manage the processing speed themselves. At the end of the Update() directive SleepFor(countMiliseconds) can be used in order to slow down to the desired speed.

### OpenGL support

* modules that require OpenGL context should extend the `RuntimeGLModule`
* each module is initialized with its own OpenGL shared context
* shared context data can be access from any other GL Module
* each module provides an OpenGL Window with input management (keyboard and mouse events)
* the `ObjectInput` class can be extended in order to accesses the same events from any object
 - after extending the class it must be registered to an existent OpenGL Window (context)
 - use the `AttachTo("ACertainOpenGLModuleMame")` method to register it on a certain window
 - treat the input inside the privided callback methods
<pre>
	virtual void OnInputUpdate(float deltaTime, int mods) {};
	virtual void OnKeyPress(int key, int mods) {};
	virtual void OnKeyRelease(int key, int mods) {};
	virtual void OnMouseMove(int mouseX, int mouseY, int deltaX, int deltaY) {};
	virtual void OnMouseBtnEvent(int mouseX, int mouseY, int button, int action, int mods) {};
</pre>
* OpenGL context is implemented using GLFW library
 - the `key`, `mods`, `button` and `action`  parameters are GLFW specific values
<pre>
	GLFW_KEY_A, GLFW_KEY_B, etc
</pre>
<pre>
	GLFW_MOUSE_BUTTON_LEFT, GLFW_MOUSE_BUTTON_LEFT, etc
	GLFW_PRESS, GLFW_RELEASE
</pre>
<pre>
	GLFW_MOD_CONTROL, GLFW_MOD_ALT, GLFW_MOD_SHIFT, GLFW_MOD_SUPER
</pre>
 - the `mods` value holds the state for multiple mod keys. Check the state for a certain button or combination using binary operations
<pre>
	if (mods == GLFW_MOD_CONTROL | GLFW_MOD_SHIFT)) {
		// do stuff
	}
</pre>

### Module Execution Mode

Modules can run in 2 different modes
* Task
  - the module is awakened
  - the loop is executed only once by a `TaskRunner`
  - after the processing is done (end of the loop) the TaskRunner is signaled
  - the module is put to sleep
* Asynchronous processing
  - the loop is executed infinitely unless is paused by an other subsystem

### Module States and Control Options

Each module can be paused and awakened from any other thread.

		virtual void Init() {};
		virtual void Clean() {};
		virtual void Start() final;
		virtual void Stop() final;
		virtual void Terminate() {};
		virtual void Pause() final;
		virtual void Resume() final;
		virtual bool Toggle() final;
		virtual void Reload() final;

### Module UI - Custom Configuration Panel

Each module can register its own UI configuration panel with support for 2-way data channel between UI interface and the module processing thread.
The UI panel is implemented as a custom Qt DockWindow with full support for the Qt API and styling through style-sheet files. Furthermore, it provides support for triggering module related events and sending custom data using the data-channel.
 
 * A custom data-channel class must be declared and used for setting up the communication channel in the constructor or the `Init()` method of the module.

<pre>
MyCustomModule::MyCustomModule()
{
	Configure("MyCustomModule", ModuleType::GENERIC);
	uiChannel = new CustomUIDataChannel();
	SetupUIChannel(uiChannel);
}
</pre>

<pre>
class CustomUIDataChannel
{
	public:
		CustomUIDataChannel() {}
	
	public:
		int someValue;
		std::string someText;
}
</pre>

#### Creating a Qt UI module window

The configuration panel must extend the `ModuleWindow` template class that requires the data channel class type as parameter.

<pre>
#include &lt;GUI/Windows/Module/ModuleWindow.h>

class CustomModuleUIPanel
	: public ModuleWindow&lt;CustomUIDataChannel>
{
	public:
		CustomModuleUIPanel
			virtual ~CustomModuleUIPanel() {};
		private:
		void InitUI();
		void UpdateUI();
};
</pre>

The UI module constructor must call the `Configure()` method the same name parameter as the configured module. 

<pre>
	Configure("MyCustomModule");
</pre>

After these steps are done, on the UI module the `appChanel` member variable will point to the same instace of `CustomUIDataChannel` that was created on the processing thread, in this example the `uiChannel` member variable.

#### Synchronization aspects

* The `CustomUIDataChannel` instance is shared between two threads running at the same time (the main thread that runs the UI and the module thread) so care must be taken when reading and writing from the data channel.
* Ideally the UI thread should only read member variables inside the `UpdateUI()` method since this is called from the ModuleThread at the end of the processing loop.
* When custom data should be transfered from the UI to the running module thread an UI event should also be emitted. On the processing thread the event will be received at the beginning of the processing loop and can be safe read.
* Additional synchronization mechanism such as `std::atomic` variables or `std::mutex` may be employed if needed but almost never should be the case for simple UI <-> Module communication.

### Module Event-System

* The configured module `name` must be an **unique string** value because it is used as communication channel for all module related events and synchronized inter-thread communication
* The system is used to receive events and/or data from UI modules or any other subsystem
* The event system is implemented as a Publish/Subscribe pattern
* Events are received only if a callback is registered on the same **messageID** that the caller is sending data
* The communication channel can be used to send or receive events with optional pass of data through a void pointer

Example for custom Module-UI events :

UI Module:
<pre>
EmitUIEvent("OpenRecordingFile", optionalDataPointer);
</pre>

RuntimeModule:
<pre>
SubscribeTo("OpenRecordingFile", [this](void *data) {
	OpenRecordingFile();
});
</pre>

### Module configuration

Modules are automatically added when configured using CMake
There are 2 files generated automatically by CMake build system

1. **SoV/Source/Modules/RegisteredModules.h** 
2. **SoV/Source/Modules/RegisteredModulesUI.h** 

`Please do not modify them manually.`

### Module Communication with other parts of the application
Communication with other parts of application must take into account that synchronization mechanism may be necessary.
A system of inter-thread data repositories is provided in order to assure safe communication between multiple running modules
