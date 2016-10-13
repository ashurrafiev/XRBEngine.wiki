
**XRB Engine** is a simple OpenGL game engine for Java, based on [LWJGL](https://www.lwjgl.org) library.

## Features (so far)

- Forward renderer
- Transform feedback
- Instanced rendering
- Asset loading from files and JARs 
- Load and compile GLSL shaders
- Load OBJ files
- Texture arrays
- Render to texture with or without multisampling
- Post processing
- Pick object under cursor
- Java2D render to GL texture (useful for text and GUI)
- GUI widgets: buttons, labels, menus
- Settings menu template: change display mode, multisampling, anisotropy level, etc.

# Setting Up the Engine

### 0. Pre-requisites

You need [Eclipse](https://eclipse.org) and [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (1.7 or later). I am using Eclipse Mars.1, so you may want to use this or later to avoid any compatibility issues.

### 1. Clone the sources

Clone the repository from git as usual.
I recommend to keep the name of the directory and the project as `XRBEngine`.
The sources contain a pre-set Eclipse project (`.project` and `.classpath` files). Once you download the assets and libs, as shown in the next step, eveything will be set up automatically.

If you don't want to use git, you can manually download a snapshot of the sources as a ZIP or TAR.GZ file from [Releases](https://github.com/ashurrafiev/XRBEngine/releases) and extract them into `XRBEngine` folder.

### 2. Download assets and libs

Download the latest `assets_and_libs.zip` from [Releases](https://github.com/ashurrafiev/XRBEngine/releases) and extract it into `XRBEngine` folder.
After this step, the project folder should look like this:

```
/example_assets
/lib
/lib_src
/src
/src_examples
.classpath
.gitattributes
.gitignore
.project
```

### 3. Import the project into Eclipse

Run Eclipse. Go to *File > Import...* and select *Existing Projects into Workspace* under the *General* category.
In the *Select root directory* box navigate to the parent folder of `XRBEngine`. XRBEngine project should appear in the list, check it.
Uncheck *Copy projects into workspace*. Click *Next*.

If everything is done correctly, the project should compile automatically and without errors.
