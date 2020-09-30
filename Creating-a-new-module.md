## Observation
* Read thoroughly [the Module Section](Architecture-overview#asynchronous-runtime-module)
* Each module must be placed according to the [project structure rules](Project-structure#modules)

## Steps
1. Copy the directory of the demo module
 * demo modules start with "A" Ex: A3DProcessing, AHapticEncoding, ATextProcessing, etc
2. Rename it accordingly
 * Directory Name, Module Files and Module configuration name should be the same
 * [Module Initialization](Architecture-overview#module-initialization)
3. [Create a Qt configuration panel if needed](Architecture-overview#module-ui---custom-configuration-panel)
 * GUI modules and all Qt code should be placed inside the ```ModuleDirectory/GUI/``` directory
 * Qt API **must not** be used outside the ```/GUI``` directory
 * WindowModules should have the following name format: ```$(ModuleName)``` + ```"Window"``` keyword
 * Adding a custom Qt configuration panel](Architecture-overview#module-ui---custom-configuration-panel)
 
## Common modules

### 3D processing modules

Please see ```Source/Modules/3DProcessing/A3DProcessing``` for more information
* Read the documentation from ```A3DProcessing.cpp```

