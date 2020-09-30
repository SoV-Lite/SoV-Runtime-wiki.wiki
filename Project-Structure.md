# Project Structure

The main directories of the project are:
* **/Config** - runtime configuration files (will be moved into **/Resources** soon)
* **/Resources** - runtime resources organized by categories
* **/Source** - all the source files

## Source Code Directory

### /GUI
Qt Application Interface

### /Runtime
The /Runtime directory contains implementation for most of the subsystems required by the application.

* **/Data**
 - Base classes for data exchange format between pipeline modules
 - All new data exchange format must be extended from their respective base class
* **/Modules**
 - Base implementation of the Module class: *RuntimeModule* and *RuntimeGLModule*
 - Modules that assure the correct flow of data for the processing pipeline
* **/Repository**
 - Provide various implementation for thread safety data sharing between modules

### /Modules

The modules directory contains all the implementation of the computational threads required by the SoV Runtime.
Each Module must be placed inside the correct Directory based on what it does

#### Directories
* **/Demo**
 - Various demo modules and how-to
 - Not part of the final application, only available for providing examples
* **/3DProcessing**
 - modules that perform initial 3D processing using the acquired hardware data (images, motion data, etc)
* **/TextProcessing**
 - TODO
* **/AudioEncoding**
 - modules that do audio processing and output
* **/HapticEncoding**
 - modules that do haptic processing and output
