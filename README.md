# boom

A game engine written in [mach](https://github.com/briar-systems/mach): 2D-first, 3D-capable.

boom composes the briar-systems ecosystem libraries: [mach-glfw](https://github.com/briar-systems/mach-glfw) (windowing/input), [mach-vk](https://github.com/briar-systems/mach-vk) (graphics), [mach-audio](https://github.com/briar-systems/mach-audio), [mach-image](https://github.com/briar-systems/mach-image), [mach-font](https://github.com/briar-systems/mach-font), [mach-gltf](https://github.com/briar-systems/mach-gltf), and [blit](https://github.com/briar-systems/blit) (UI).

## Status

Early development. The engine core is in place: a context-owned lifecycle
(`init` → `run` → `shutdown`), a fixed-timestep loop with render interpolation,
a GLFW window with no client API, and timing and input-event utilities.
Applications use `std.log` directly. `boom.graphics` is a Vulkan renderer built
around a `Renderer` and render passes: opaque texture, mesh, material, and
render-target handles over mach-vk, with 2D and 3D driven through the same pass
machinery and an extensible vertex format underpinning meshes. Shaders are written in Mach,
compiled to SPIR-V at build time and embedded, so a shipped binary carries
them. A skeletal animation runtime loads and plays animated glTF models with
mach-gltf fully hidden (see [Animation](#animation)).

## Overview

A game implements the `boom.app.App` hooks and hands them to the run loop. The
`boom.context.Context` owns the window, the frame clock, the fixed-timestep
accumulator, and the input queue; `boom.engine.run` drives the hooks around a
poll → update → render frame, running updates at a fixed rate independent of
the frame rate, exposing the leftover interpolation factor as `ctx.alpha`, and
returning the context's final process status.

```mach
use std.runtime;
use std.chrono.duration.SECOND;
use std.types.result.res;
use std.types.error.err;
use app: boom.app;
use context: boom.context;
use engine: boom.engine;
use window: boom.window;

fun tick(ctx: *context.Context) { }              # fixed-rate update
fun draw(ctx: *context.Context) { }              # render, uses ctx.alpha

#[symbol("main")]
fun main(argc: i64, argv: **u8) i64 {
    var ctx: context.Context;
    val cfg: context.Config = context.Config{
        width:     1280,
        height:    720,
        title:     "example",
        fixed_dt:  SECOND / 60,      # 60 Hz update
        max_frame: SECOND / 4,       # spiral-of-death clamp
        frame_dt:  0,                # wall clock; pin for deterministic probes
        mode:      window.WindowMode.windowed{},
    };
    val started: err[context.ContextError] = context.context_init(?ctx, cfg);
    if (sel started.err) { ret 1; }

    var hooks: app.App = app.App{
        f_init: nil::fun(*context.Context),
        f_tick: tick,
        f_draw: draw,
        f_dnit: nil::fun(*context.Context),
    };
    val ran: res[i64, engine.EngineError] = engine.run(?ctx, ?hooks);

    val closed: err[context.ContextError] = context.context_shutdown(?ctx);
    if (sel closed.err) { ret 1; }
    if (sel ran.err) { ret 1; }
    ret ran.ok;
}
```

**Teardown order is resources, then the renderer, then the context.** A
`Renderer` holds a surface created from the window, and every resource is
released against the renderer's device, so the reverse of creation is the only
order in which nothing dangles. Delete textures, meshes, models, fonts, targets
and shaders (usually in `f_dnit`), then `renderer_dnit`, then
`context_shutdown`. Both steps are enforced: the device counts what the game
holds by kind, and `renderer_dnit` refuses with those counts (`Error.in_use`)
while any is live; the context refuses to shut down while a renderer still
holds its window, and says how many do. `renderer_live` and `device_live`
read the counts, which a game can assert at zero in its own teardown.

**Deleting does not stall.** A frame in flight may still use whatever a game
deletes, so every delete queues the object's Vulkan handles behind the newest
frame begun, and they are destroyed when the frame loop next observes that
frame's fence, with no device wait. A delete with no frame in flight frees at
once, and `renderer_dnit` frees whatever is still queued. The objects stop
counting as live when deleted, not when destroyed.

Every `App` hook is optional; leave one `nil` (cast to the hook type) and the
loop skips it.

Window-manager close requests stop the loop. Escape is otherwise an ordinary
`KEY_ESCAPE` input owned by the application, so it can open a pause menu, act as
Back, or call `context_stop` when the application chooses to quit.
`context_fail` stops immediately and records a non-zero status for `run` to
return. A simulation is application-owned and advanced from the fixed tick, so
pausing one never requires changing the core loop.

**A frame can let the loop sleep.** By default the loop starts the next frame
at once. `context_wake(ctx, Wake.input{})` asks it to sleep until a platform
event arrives, and `Wake.at{t}` until `t` on `ctx.clock.elapsed` or an event,
whichever is first. The request covers the next frame only, the soonest of a
frame's requests wins, and a pinned `frame_dt` never sleeps. Gamepads deliver no
events, so they do not wake a sleeping loop.

## Graphics

`boom.graphics` is a render facade over the ecosystem libraries: a game draws
through opaque boom handles (`Texture`, `Mesh`, `Material`, `RenderTarget`) and
never imports `mach-vk`, `mach-glfw`, `mach-gltf`, or `mach-image`.

**Resources are created against a `Device`.** Vulkan has no implicit current
context the way GL did, so `texture_load`, `mesh_load`, `model_load`, and
`render_target` take the `Device` that `renderer_device` returns.

**Decoded textures name their colour space.** `texture_load` and
`texture_from_bytes` retain their sRGB default for display colour. Their
`texture_load_as` and `texture_from_bytes_as` forms take `ColorSpace.srgb{}` or
`ColorSpace.linear{}`; the latter stores normal, roughness, metallic, occlusion and
mask maps in RGBA8 UNORM so sampling preserves their authored channel values.

**Embedded resources do not need a filesystem round trip.**
`texture_from_bytes_as`, `boom.audio.sound_from_bytes`, and
`font_from_bytes` decode image, WAV, and TrueType byte spans respectively. Each
borrows the encoded bytes only for the call and returns a handle that owns its
decoded GPU or sample storage, so callers may pass compile-time embedded data
and release any temporary buffer immediately afterwards.
The `font_from_bytes_oversampled` and `font_load_oversampled` variants keep
logical text dimensions unchanged while rasterizing extra coverage for scaled
or high-density interfaces.

**Text is UTF-8, and layout needs no device.** Text is three layers.
- A `Typeface` is a font file's bytes and tables.
- A `FontFace` is a typeface at one size, and answers everything layout asks:
  `face_glyph` gives a codepoint's glyph index and advance, and `face_measure`,
  `face_height` and `face_lines` measure a string.
- A `GlyphAtlas` rasterizes a face's glyphs on first draw and draws them.

Only the atlas needs a device, so layout and its tests run without a renderer.
`text_next` walks a string one codepoint at a time for layout built outside
boom.

`Font` owns one of each and is the API for one font at one size. Its
`text_measure` goes through the face and never rasterizes. `font_preload`
rasterizes a known string at load. A game drawing one file at several sizes
builds one `Typeface` and a `FontFace` plus `GlyphAtlas` per size. The typeface
refuses to delete while a face still uses it, and a face refuses while its
atlas does.

A codepoint the face does not cover draws the face's `.notdef` box rather than
a hole, and every such codepoint shares that one atlas cell. This is not
shaping: there is no bidi, Arabic joining, Indic reordering, kerning, or
ligature and mark positioning, so Arabic and the Brahmic scripts render as
isolated forms.

**Shaders are pipelines, not programs.** A Vulkan pipeline bakes both stages and
the whole fixed-function state into one immutable object, so there is no
per-pass or per-material shader to set. A pipeline is chosen by what a draw is:
a mesh, a skinned mesh, or a sprite. The renderer builds them on demand and
keeps them, keyed by that choice, the mesh's vertex layout, and the target's
attachment formats, because Vulkan bakes both vertex input and render-pass
compatibility into the pipeline. The shaders themselves live in
`src/bin/shaders/` as Mach source and are compiled for the `vulkan1.0` SPIR-V
environment by the `shader-*` artifacts the library requires, then embedded
from what those artifacts produce. A consumer builds them too, because a
library artifact's requirements travel with the dependency.

**Every draw takes a uniform slot.** A Vulkan draw reads a buffer range that
must already hold its values when the command buffer executes, so each draw
writes its own slot of a per-frame ring. The ring's blocks grow on demand, as
do the descriptor blocks and storage sets behind them and the per-frame storage
buffer, up to the device's own limits rather than a ceiling of boom's, so a
scene issuing draws by the thousand never starves the overlay drawn after it.
`renderer_dropped` reports any draw refused for memory rather than letting it
silently not appear.

**A game's own shading has two budgets, and the difference between them
matters.** boom ships one lit program as a default and does not intend to grow a
lighting system, so a game that wants its own supplies a `Shader` and feeds it
through these two:

- `pass_set_user` sets the block that arrives at **binding 4**. It is a draw's
  own parameters, copied into that draw's uniform slot as the draw is submitted,
  so two draws in one frame can be given different blocks. It is `USER_BYTES`,
  which is 256 bytes: sixteen `vec4`s. A block larger than that is refused, and
  `renderer_refused` counts the refusal rather than leaving the following draws
  quietly reading whatever their slot last held.

- `renderer_storage_write` fills the buffer that arrives at **binding 8**. It is
  one buffer the whole frame shares, filled once after `renderer_begin_frame`,
  read by every draw in the frame, and laid out under std430 rather than std140.
  This is where anything larger than sixteen `vec4`s goes: a light list is two
  `vec4` per light, so six fit in the block after a header and forty do not fit
  at all. It grows to whatever a game writes and keeps what it grew to, so the
  first frames pay for the growth and no later frame does. Reserve at least what
  the shader declares with `renderer_storage_reserve`: the descriptor's range is
  the buffer's capacity, so a block larger than the capacity is invalid usage
  that a driver may honour anyway. `renderer_storage_refused` counts writes the
  buffer could not grow for, and `renderer_storage_capacity`,
  `renderer_storage_used` and `renderer_storage_buffers` report what it costs.

`demo/shader` uses both in the same frame: thirty-two point lights in the
storage buffer, the ambient term and the light count in the block, and a probe
that renders one entry of the list back out into a float target and compares it
against the bytes it wrote.

### Renderer and passes

The `Renderer` is the core abstraction. A game creates one (or several), then
each frame calls `renderer_begin_frame`, runs one or more **passes**, and
`renderer_end_frame` to finalize. A **pass** has a target (the window or an
offscreen `RenderTarget`), a projection (a perspective `Camera` for 3D or a
pixel-space orthographic projection for 2D), and clear and render state. 2D and
3D go through the same machinery: `pass_scene` builds a
3D pass and takes mesh draws (`pass_draw`, `pass_draw_material`,
`pass_draw_skinned`); `pass_overlay` builds a 2D pass and takes sprite draws
(`pass_draw_sprite`). Set `PassDesc.target` to render into a texture, which is
how offscreen and post-process effects are expressed.

**There is one Renderer per window.** A Renderer owns the device, the swapchain,
and the frame loop, and it presents: a Vulkan frame is bracketed by an acquire
and a present around one command buffer, and that bracket is the Renderer's.
Compositing several sources into a frame is what passes and render targets are
for. A pass targeting an offscreen `RenderTarget` suspends the window's render
pass and resumes it afterwards without erasing what the frame has drawn, so a
later pass can sample that target as a texture.

**The window's background is the clear of its first pass.** The window's render
pass begins with the first pass drawn to it, so that pass's `PassDesc.clear` is
the clear on load and costs nothing. When it asks for none, the window clears
to black. A later window pass that clears erases what the frame has drawn so
far, which is recorded as a clear in place.

The default target constructors use the window's format. A
`RenderTargetDesc` can instead choose sRGB RGBA8, linear RGBA8, or floating-point
RGBA16 independently for each attachment. Materials sample nearest by default;
`material_add_texture_filtered` selects linear filtering for bindings such as a
scaled scene, continuous data field, or bloom buffer. Before a custom `Shader`'s
first draw, pass its `PipelineDesc` to `shader_set_state`; `blend` can replace the
attachment (`BlendMode.opaque{}`), compose with source alpha
(`BlendMode.source_alpha{}`), or sum overlapping contributions
(`BlendMode.additive{}`). Additive mode sums alpha
as well as RGB, and the selected mode applies to every attachment in the pass.

**Reading a target back is a stall, and that is the point.** `render_target_read`
copies the first colour attachment into host memory as packed RGBA8, red first,
from any format that packs a texel in four bytes (eight-bit RGBA or BGRA and the
10-bit surfaces), and `render_target_read_raw_at` copies any attachment in its
native format, which is
the operation behind a screenshot, a rendering test, or a probe that checks a
pass drew what it claimed. Both drain the device before copying, so the image is
whole rather than one a pass was still writing, and that drain is a full
pipeline stall: a debugging and tooling facility, not something a shipping frame
does. A read reports the last frame that was *submitted*. Passes record into the
frame's command buffer and `renderer_end_frame` is what submits it, so a read
taken between `renderer_begin_frame` and `renderer_end_frame` hands back the
previous frame complete rather than the one being recorded; end the frame first
when the current one's draws are the point. `renderer_wait_idle` performs the
same drain on its own, for tooling that reads several targets in a row or times
work that would otherwise still be in flight.

**The window is read on its way to the screen, not from it.** A presented image
belongs to the presentation engine, so there is no reading back what was shown.
`renderer_capture` instead arms a copy of the frame being drawn, taken between
its last pass and the present, and `renderer_end_frame` delivers it into the
caller's buffer of `renderer_window_bytes` bytes as RGBA at eight bits a
channel, whatever the swapchain packs (unlike a target the values are what the
display receives, not decoded). It waits for that frame, so it costs the
overlap with the next. A surface may withhold `TRANSFER_SRC` on its
images and then the window cannot be read at all: `renderer_window_readable`
says so, and the capture is refused with `RendererError.window_readback`. boom
requests the usage only when the surface offers it and never assumes it.

**The surface encodes sRGB unless a game asks otherwise.** boom's shaders write
linear light and the default surface, an eight-bit sRGB format, encodes it on
write. `Requirements.surface = gfx.Surface.ten_bit{}` asks for ten bits a
channel instead, where the surface offers them in an sRGB colour space, which
bands a smooth gradient less. That format does not encode, so a game asking for
it writes sRGB-encoded values from its last stage itself, and boom's own
shaders draw too dark there. Where ten bits are not offered the game gets the
encoding surface, and `renderer_is_srgb` says which one it got.

`renderer_begin_frame` returns `res[bool, Error]`, and the `bool` says whether a
frame was actually opened. A `false` there is a swapchain that went out of date
and was rebuilt, which every window resize causes, or a minimized window; the
correct response is to skip the frame, not to treat it as an error.

**The present mode is the game's, and it can change while the game runs.**
`renderer_init` presents with `PresentMode.vsync{}`. `renderer_init_with_present`
asks instead for `PresentMode.mailbox{}` (uncapped, no tearing, frames overtaken
before they are shown are discarded) or `PresentMode.immediate{}` (uncapped, tears,
and the mode to profile under, since vsync reports every frame as the display
interval regardless of what it cost). `renderer_set_present_mode` is what a
settings screen calls: it rebuilds the swapchain, and every texture, mesh,
font and pipeline the game has loaded survives. Vsync is the only mode a Vulkan
implementation is required to support, so the other two are requests.
`renderer_present_mode_supported` answers ahead of the attempt,
`renderer_present_mode` reports the mode actually in use after a fallback, and
`renderer_present_mode_requested` reports the one asked for, which is the one to
save: writing back the mode in use would replace a player's `PresentMode.mailbox{}`
with the vsync one machine fell back to.

Operations that can fail return `res[T, Error]` or `err[Error]`, where `Error`
(`boom.graphics.error`) is one closed tag. Its cases name the layer that refused
and carry what that layer knew: `vulkan` holds the entry point and the
`VkResult`, `full` names the exhausted table, `load` wraps the path or read
failure, and `mesh`, `model`, `texture` and `text` carry the loaders' own cases
with mach-gltf, mach-image and mach-font refusals inside them. A failure is
matched with `sel`, and `error_message` renders one line for a log or a dialog.
Absence is `opt`: an optional render target, clear colour, texture or shader is
`none` rather than `nil`.

```mach
use std.print;
use std.types.option.opt;
use std.types.result.res;
use std.types.error.err;
use gfx: boom.graphics;
use gm:  boom.math;

# resources are created against the renderer's device
val d: *gfx.Device = gfx.renderer_device(?renderer);

# a mesh and a texture from files, and a material
val cube: res[gfx.Mesh, gfx.Error] = gfx.mesh_load(d, "res://cube.glb");
if (sel cube.err) { print.eprintln(gfx.error_message(cube.err)); ret; }
val skin: res[gfx.Texture, gfx.Error] = gfx.texture_load(d, "res://skin.qoi");
if (sel skin.err) { print.eprintln(gfx.error_message(skin.err)); ret; }
var mat: gfx.Material = gfx.material();
val added: err[gfx.MaterialError] = gfx.material_add_texture(?mat, "u_texture0", ?skin.ok);
if (sel added.err) { ret; }

# in f_draw: a 3D scene pass, then a 2D overlay pass
val began: res[bool, gfx.Error] = gfx.renderer_begin_frame(?renderer);
if (sel began.err) { print.eprintln(gfx.error_message(began.err)); ret; }
if (!began.ok) { ret; }   # the swapchain was rebuilt; skip this frame

var scene: gfx.PassDesc = gfx.pass_scene(?camera);
var p3:    gfx.Pass = gfx.pass_begin(?renderer, ?scene);
gfx.pass_draw_material(?p3, ?cube.ok, ?mat, ?transform);
gfx.pass_end(?p3);

var hud: gfx.PassDesc = gfx.pass_overlay();
var p2:  gfx.Pass = gfx.pass_begin(?renderer, ?hud);
gfx.pass_draw_sprite(?p2, opt[*gfx.Texture].some{?skin.ok},
                     gfx.rect(16.0, 16.0, 96.0, 96.0), gm.vec4(1.0, 1.0, 1.0, 1.0));
gfx.pass_end(?p2);

val ended: err[gfx.Error] = gfx.renderer_end_frame(?renderer);   # submits and presents
```

`demo/cube` is a complete, runnable consumer that proves passes compose: a
scene pass draws a glTF cube into an offscreen target, a second pass blits that
target across the window, and a third draws a 2D HUD sprite, all in one frame.
`demo/vulkan` is a smoke test of the same surface with no assets on disk,
for checking the driver path on a machine with a GPU.

### Vertex format

A mesh is described by a `VertexFormat` (`boom.graphics.vertex`): a declared
list of attributes (semantic, component type, count, location) rather than a
fixed vertex struct. The texture loaders decode PNG, QOI and TGA images;
`mesh_load` / `mesh_from_glb` extract the first primitive of a glTF 2.0
`.glb`, building the format from whatever attributes the primitive provides
(POSITION plus any NORMAL, TEXCOORD_0, COLOR_0, TANGENT). Both hide the backing
libraries entirely and return an `Error` on anything they cannot handle.

The format also carries the `JOINTS_0` (integer-bound) and `WEIGHTS_0`
attributes that skinning needs; `mesh_load` reads them from a skinned
primitive and the skinning runtime consumes them (see
[Animation](#animation)).

### Animation

Skeletal animation loads and plays animated glTF models with mach-gltf fully
hidden. `model_load` returns a `Model`: a skinned `Mesh`, a `Skeleton` (joints,
parent hierarchy, and inverse bind matrices), and the named `Animation` clips,
all boom types. `model_player(name)` binds an `AnimationPlayer` to a named clip;
each frame you advance the player by the elapsed time and draw it, and
`pass_draw_skinned` uploads the joint palette and draws the skinned mesh.

```mach
use gfx: boom.graphics;

# load once: mesh, skeleton, and named clips, mach-gltf hidden
val loaded: res[gfx.Model, gfx.Error] = gfx.model_load(d, "res://char.glb");
if (sel loaded.err) { ret; }
var model: gfx.Model = loaded.ok;
val walk: res[gfx.AnimationPlayer, gfx.Error] = gfx.model_player(?model, "walk");
if (sel walk.err) { ret; }   # no clip with that name is model.no_clip
var player: gfx.AnimationPlayer = walk.ok;

# in f_tick: advance the clock by the elapsed seconds
gfx.animation_player_advance(?player, dt);

# in f_draw: draw the current pose in a 3D pass
gfx.pass_draw_skinned(?scene_pass, ?model.mesh, ?player.pose, ?transform);
```

Passing a `Pose` is what selects the skinned pipeline. The renderer uploads the
pose's joint matrices into a per-frame storage buffer that
`src/bin/shaders/skinned_vert.mach` reads, and that shader places each vertex by its
four weighted joints before applying the model, view, and projection. A mesh
whose vertex layout carries no joints or weights is drawn unskinned rather than
through a program whose vertex inputs it cannot satisfy.

Under the hood the runtime samples the active clip at the current time (linear
for translation and scale, slerp for rotation), composes the local joint
transforms up the hierarchy into joint-world matrices, and multiplies by the
inverse bind matrices to form the skinning palette
(`boom.graphics.skeleton`, `boom.graphics.animation`); `boom.graphics.model`
is the loader. The shared math layer (`boom.math`: `Vec3`, `Mat4`, `Quat`,
`Transform`, ...) uses native SIMD vectors throughout, including four
column-major `f32x4` values for a matrix.

`demo/animation` is a runnable consumer: it loads a two-bone bar
(`assets/bar.glb`) and plays its bend clip, turning the model so the bend reads
in 3D, all through boom handles.

First pass, documented rather than gold-plated: one active clip at a time (no
blend tree), a bounded joint count for the palette (`MAX_JOINTS`, 128) and a
bounded number of skinned draws per frame (`MAX_PALETTES`, 512: the ring starts
at 32 and grows a block at a time up to that, retaining what it grew),
and linear or step interpolation. The loader uses the first skin, requires
joint nodes in TRS form, and rejects cubic-spline samplers. Blending, IK,
retargeting, a larger or configurable palette, matrix-form joints, and
morph-target channels are future work.

### Compute

A game's state can live on the GPU, be stepped there, and be drawn from there.
A `StorageBuffer` is a device-local buffer, a `Compute` is a compute stage
built into a pipeline, and both are created against the `Device` like any other
resource. Between passes a frame records `renderer_buffer_update` (a step's
parameters), `renderer_dispatch` or `renderer_dispatch_indirect` (the step), and
`renderer_readback` (a few bytes back to the CPU, taken with
`renderer_readback_take` a couple of frames later, never stalling).
`renderer_buffer_update_batch` lands many writes with one copy, in the order
given, so a later write over an earlier one wins. `renderer_buffer_copy` copies
one storage buffer into another in the frame, for growing a buffer, and
`renderer_readback_target` reads a render target's attachment back in its
native format. A pass then
draws straight from the buffers with `pass_draw_storage` or
`pass_draw_storage_indirect`, whose vertex stage places each vertex from its
`vertex_index`, `instance_index` and the buffers, with no mesh at all.

Every call takes its buffers as a list, and the buffer at index n arrives at
`#[gpu.storage(1, n)]` in whichever stage reads it: `STORAGE_SET` is set 1 for a
dispatch and a draw alike. The renderer puts a barrier on each side of every
dispatch, update and readback, so what a dispatch writes is what the passes
after it draw, and a game never states a stage or an access mask.

A `Volume` is a 3D image a dispatch writes texel by texel and any stage samples
filtered, made in a frame by `renderer_volume` in one of the `VolumeFormat`s and
deleted with `volume_delete`. It sits in GENERAL layout for life, so the barrier
around every dispatch orders it and a game states no transition, and it carries
its own linear sampler whose `VolumeWrap` repeats or clamps each axis
(`volume_clamped()` for a field, `volume_tiled()` for a tiling noise). A
`Bindings` names a call's buffers and volumes for `renderer_dispatch_bound` and
`pass_draw_bound`: buffer n arrives at `#[gpu.storage(1, n)]`, a volume written
or read texel by texel at `IMAGE_BASE` (16) plus its place in the list, and a
sampled one at `SAMPLED_BASE` (20) plus its place, up to `MAX_IMAGE_BINDINGS`
and `MAX_SAMPLED_BINDINGS`.

**A device feature a game's shaders need is one it asks for.** boom creates
the device with every optional feature off but those the game asks for and
the device offers. `Requirements.features` holds the ones it cannot run
without, so a device lacking one is never picked, and `Requirements.wanted`
the ones it uses where offered, which filter nothing. `renderer_limits`
reports the set the device was created with as `features`. A stage using
64-bit integers is built for a SPIR-V target whose `ext` holds `"Int64"`, and
the game asks for its feature:

```mach
var req: gfx.Requirements = gfx.requirements_none();
req.features = gfx.features_with(req.features, gfx.Feature.shader_int64{});
gfx.renderer_init_requiring(?r, ?w, gfx.PresentMode.vsync{}, req);
```

A stage reaching buffers by address (`storage_buffer_address`) asks for
`Feature.buffer_device_address` the same way, in `features` or, to run on a
device without it, in `wanted` with a check of
`gfx.features_has(lim.features, gfx.Feature.buffer_device_address{})`. Every
module boom is handed is checked against that set before any driver sees it:
one declaring a capability the device was not created with a feature for, such
as `Int64` without `shaderInt64`, is refused with `ShaderError.capability`,
whose `Unlicensed` carries the capability (`capability_name`) and the
`Feature` that would allow it. boom knows every Vulkan 1.0, 1.1 and 1.2 core
feature that licenses a capability a vertex, fragment or compute stage may
declare, each named as Vulkan names it in snake case (`Feature.shader_float64`,
`Feature.storage_buffer16_bit_access`, `Feature.vulkan_memory_model`), and
what each API version grants every device is on without asking. The features,
the capabilities each allows and how a new one is declared are in
`boom.graphics.feature`.

Two features license no capability. `Feature.vertex_pipeline_stores_and_atomics`
and `Feature.fragment_stores_and_atomics` let a vertex or a fragment stage use
a storage buffer or storage image it may write, and without its feature such a
module is refused with `ShaderError.usage`, whose `UnlicensedUsage` carries the
`Usage` (`usage_name`) and the `Feature` to ask for. Storage a stage only
reads needs neither: the Mach toolchain decorates a binding `NonWritable` when
nothing stores through it, and a `"readonly"` qualifier makes a stray store a
compile error. A compute stage writes storage on any device. In a module of
SPIR-V 1.4 or later a stage answers only for the storage its own entry point
lists, so a module may carry a compute stage that writes a buffer beside a
vertex stage that never touches it. An older module does not say which storage
a stage uses, so every storage variable in it counts for the stage.

```mach
# once
var step: gfx.Compute;
gfx.compute(?step, d, ?STEP_SPV[0], $length_of(STEP_SPV));
var cells: gfx.StorageBuffer = gfx.storage_buffer(d, bytes).ok;

# each frame, between passes
gfx.renderer_buffer_update(?r, ?params, 0, (?gen):~*u8, 16);
gfx.renderer_dispatch(?r, ?step, ?bound[0], 4, groups, 1, 1);
gfx.renderer_readback(?r, ?flags, ?activity, 0);

# inside a pass
gfx.pass_draw_storage(?p, ?drawn[0], 1, 6, cell_count, ?mat, ?xf, ?cell_shader);
```

`demo/compute` steps a pool of cells twice, once from counts the first step
wrote, reads the pool and its activity flags back, and checks the pixels the
pulled draw covered.

### blit

[blit](https://github.com/briar-systems/blit) builds an immediate-mode UI as a
draw list and depends on nothing of boom's. `boom.graphics.blitui` is the boom
half, and a game reaches blit itself through its modules, `blit.core` and
`blit.widgets`.

`BlitGlyphs` is a blit glyph source over a `Typeface`, so blit's text is
TrueType through mach-font. It does not shape, and it is rasterised at the
pixel size blit asks for, a font's size times the interface scale, so a
heading and text at 200% are drawn at their size, not stretched. Hand it to
`blit.core.text.set_face` to replace blit's bitmap face, or `add_face` to sit
beside it.

`BlitRenderer` draws a blit ui's finished frame in any `Pass`. It mirrors
blit's atlas pages into boom textures, uploading only the rows blit wrote. It
takes the triangles blit's stock backend expands from the frame's primitives
(`blit.core.triangles`), copies that indexed list into the frame once with
`pass_list` in the 16-byte layout of `vertex_format_list`, and draws each
command as a span of its indices with `pass_draw_list`, cut to the command's
clip with `pass_set_clip` and blended premultiplied, allocating nothing per
frame. blit's device pixels are the framebuffer's, as boom's overlay pass and
cursor are, so the clip lands where the command's vertices do on a HiDPI
window too. A blit image names a boom texture and its filter by
`blit_texture(?tex, filter)`, and a render target's picture by
`blit_texture(gfx.render_target_texture(?target), filter)`. The texture must
stay put and alive until the pass that draws it ends. To draw its own content
inside blit's paint order, a game renders it to a target and shows that as an
image, in a `blit.widgets` canvas when it wants the rect's input.

`BlitInput` is blit's host. It fills blit's frame input from the context: the
clock, the pointer and its presence, the held buttons and every press and
release since the last frame, the wheel in lines, typed text as utf-8, key
presses and repeats with blit's key codes, the held modifiers, and the IME's
composition in progress as blit's `preedit`. After the frame,
`blit_input_serve` takes blit's `Output`: it moves copied text to the
clipboard, answers a paste in the next frame, shows the pointer shape blit
asks for, keeps the window in a text input context only while blit's `ime` is
on with the candidate window at its caret, and hands blit's `redraw` and
`wake` to `context_wake`, so an idle interface sleeps until input.
`blit_input_frame` drains `ctx.events`. An app that reads the queue itself
frames the input with `blit_input_begin`, `blit_input_event` for each event
and `blit_input_end`. On X11 boom asks for on-the-spot input, so the
composition reaches the field, and the input method places its candidate
window on its own.

```mach
use blit.core;
use w: blit.widgets;

# once, against a typeface and the renderer's device
var glyphs: gfx.BlitGlyphs = gfx.blit_glyphs(?a, ?typeface,
    gfx.FontSizeMode.line_height{}, gfx.FontRaster.smooth{}).ok;
core.init(?ui, ?a);
core.text.set_face(?ui.text, gfx.blit_glyphs_source(?glyphs));
var ui_renderer: gfx.BlitRenderer = gfx.blit_renderer(d, ?ui).ok;
var bi: gfx.BlitInput = gfx.blit_input(?a, ctx);

# each frame: build the UI, serve the host, upload glyphs, draw it in a pass
core.begin(?ui, gfx.blit_input_frame(?bi, ctx), w, h);
w.image(?ui, "logo", gfx.blit_texture(?tex, gfx.TextureFilter.linear{}),
    core.layout.px(64.0), core.layout.px(64.0));
val out: core.Output = core.end(?ui);
gfx.blit_input_serve(?bi, out, ctx);
gfx.blit_upload(?ui_renderer);
# ...renderer_begin_frame, scene passes, then an overlay pass:
gfx.blit_draw(?ui_renderer, ?overlay);
```

The UI program decodes a draw list's authored colours itself, dividing out
the premultiplied alpha first. Teardown runs from the renderer outward:
`blit_renderer_delete`, then `blit_input_delete` and blit's `core.free`,
`blit_glyphs_delete`, and the typeface. `renderer_dnit` refuses while a
`BlitRenderer` lives, and the typeface refuses while a `BlitGlyphs` reads it.
`demo/blit` hosts blit's own gallery, with a window of boom's over it holding
a render target, a texture and a canvas that pans a texture drawn into it.
Idle, it draws no frames. Its `--check` mode reads back text at 100% and at
200%, images sampled nearest and linear, and a quad cut to its scissor.

`demo/swarm` is a 3D stress test meant to be pushed past what the engine
handles: up to four million lit, spinning solids streaming around wandering
gravity wells, lit by up to 256 orbiting point lights, under a camera that
circles and can be dragged and zoomed. Three paths run the same swarm through
different parts of the engine: a compute stage steps it for one instanced
`pass_draw_storage` pull, the CPU steps it and uploads the state through
`renderer_buffer_update_batch` for that draw, or the CPU steps it and submits
every body as a `pass_draw_shaded` of its own. A blit panel reads out the frame rate and a frame time chart, triangles,
draw, drop, cull and held-back counts, bytes uploaded, CPU time per section and
GPU timer ranges, and carries a control for every load knob: path, count, shape,
size, lights, glow, fog and camera orbit. `--ramp` grows the swarm until frames
miss a budget and keeps the largest count that held it, and `--bench SECONDS`
does that unpaced and prints the result.

## Consuming boom

boom builds on several ecosystem libraries: `std`, `glfw`, `vk`, `audio`,
`image`, `font`, `gltf` and `shader`. A consumer declares only boom, and
anything else its own source imports directly, under the project id:

```toml
[dep.boom]
git = "https://github.com/briar-systems/boom"
ref = "branch/dev"
```

`mach dep add . boom --git https://github.com/briar-systems/boom --ref branch/dev`
writes that stanza (`--range ^0.50` declares boom by range instead, once a
release built on mach 7 exists) and realizes boom's whole closure one level deep
under the consumer's `dep/`. boom follows the `dev` branch of each library it
depends on until those libraries release on mach 7, pinned by its gitlinks. A
root's `ref` or `path` declaration overrides every requirer beneath it, so a
root that also declares `std` (every `mach init` root does) decides the std the
whole closure builds against, and a root pinning a `std` older than the one boom
needs is how a build fails inside `dep/boom` (#184).

A module is imported by its source path under the project id, so a subsystem
is reached as `use gfx: boom.graphics;`. `src/lib/boom.mach` is the library
artifact's entry, not an import surface.

## Building

```sh
mach dep pull .
mach build .
mach test .
mach test . -a tests
```

boom requires mach 7 and builds against std's `dev` branch until std 10 is
released. mach tests one artifact's
closure, so the text fixture, which the library does not reach,
runs under the test-only `tests` artifact. `test/selections/verify.sh` fails
when a test declared under `src` is collected by neither run on any target.

boom's own `dep/` is pinned by gitlinks, so `mach dep pull .` lands on the
committed closure. A demo is an untracked root that declares boom by path
and carries no pin of its own, so it resolves with
`cd demo/cube && mach dep update . --all` before `mach build .`.

The built-in shaders are the `shader-*` artifacts on the `spirv` target, which
`mach build .` produces before the library that embeds them. `mach check .`
does not build, so on a fresh tree it needs those modules built first. To build
or validate them on their own:

```sh
mach build . --target spirv --profile release
spirv-val --target-env vulkan1.0 out/spirv/release/spv/ui_frag.spv
```

Building a game that links against boom's window layer needs GLFW available to
the linker; the library build and the test suite do not.

## macOS

Apple ships Metal and no Vulkan driver, so a macOS build runs against
[MoltenVK](https://github.com/KhronosGroup/MoltenVK), which translates Vulkan to
Metal underneath. boom enables the portability extensions that arrangement
requires, so nothing about the build differs.

Older Intel machines need one environment variable set before the binary runs.
MoltenVK builds its descriptor sets out of Metal argument buffers by default,
and the Metal driver for the Intel HD 5000 generation mishandles them, so a
binary that builds and links cleanly crashes inside the driver instead of
drawing. Turning that path off avoids it:

```sh
export MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS=0
```
