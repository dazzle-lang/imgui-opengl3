# Dear ImGui's OpenGL 3 renderer for Dazzle

[Dear ImGui](https://github.com/ocornut/imgui) 1.93.1's OpenGL 3 renderer backend,
`imgui_impl_opengl3`, for [Dazzle](https://github.com/dazzle-lang/Dazzle), over the
[imgui](https://github.com/dazzle-lang/imgui) binding: it draws each frame's
`imgui::DrawData` with OpenGL 3, and makes, updates and destroys the textures ImGui asks
for, the font atlas first. A platform backend feeds ImGui the window and its input beside
it: [`imgui-sdl2`](https://github.com/dazzle-lang/imgui-sdl2), or a program's own.

```toml
[dependencies]
imgui         = { git = "https://github.com/dazzle-lang/imgui", version = "0.3.0" }
imgui_opengl3 = { git = "https://github.com/dazzle-lang/imgui-opengl3", version = "0.3.0" }
std           = { open = true }
```

It needs Dazzle 0.7, which until its release is a `dz` built from Dazzle's `master`. On
Dazzle 0.6, use `version = "0.2.0"`.

```dz
on start() !-> App {
    // …the window, whose GL context of OpenGL 3.2 core or later is current on this thread…
    let mut ctx = imgui::Context::create()
    let renderer = imgui_opengl3::Renderer::create(&mut ctx, "#version 150") or return
    return App{ window: window, ctx: ctx, renderer: renderer }
}

on tick(app: &mut App) -> Flow {
    app.renderer.new_frame()
    // …the platform's frame: the window's size, the time and the input…
    app.ctx.new_frame()
    // …windows and widgets…
    let data = app.ctx.render()
    app.renderer.render(&data)
    // …and the window's swap.
    return .Continue
}
```

[imgui-sdl2's example](https://github.com/dazzle-lang/imgui-sdl2/tree/master/examples/opengl3)
is a whole program over both.

`dz build` fetches this module, ImGui and the backend's source, at the commits your
project's `dazzle.lock` pins, and builds the backend against the ImGui the imgui binding
builds, for Windows, Linux and macOS, from the recipe in [`dazzle.toml`](dazzle.toml). The
backend loads OpenGL's functions itself, from the system's OpenGL library, so a program
needs no loader for it.

## What is reviewed

The binding is [`src/opengl3.dz`](src/opengl3.dz), written by hand against the backend's
header in ImGui 1.93.1; each function's doc comment names the one it calls.

- **A `Renderer` is the backend on the context**, from `Renderer::create` until it is
  dropped, which shuts it down. `create` panics in a frame or on a context with a renderer
  already, and is an error where OpenGL 3 cannot be loaded or is not current. The context
  panics if it is dropped while a renderer runs on it, so a program makes the renderer
  after it, and Dazzle drops the renderer first.
- **The GL context it was made with stays current** whenever it is used, on the main
  thread, which every call needs.
- **`render` draws `DrawData`** into the framebuffer bound, over what is there, and puts
  back the GL state it changes.

**What is not bound** says so in a `// Not bound:` comment: updating a texture by hand,
the clip origin, and the render state draw callbacks read, which the imgui binding does
not bind.

## Working on it

`dz test` builds the backend against ImGui and links it, with ImGui's own tests. The backend
draws only with a GL context, so what runs it is imgui-sdl2's example, on a display.

ImGui is under the MIT licence, and so is this binding ([LICENSE](LICENSE)).
