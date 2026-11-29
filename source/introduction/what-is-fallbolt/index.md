# What is Fallbolt

[**Fallbolt**](https://www.fallbolt.com) is a Real-Time 3D Development Platform for creating games and interactive applications. 
Whether you are developing games, real-time simulations, or visualizations, Fallbolt provides you with a set of tools, including a game engine, a visual editor, C++ APIs, and support for HLSL shader development to help bring your projects to life.

Fallbolt is free to use for both commercial and non-commercial projects with no engine fees or royalties. The project is funded and supported by the community through [**Patreon**](https://patreon.com/pardcode). See the [Community and Funding](#community-and-funding) section for more information.

---

## Making Native Development Approachable

Many modern game development tools aim to simplify development by moving away from compiled languages toward interpreted languages, visual scripting, and, more recently, generative AI.

Fallbolt takes a different approach, putting C++ and HLSL at its core rather than abstracting them away or treating them as secondary to visual scripting and other higher-level tools. 
These languages give developers fine-grained control over CPU and GPU execution, offering the performance and flexibility needed to build complex real-time applications.

Fallbolt aims to make working with these languages fast, convenient, and approachable through an intuitive visual editor and a streamlined workflow for writing, compiling, and iterating on code.

---

## How Development Works

Fallbolt provides an easy-to-use visual editor called **Fallbolt Studio**, which integrates a range of tools for building and configuring projects. These include the Scene Editor, Material Editor, Resource Browser, GUI Editor, and more.

![Fallbolt Studio | Scene Editor](/_static/images/fallbolt-studio-scene-editor.webp)

The typical workflow combines visual editing in Fallbolt Studio with C++ and HLSL development. Fallbolt Studio provides tools for designing scenes and managing resources, C++ is used to implement gameplay logic, and HLSL is used to develop shaders and materials.

### Visual Development with Fallbolt Studio
With Fallbolt Studio, you can:
- Design, build, and organize scenes and layers.
- Create and configure scene items (game objects) and their components.
- Import and manage resources and assets, such as meshes, textures, materials, sounds, animations, and more.
- Create and edit individual resources using integrated editors, such as the Scene Editor, Material Editor, GUI Editor, and more.
- Edit your scenes and test them directly in the editor using Edit Mode and Play Mode.
- And much more.

### C++ Development
Fallbolt Studio integrates with Visual Studio for writing and compiling C++ code.

![Fallbolt Studio | Visual C++](images/fallbolt-studio-visual-cpp.webp)

With this workflow, you can:
- Implement gameplay logic in C++.
- Compile and hot-reload C++ code while the editor is running.
- Test changes immediately in the running application (e.g. during Play Mode).

### HLSL Development
Fallbolt Studio provides a Material Editor for writing and compiling HLSL shaders.

![Fallbolt Studio | Material Editor](images/fallbolt-studio-material-editor.webp)

With it, you can:
- Create and configure materials using HLSL.
- Compile and hot-reload shader code to see changes in real time.

### Building Your Application
Once development is complete, you can click the Build button in Fallbolt Studio to build and deploy your application.

:::{admonition} Info
:class: info

For a more detailed overview of Fallbolt Studio's capabilities, see the [Features](../features/index.md#fallbolt-studio) page.
:::

---

## What Can You Build?

Fallbolt can already be used to build functional games and interactive applications, with support for:

- 3D graphics
- Scene management
- C++ scripting
- Physics
- Animation
- User interfaces
- Audio

The long-term goal is to make Fallbolt a general-purpose development platform capable of supporting a wide variety of games and interactive applications, from first-person and third-person games to strategy games and beyond.

:::{admonition} Info
:class: info

For a more detailed overview of Fallbolt's capabilities, see the [Features](../features/index.md#fallbolt) page.
:::

---

## Programming Languages

Fallbolt currently supports the following programming languages:
- *C++* is the primary programming language used to develop games and applications with Fallbolt.
- *HLSL* is used to write shaders and define material behavior.

---

## Who Is Fallbolt For?

Fallbolt is designed for teams and individuals who want to build games and interactive applications around C++ and HLSL-based workflow. It aims to make native development approachable for beginners and experienced developers, and to provide artists with intuitive visual tools for creating and refining their work.

It is particularly suited to developers who prefer working directly with code while benefiting from the convenience of an integrated visual editor, as well as technical artists interested in shader development and HLSL programming.

---

## Current Development Stage

Fallbolt is still actively being developed.

The first public release, planned for early 2027, will be an Alpha release. It should therefore be considered an early development version rather than a production-ready engine.

Many systems are already functional, but significant work remains. Areas still under development include additional core features, rendering capabilities, editor functionalities, viewport tools, further performance improvements and much more.

The Alpha is intended to give developers a way to experiment with Fallbolt, create projects, provide feedback, and help identify issues.

:::{admonition} Info
:class: info

For more information on ongoing development tasks and planned features, see the [Roadmap](https://www.fallbolt.com/roadmap) page.
:::
---

## A Long-Term Project

Fallbolt is a long-term development project. It has been built gradually over many years and continues to evolve based on development experience, experimentation, and feedback.

As development continues, the engine will grow from its initial Alpha toward a more complete and capable platform.

---

## Community and Funding

Fallbolt is an independently developed project supported and funded by its community through [**Patreon**](https://patreon.com/pardcode), a platform that allows creators to crowdfund their work.

[**PardCode**](https://www.pardcode.com), the developer and maintainer of Fallbolt, launched a Patreon page to secure the financial support needed to work on the project full-time and ensure its continued development and maintenance.

Community support helps make ongoing development possible and contributes to the long-term sustainability of the project.

:::{admonition} Info
:class: info

For more information on funding the project and supporting its development, see the [Donate](https://www.fallbolt.com/donate) page.
:::