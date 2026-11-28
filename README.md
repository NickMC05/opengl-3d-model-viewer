# OpenGL 3D Model Viewer

A C++ application that uses OpenGL to load and render 3D models. The project includes custom camera, mesh, texture, model, and shader code.

## Technology

- C++17
- OpenGL and GLSL
- GLFW
- GLAD
- GLM
- JSON-based model data

## Run the Windows build

A Windows executable and GLFW runtime library are included under `bin/`.

```text
bin/main.exe
```

Run the application from the `bin` directory so its relative paths to the models and shaders resolve.

## Build from source

The repository includes a Makefile in `bin/`. With a compatible Windows `g++` toolchain and the included dependencies, build from that directory:

```bash
cd bin
make
```

The Makefile produces `main.exe`. The project has not been verified on other operating systems; document additional supported platforms only after testing them.

## Project structure

```text
src/       Application, camera, model, mesh, texture, and shader code
shaders/   GLSL shader files
models/    3D model data
textures/  Texture assets
include/   Header dependencies
lib/       Link libraries
bin/       Windows executable, GLFW runtime, and Makefile
```

## Credits and licensing

Include the sources and licenses for any third-party libraries and model assets distributed with the project.
