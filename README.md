# learnopengl.com template (GLFW 3.3 + GLAD, CMake)

A minimal CMake template for following along with https://learnopengl.com.

- **GLFW**: uses your system install if `find_package(glfw3 3.3)` succeeds,
  otherwise FetchContent pulls and builds GLFW **3.3.8** automatically.
- **GLAD**: pre-generated OpenGL 3.3 **core** C loader vendored in
  `external/glad/` (no Python or web generator needed).
- **One executable per lesson**: every `src/*.cpp` becomes its own target
  named after the file. Add `src/hello_triangle.cpp`, rebuild, and you get a
  `hello_triangle` binary.
- `CMAKE_EXPORT_COMPILE_COMMANDS` is on, so `build/compile_commands.json` is
  ready for clangd. Symlink it to the project root if your setup wants it
  there: `ln -s build/compile_commands.json .`

## Build

```sh
cmake -B build
cmake --build build -j
./build/hello_window
```

## Linux note (only when FetchContent builds GLFW)

Building GLFW from source needs the X11 dev headers:

```sh
# Debian/Ubuntu
sudo apt install libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev
# Fedora
sudo dnf install libX11-devel libXrandr-devel libXinerama-devel libXcursor-devel libXi-devel
```

(If GLFW is already installed system-wide, none of this is needed.)

## Layout

```
CMakeLists.txt
src/                 one .cpp per lesson → one executable each
  hello_window.cpp
external/glad/       vendored GL 3.3 core loader
```
