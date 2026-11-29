# Features
The goal of this page is to list all the applications, libraries and tools and their features provided out of the box by Fallbolt.

::::{grid} 1
:gutter: 2

:::{grid-item-card} Fallbolt
:link: fallbolt
:link-type: ref
:img-top: /_static/images/fallbolt-thumbnail.webp
:img-alt: Fallbolt
:::

:::{grid-item-card} Fallbolt Studio
:link: fallbolt-studio
:link-type: ref
:img-top: /_static/images/fallbolt-thumbnail.webp
:img-alt: Fallbolt Studio
:::

:::{grid-item-card} Fallbolt Hub
:link: fallbolt-hub
:link-type: ref
:img-top: /_static/images/fallbolt-thumbnail.webp
:img-alt: Fallbolt Hub
:::

::::

---

(fallbolt)=

## Fallbolt
A C++ game engine providing the core architecture, systems, and libraries required to develop and run games and interactive applications.

### Scene System
The Scene System provides the infrastructure for creating, organizing, managing scenes.

**Scene Management**
- Create, organize, and manage scenes and scene layers.
- Support scene switching, transitions, instantiation, and cloning.
- Provide scene serialization and deserialization.

**Item–Component Architecture**
- Represent scene objects as items composed of a hierarchy of modular components.
- Allow items to combine multiple components to provide complex functionality.
- Allow users to define item-specific logic and behaviour through Item Scripts.
- Allow users to attach Controllers to items to provide reusable functionality.

**Scene Graph**
- Handle parent–child relationships.
- Propagate local transformations through the scene hierarchy.
- Compute final world-space transformation matrices.

**Subsystem Orchestration**
- Integrate and orchestrate low-level graphics, physics, audio, animation, and input subsystems.
- Leverage specialized third-party engines and libraries to implement subsystem functionality (e.g. NVIDIA PhysX for physics subsystem).
- Expose subsystem capabilities to scene items through their respective components.
- Coordinate communication and data exchange between components and underlying systems.
- Manage subsystem initialization, execution order, updates, and synchronization.

---

### Scripting
The engine provides a C++ scripting framework for implementing gameplay logic, controlling scene items and components, and interacting with engine systems.

**C++ API**
- Provide access to C++ 20 syntax and language features.
- Expose engine functionalities.
- Support script creation and execution.

**Scripts**
- Support Scene Scripts for controlling scene-level logic.
- Support Item Scripts for implementing item-specific behaviour.
- Support GUI Scripts for handling interface logic.
- Support Animator Scripts and Animation Machine Scripts for controlling animations.

**Math Library**
- Provide mathematical types and operations.
- Support vectors, matrices, quaternion, ray, and more.

**Core Utilities**
- Provide string handling and container utilities.
- Support event-driven communication through Delegates and Events.

---

### MetaData & Reflection System
Provides a C++ metadata and reflection infrastructure for exposing, inspecting, and managing engine types and properties at runtime, enabling dynamic object manipulation, editor integration, and hot-reloading.

- C++ Metadata Compiler.
- C++ Metadata & Reflection.
  - Support for reflecting C++ classes, variables, and enums.
  - Runtime type inspection and object instantiation.
- C++ Property System.
  - Expose C++ variables as properties.
  - Support custom property attributes and tags (e.g. titles, descriptions, and other metadata).
  - Support custom getter and setter functions for data access, validation, and value control.
- C++ Hot-Reload.

---

### Graphics
Powered by a custom-built graphics engine, providing the rendering infrastructure and capabilities required to create and visualize 3D scenes.

**Core features**
  - Support Direct3D 12 API.
  - Support deferred Rendering.

**Rendering features**
  - Physically Based Rendering (PBR).  
  - Image-Based Lighting (IBL).
  - Real-time direct lighting.
    - Directional lights.
    - Point lights.
    - Spot lights.
  - GPU Skinning.
  - Instanced rendering.
  - Antialiasing.
    - FXAA.

---

### Material System
- Compile and manage HLSL shaders.
- Allow users to configure custom material input parameters.
- Support Physically Based Rendering (PBR) workflows.
- Support shader hot-reloading.

---

### Physics
Powered by NVIDIA PhysX 4, a physics simulation engine providing the core systems and functionality required to simulate physical interactions in games and applications.

**Physics simulation**
  - Rigid Body Dynamics.
  - Gravity and Forces.
  - Collision Response.
  - Raycasting.

**Physics bodies**
  - Static Bodies.
  - Dynamic Bodies.
  - Kinematic Bodies.
  - Character Controllers.

**Collision detection**
  - Basic shapes: Box, Sphere, Capsule Colliders.
  - Custom shapes: Triangle Mesh, Convex Mesh Colliders.
  - Triggers.

---

### Resource Management
- Automatically convert imported assets into engine-ready .peres resource files.
- Separate editable source data from optimized, runtime-ready binaries.
- Compile resources on demand whenever they are required by the engine.
- Maintain reliable asset references through globally unique GUIDs.
- Move, rename, or delete assets without breaking dependencies.
- Ensure resource consistency and stability across engine versions.

---

### Importing
**Mesh Importer**
- Integrate the Assimp library for mesh asset importing.
- Support FBX and OBJ formats.
- Generate static meshes, skinned meshes, skeletons, animation clips, and material resources.

**Texture Importer**
- Integrate the stb library for image loading.
- Support JPG, TGA, PNG, and HDR formats.
- Generate texture and cubemap resources.

**Font Importer**
- Support TTF font importing.
- Generate font resources.

**Audio Importer**
- Support WAV audio importing.
- Generate sound resources.

---

### Animation
Powered by a custom-built animation framework, providing the functionality required to manage, blend, play, and evaluate animations.

**Animation State Machines**
- Manage animation states and transitions.
- Evaluate animation logic and generate animation poses.
- Support Animation State Machine Scripts for controlling animation playback, extracting animation poses, and applying custom pose.

**Animation Blending**
- Blend multiple animation poses.
- Provide smooth transitions between animations.

**Animation Clips**
- Define and store individual animations.

**Skeletal Animation**
- Define and manage skeletons, bones, and hierarchical bone relationships.
- Evaluate bone transforms and propagate transformations through the skeleton hierarchy.
- Support skeletal deformation through bone skinning and vertex weights.

**Animator**
- Manage multiple Animation State Machines.
- Support Animator Scripts for retrieving and processing animation poses.
- Produce the final animation pose for the animated object.

---

### User Interface System
Provides a system for creating user interfaces using an approach inspired by HTML, CSS, and JavaScript. UI Components replace HTML elements, a CSS-like styling and layout system handles visual presentation, and C++ is used to implement UI logic and scripting.

**UI Components**
- Box.
- Image.
- Label.
- Control.

**Layout System**
- Follow CSS Flexbox layout principles.
- Support dynamic width, height, and sizing constraints.
- Support item alignment, justification, and positioning.
- Support row, column, and reverse layout directions.
- Adapt layouts to different container sizes.
- Wrap items across multiple lines.
- Provide margin, padding, and gap management.
- Support minimum and maximum dimensions.

**Style System**
- Support CSS-like style classes.
- Support CSS-like pseudo-classes, including `:hover`.
- Support rounded corners.
- Configure individual border colors and widths.
- Customize background and text colors.
- Configure font sizes.

**Clipping**
- Clip overflowing content within container boundaries.
- Support rounded clipping boundaries.
- Support nested clipping regions.

---

### Audio
Powered by a custom-built audio engine.

- Support the XAudio2 API.
- Provide Audio Emitters and Audio Listeners.
- Support both spatial (3D positional) and non-spatial (2D non-positional) audio playback.
- Support audio source volume adjustment.
- Apply distance-based volume attenuation.
- Support playback control, including starting, pausing, and stopping.

---

(fallbolt-studio)=

## Fallbolt Studio
A native C++ desktop application built with [illuxUI](https://www.pardcode.com/#illuxui), providing a multi-editor environment for developing, managing, and configuring games and applications with Fallbolt.

![Fallbolt Studio | Scene Editor](/_static/images/fallbolt-studio-scene-editor.webp)

### Features
- **Workspace Windows**: Host one or more editors within independent workspace windows.
- **Dockable Editor Tabs**: Dock, undock, and move editor tabs between workspace windows.
- **Multi-Editor Support**: Open multiple editors for different resource types simultaneously.
- **Flexible Layouts**: Arrange editor tabs across multiple workspaces and monitors.
- **Dockable Panels**: Arrange panels side by side or group them into tabbed layouts.
- **Panel Management**: Undock panels into separate windows and reposition them within their respective editors.
- **Layout Persistence**: Save and restore workspace and panel layouts across sessions.

### Editors
- Scene Editor.
- Material Editor.
- Animator Editor.
- GUI Editor.
- StyleSheet Editor.

---

(fallbolt-hub)=

## Fallbolt Hub
A desktop application built with Electron, providing a centralized hub for accessing, managing, and organizing Fallbolt's versions, projects and templates.

![Fallbolt Hub | UI](images/fallbolt-hub-ui.webp)

### Features
- **Projects Panel**: 
  - Create, open, delete, and clone Fallbolt projects.
  - List, download, install, and uninstall project templates.
- **Engine Panel**: List, download, install, and uninstall multiple Fallbolt versions.
- **Processes Panel**: Track ongoing operations, including downloads, installations, uninstallation, and project creation, deletion, and cloning.
- **Notification System**: Notify users about important announcements, available updates, and new templates.
- **Settings Panel**: Configure application preferences and settings.
- **Auto-Update**: Automatically update Fallbolt Hub when a newer version is available.