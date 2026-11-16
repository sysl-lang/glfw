# glfw

[GLFW 3](https://www.glfw.org) for sysl: windows, OpenGL contexts and Vulkan surfaces, keyboard,
mouse and joystick input, monitors, time and the clipboard. Every callback is a sysl closure.

*An independent sysl package for GLFW. It is not affiliated with or endorsed by GLFW's authors or
trademark holders.*

```hocon
dependencies {
  glfw { git = "github.com/sysl-lang/glfw", version = "0.1.0" }
}
```

GLFW has to be installed, headers and all; pkg-config finds it:

```
brew install glfw
sudo apt install libglfw3-dev
```

Built and tested against GLFW 3.5.1 (Homebrew). It needs the 3.4 API or later: the Null platform,
`glfwGetPlatform`, `glfwGetWindowTitle` and the newer cursor shapes are 3.4's.

## A window

```sysl
import sh.sysl.glfw.{init, window, poll_events, terminate, KEY_ESCAPE}

main()
    init().expect("GLFW starts")

    val w = window(640, 480, "hello").expect("a window")

    w.on_key((key, _, action, _) -> if key == KEY_ESCAPE then w.set_should_close(true))

    while !w.should_close()
        w.swap_buffers()
        poll_events()

    w.destroy()
    terminate()
```

`examples/glfw-demo` draws with OpenGL through `proc_address`, and builds with
`sysl build . --lib ../..`. It needs a display.

## The two modules

- **`sh.sysl.glfw`** is what a program imports: `&Window` and `&Cursor` (each destroyed with its
  last reference, or at `destroy`), `Monitor`, the joystick and gamepad functions by slot, `Error`
  with GLFW's code and sentence, and every `GLFW_*` constant without its prefix — each one asked of
  the C compiler, none transcribed.
- **`sh.sysl.glfw.c`** is `glfw3.h` declared verbatim, with every record's layout checked against
  clang's at compile time. No shim: GLFW has no inline functions, unions or caller-allocated state.

## Callbacks

A `&Window` puts its own address in GLFW's per-window user pointer, and one trampoline per callback
kind finds the closure through it. So `glfwSetWindowUserPointer` is the binding's, not the
program's: a closure captures whatever a program would have stored there. The three library-wide
callbacks — `on_error`, `on_monitor`, `on_joystick` — keep their closures in module storage.

**A closure that captures its own window keeps the window alive**: `destroy` drops every callback
and breaks that cycle.

**`terminate` destroys every window GLFW holds**, so a `&Window` still alive after it becomes inert:
its destructor does nothing and any other method traps, rather than handing GLFW a pointer it has
freed. The same holds across a fresh `init`.

## What is not in the pleasant layer, and why

- **The user pointers** of windows, monitors and joysticks. The window's is the binding's own; a
  `Monitor` is a value with `==`, and a joystick a slot number, so a program keys its own table by
  either.
- **`glfwGetCurrentContext` as a `&Window`.** A raw pointer cannot become a counted reference;
  `Window.is_current` answers the question instead.
- **`glfwInitAllocator`.** GLFW's own allocations are no business of a sysl program. It is declared
  in `sh.sysl.glfw.c` with its `Allocator` record for a program that wants it.
- **`glfw3native.h`** (`glfwGetCocoaWindow` and the rest): a different header per platform, with
  each platform's own types. A program that needs one declares the one `extern` it needs.
- **Vulkan's types.** The Vulkan entry points are bound with Vulkan handles as `*u8` and the surface
  as a `u64`, so a program using any Vulkan binding hands its handles across with `ptr_cast`.

## Tests

`sysl test .` runs headless: every test starts GLFW on its **Null platform**, which makes windows,
a monitor, cursors and a clipboard in memory. Input cannot be synthesised there, so the input
callbacks are driven through their trampolines with the window pointer GLFW would pass. The gamma
ramp is checked against the formula GLFW's documentation states, computed on the sysl side.

## License

ISC.
