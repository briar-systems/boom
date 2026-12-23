# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.59.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.
- glfw `^0.14.0`, audio `^0.14.1`, image `^0.10.0`, font `^0.12.0`, vk `^0.14.0`, gltf `^0.11.0`, blit `^0.18.0` are required.

## [0.58.0] - 2026-12-17

### Added
- Vulkan pipeline cache support on `Vk`: `vk_init` creates an empty `VkPipelineCache`, `vk_dnit` destroys it, and both graphics and compute pipeline creation pass it to Vulkan (#389).
- `device_pipeline_cache_load` and `device_pipeline_cache_data` on `Device` (forwarded from `boom.graphics`) to seed the pipeline cache from previously persisted bytes and serialize its contents into a caller-owned `Vector[u8]` (#389).
- `VkCall.create_pipeline_cache`, `VkCall.merge_pipeline_caches`, and `VkCall.get_pipeline_cache_data` with corresponding error messages (#389).

### Changed
- Takes `mach-gltf` `0.10.0`, which moves boom's transitive `mach-json` pin to `0.2.0` (#388).

## [0.57.0] - 2026-12-11

### Changed
- **Breaking: requires mach 8 and builds against std 10.9.1** (briar-systems/mach#5311). `[project].mach` moves from `^7` to `^8` in the library and every demo. Every pin lives in its `mach.toml` as `pin`, where the root had gitlinks. `.gitmodules` is gone and `dep/` is ignored, so `mach dep pull .` realizes the closure. Each demo pins its own closure, so `mach dep pull demo/<name>` realizes it.
- **Breaking: boom moves to the mach 8 releases of its libraries**, across their breaking lines: glfw `^0.13.0`, audio `^0.13.0` and vk `^0.10.0`, whose callback and loaded-pointer types are called by the platform's C convention, plus image 0.9.1, font 0.11.1, gltf 0.9.1, shader 0.7.1 and blit 0.17.1. `demo/blit` moves to gl `^0.9.0`. A consumer that declares any of these libraries itself must raise it with boom.
- The Vulkan bootstrap names `glfwGetInstanceProcAddress` directly as `vk.GetInstanceProcAddr`, whose signature and convention it now matches, instead of reinterpreting it.

## [0.56.0] - 2026-12-10

### Added
- `Feature.vertex_pipeline_stores_and_atomics` and `Feature.fragment_stores_and_atomics`, which let a vertex or a fragment stage hold a storage buffer or storage image it may write. They license no SPIR-V capability but a `Usage`, the second thing a `Feature` may license, which boom reads from the module instead of finding it declared (#374).
- `ShaderError.usage`, carrying an `UnlicensedUsage`: the `Usage` a module was refused for, which `usage_name` names, and the `Feature` that allows it (#374).
- `Feature.subgroup_size_control` and `Feature.compute_full_subgroups`, Vulkan 1.3's `subgroupSizeControl` and `computeFullSubgroups`, read from `VkPhysicalDeviceVulkan13Features`. They license a `StageOption`, the third thing a `Feature` may license: something an app asks of a pipeline stage when it builds one, which `stage_option_name` names (#383).
- `compute_with` builds a compute pipeline with `ComputeOptions`: `full_subgroups` requires every subgroup to be full, and `subgroup_size` requires one subgroup size, 0 for any. An app starts from `compute_options_none`, so an option added later leaves its code as it was. `compute` builds with none, as before (#383).
- `Limits.subgroup_sizes`, a `SubgroupSizes` holding the device's `minSubgroupSize`, `maxSubgroupSize`, `maxComputeWorkgroupSubgroups` and `requiredSubgroupSizeStages`, all zero below Vulkan 1.3 (#383).
- A compute stage's options are refused before `vkCreateComputePipelines`, with `PipelineError.option` naming the `UnlicensedOption` and the `Feature` that allows it, `PipelineError.subgroup_size` for a size the device does not admit for compute, `PipelineError.local_size` when full subgroups meet a local size X that is not a multiple of the required size or, without one, of `maxSubgroupSize`, `PipelineError.workgroup_subgroups` when a workgroup holds more subgroups of the required size than the device allows, and `PipelineError.no_local_size` when the module states no local size boom can read. `compute_options_allowed` runs the same check without a device (#383).
- `spv_local_size` reads a stage's `LocalSize` from its module: a `WorkgroupSize` built-in, else the `LocalSize` or `LocalSizeId` execution mode, with specialization constants at their defaults (#383).

### Changed
- Breaking: boom moves to blit 0.16.0. blit's draw list records primitives and `BlitRenderer` draws the triangles blit's stock backend expands from them. A consumer moves its own blit pin with boom (#378).
- boom moves to blit 0.17.0, which adds a double click on a window border to reset its size and a tip with the full text of a label cut with an ellipsis. A consumer moves its own blit pin with boom.
- An indexed list uploads through `vertex_format_list`, two f32, two normalized u16 and four normalized u8 at a 16-byte stride, the layout of blit's vertex. Sprites, tile fields and `pass_draw_triangles` keep the 32-byte float layout of `vertex_format_ui` (#378).
- A vertex or fragment stage that uses a storage buffer or storage image not decorated `NonWritable` is refused with `ShaderError.usage` unless the device was created with that stage's feature. In a module of SPIR-V 1.4 or later the stage answers for the storage its own entry point lists in its interface, so storage only another stage of the module uses does not count. An older module does not say which storage a stage uses, so every storage variable in it counts. An app whose vertex or fragment stage writes storage asks for the feature in `Requirements.features` or `Requirements.wanted`. Storage a stage only reads, and a compute stage, are unaffected (#374).
- `shader_module` takes the `ShaderStage` the module is created for (#374).
- `VERTEX_ENTRY`, `FRAGMENT_ENTRY` and `COMPUTE_ENTRY` are defined in `boom.graphics.spirvread`, where the module check reads them. `boom.graphics` forwards them as before (#374).
- Breaking: boom moves to blit 0.15.0, blit's rebuild around `blit.core` and `blit.widgets`. boom's API carries blit types, so a consumer moves its own blit pin and its UI code with boom.
- Breaking: `blit_glyphs` no longer takes a pixel size. blit asks its glyph source at a font's size times the interface scale, so the source answers at whatever px it is asked, as a line height or an em per its `FontSizeMode`. Install it with `blit.core.text.set_face` or `add_face`.
- Breaking: `BlitRenderer` draws a `blit.core.Ui` and its commands. `blit_texture(t, filter)` takes the filter blit images of the texture are sampled with, since blit no longer carries one.
- Breaking: `blit_input_serve` takes the `Output` blit's frame returned and schedules the next frame by its `redraw` and `wake`. A hand-framed input ends with the new `blit_input_end`. The wheel reaches blit in lines, so `BLIT_WHEEL_STEP` is gone.

### Removed
- Breaking: `BlitSpan` and `blit_renderer_on_span`. blit 0.15 has no consumer spans. A game draws inside blit's paint order by rendering to a target and showing it as a blit image, in a canvas when it takes input.

### Fixed
- A vertex or fragment stage that may write storage no longer reaches a driver on a device created without `vertexPipelineStoresAndAtomics` or `fragmentStoresAndAtomics`, which was invalid usage a driver might honour or not (#374).

## [0.55.0] - 2026-12-05

### Added
- `Requirements.surface` picks the surface format. `Surface.encoded`, the default, is an eight-bit sRGB format that encodes on write. `Surface.ten_bit` asks for ten bits a channel where the surface offers them in an sRGB colour space and falls back to the encoding format where not. That format does not encode, so an app asking for it writes sRGB-encoded values from its last stage, and `renderer_is_srgb` says which surface it got (#368).
- A `Feature` for every Vulkan 1.0, 1.1 and 1.2 core feature that licenses a SPIR-V capability a vertex, fragment or compute stage may declare, so an app whose shaders need `Float64`, `Int16`, `ImageCubeArray`, `StorageImageWriteWithoutFormat`, 16-bit or 8-bit storage, the Vulkan memory model or non-uniform descriptor indexing asks for the feature instead of having its modules refused. The 1.1 features are read from `VkPhysicalDeviceVulkan11Features`, so they are offered on a 1.2 device and up (#370).
- `Feature.core_1_1`, `Feature.core_1_2` and `Feature.core_1_3`, what each API version allows every device with no feature: `DeviceGroup`, `ShaderNonUniform`, and storage image reads and writes without a format. Like `core_1_0` they are on whenever the version is reached (#370).

### Changed
- The surface encodes sRGB by default again, as before #330. An app that relied on getting a 10-bit surface by default asks for it with `Surface.ten_bit` (#368).
- `render_target_read` returns tightly packed RGBA8 in RGBA order for every attachment format that packs a texel in four bytes, converting the way a window capture does. A BGRA attachment comes back red first, a 10-bit one has its channels rounded to eight and its two alpha bits widened, and eight-bit alpha is kept as stored. rgba16_float and rgba32_float are still refused with `readback_format` (#366).
- A window capture of a surface whose format does not pack a texel in four bytes is refused with `readback_format` instead of being read as eight-bit RGBA (#366).

### Removed
- `render_target_bgra`, since a target read is always RGBA (#366).

### Fixed
- A read of a default render target on a 10-bit surface is no longer refused, so the demos that read one run there (#366).
- boom no longer picks a 10-bit surface on its own, where its built-in shaders, which leave the sRGB encode to the surface, drew everything too dark (#368).
- `StorageImageExtendedFormats`, which Vulkan 1.0 allows every device, is licensed by `Feature.core_1_0`, where a module declaring it was refused (#370).

## [0.54.0] - 2026-12-05

### Added
- `Feature` names an optional device feature, and `FeatureSet` holds a set of them, built with `features_none` and `features_with` and asked with `features_has`. One table in `boom.graphics.feature` declares each feature once: where a device reports it, the API version it needs, whether it is on when asked for or always, and the SPIR-V capabilities it licenses. Selection, device creation, `Limits` and the unmet message all read it, so a new feature is one case and one entry (#362).
- `Feature.shader_int64`. An app whose shaders use 64-bit integers asks for it and builds them with `"Int64"` in its SPIR-V target's `ext` (#360).
- `Feature.subgroup_basic` through `Feature.subgroup_quad`, read from the device's supported subgroup operations (#362).
- `Requirements.wanted` holds features turned on where the chosen device offers them, filtering nothing. `Requirements.features` holds the ones an app cannot run without (#362).
- A shader module that declares a capability the device was not created with a feature for is refused with `ShaderError.capability`, naming the capability and the feature that licenses it, and bytes that are not SPIR-V are refused with `ShaderError.not_spirv`. A compute stage is checked when it is made and a `Shader` when its first pipeline is built (#362).

### Changed
- `Requirements.buffer_device_address` is replaced by `Feature.buffer_device_address` in `Requirements.features` or `Requirements.wanted`, and `Requirement.buffer_device_address` by `Requirement.feature` (#362).
- `Limits.buffer_device_address` is replaced by `features_has(limits.features, Feature.buffer_device_address{})` (#362).
- bufferDeviceAddress is on only when asked for, where it was on whenever the device offered it. An app that reaches buffers by address puts the feature in `features` or `wanted`, and `storage_buffer_address` says so when it is missing (#362).
- An app whose shaders use subgroup operations asks for the matching `Feature`, or its modules are refused (#362).

## [0.53.1] - 2026-12-05

### Changed
- boom requires glfw `^0.12.1` and pins that release. An artifact of a consumer whose entry reaches no glfw code, a headless server beside a windowed game, links on windows, where it was refused with `link.input_invalid` naming `gdi32`, since glfw's shared link entries are loaded only where the image imports from them (#356, briar-systems/mach-glfw#120).

## [0.53.0] - 2026-12-04

### Added
- `DepthCompare` names a pipeline's depth test by depth order (`nearer`, `nearer_or_equal`, `equal`, `farther_or_equal`, `farther`, `always`, `never`), so one `PipelineDesc` tests the same way under a forward or a reversed depth convention (#350).
- `Image.features` holds the device's optimal-tiling features for the image's format, read at creation, with `format_features`, `image_filterable` and `texture_filter_allowed` to ask them (#349).
- `blend_refused_at` names the first colour attachment a blend mode cannot be applied to, and `PassCompatibility` and `pass_compatibility` are public so a caller of `pipeline_init` can build one (#349).

### Changed
- `PipelineDesc.depth_equal` is replaced by `PipelineDesc.depth_compare`. The builders set `DepthCompare.nearer`, the old default, and `depth_equal = true` becomes `DepthCompare.nearer_or_equal` (#350).
- `pipeline_init`, `pipeline_init_depth` and `pipeline_init_sets` take the pass's `*PassCompatibility` in place of an attachment count (#349).
- A linear material binding of a texture the device cannot filter is refused with `MaterialError.unfilterable`, a batched run that states linear on one is dropped and counted, a blending pipeline into an attachment that cannot blend is refused with `PipelineError.blend_unsupported`, and `volume_alloc` refuses a format the device cannot store, sample and filter with `ImageError.format_unsupported`. Each was undefined behaviour on devices without the optional features, which rgba32_float is the format to lack (#349).
- A render target's format is checked only for what every target needs (drawing, sampling, upload and readback). Filtering and blending are checked where a binding or pipeline asks for them (#349).

### Fixed
- Raw readback sizes rgba32_float at 16 bytes a texel and the 10-bit surface formats at 4, instead of refusing them or reading them short, and `render_target_read` refuses every format that is not eight bits a channel (#348).

## [0.52.0] - 2026-12-03

### Added
- A pass may draw into a target's leading colour attachments alone. `PassDesc.colors` names how many, from the first, and the rest stay out of the pass in the layout their last pass left, so it may sample them. A target builds one clearing and one loading render pass, one framebuffer and one compatibility key per leading run (#344).
- `PipelineDesc` gains `depth_write` and `depth_equal`, so a pipeline can test depth without writing it, and pass at equal depth for a far-plane sky (#344).
- `RenderFormat.rgba32_float` for G-buffer and distance targets. It is not required to filter linearly, and `renderer_readback_target` refuses it with `readback_format` (#344).

### Changed
- A `PassDesc` or `PipelineDesc` built as a literal sets the new fields. The builders (`pass_scene`, `pass_overlay`, `pass_world`, `pipeline_desc_3d`, `pipeline_desc_2d`) fill them with the old behaviour (#344).
- Dependencies are selected by release instead of following their dev branches: std `^10.5.0`, glfw `^0.12.0`, audio `^0.12.0`, image `^0.9.0`, font `^0.11.0`, vk `^0.9.0`, gltf `^0.9.0`, shader `^0.7.0` and blit `^0.14.1`.

### Fixed
- Deleting a mesh that was never made, or one already deleted, no longer uncounts a live one, so `renderer_dnit` no longer passes while a real mesh is still live (#344).

## [0.51.0] - 2026-12-01

### Added
- Volumes (#331): a `Volume` is a 3D image a dispatch writes texel by texel and any stage samples filtered, made in a frame by `renderer_volume` in a `VolumeFormat` and deleted with `volume_delete`. It stays in GENERAL layout for life, so a game states no transition, and carries its own linear sampler whose `VolumeWrap` repeats or clamps each axis (`volume_clamped()`, `volume_tiled()`).
- STORAGE_SET holds four storage image bindings from `IMAGE_BASE` (16) and eight sampled ones from `SAMPLED_BASE` (20) past its buffers. A `Bindings` names a call's buffers and volumes for `renderer_dispatch_bound` and `pass_draw_bound`, and a missing or excess volume is refused with an `ImageError` (#331).
- `renderer_buffer_copy` copies one storage buffer into another in the frame, for growing a buffer, and `renderer_readback_target` reads a render target's attachment back in its native format (#330).
- `demo/swarm`, a 3D stress test of up to four million lit bodies run through compute and an instanced pull, a CPU upload, or a draw call per body, with a blit panel of frame costs and load controls and a ramp that finds where frames miss a budget (#326).

### Changed
- boom builds with mach 7. Its manifests use mach 7 keys, shaders use the `gpu.*` attributes, dependencies follow their dev branches, and dependencies are imported by source path (#324).
- Storage sets, descriptor slot and palette blocks and the per-frame storage buffer grow from the device instead of stopping at fixed ceilings, so a frame's draws are no longer capped and a scene issuing thousands never starves the overlay after it (#330).
- `renderer_buffer_update_batch` lands writes in the order given, a later write over an earlier one landing after it, instead of refusing a batch whose writes overlap (#330).
- The surface prefers a 10-bit format with an sRGB colour space where offered, and a window capture is RGBA at eight bits a channel whatever the surface packs (#330).
- `record_barrier` is public (#330).
- blit is pinned at 0.14.0 (#332).

### Removed
- `renderer_draws_left`, `descriptors_left`, `MAX_SLOTS` and `STORAGE_MAX_BYTES`, with the ceilings they described, and `renderer_window_bgra`, since captures are always RGBA. `MAX_STORAGE_SETS` is now `SETS_PER_POOL`, and `BufferError` has no `overlap` case (#330).

### Fixed
- A darwin build links again: mach-audio is pinned where its libSystem link entry carries the name std and mach-glfw use, so `__assert_rtn` has one provider (#339).

## [0.50.0] - 2026-10-04

### Added
- `window_bounds(w)` returns a window's placement: its size, and its position where the platform reports one (none on Wayland). While the window is maximized, fullscreen or borderless, or after it closes, it returns what leaving that state restores, so an app can save it on close in any mode (#318).
- `window_set_bounds(w, placement)` moves and resizes a windowed window, or sets what leaving fullscreen or borderless returns to (#318).
- `window_open_placed(placement, title, mode)` opens a window at a saved placement and straight into its mode, with no windowed frame first. `Config.position` carries a placement through `context_init` (#318).

### Fixed
- `Window.windowed` held stale bounds while the window was windowed. It is now kept current (#318).
- A saved position off every monitor is clamped onto the monitor it overlaps most, or centred when it overlaps none (#318).

## [0.49.0] - 2026-10-02

### Added
- `Limits` reports `device_local_heap_size`, the largest device-local heap, and `unified_memory`, true when device memory is system RAM (integrated and CPU devices, or every heap device-local) (#313). An app can size its memory use from what the device has, since `max_memory_allocation_size` can be UINT64_MAX.
- `renderer_memory_budget(r)` returns that heap's budget and usage through VK_EXT_memory_budget, enabled where a device offers it, and none where it does not (#313).

### Changed
- Built on blit 0.13.0, whose overlays, tooltips and toasts pad each side separately. `overlay.Chrome.pad` is now `theme.Edges`.
- `VK_KHR_portability_subset` is enabled when the device offers it, as the Vulkan spec requires, rather than on every macOS build (#313).

## [0.48.0] - 2026-10-02

### Added
- Required device features (#307). `renderer_init_requiring(r, window, present, require)` takes a `Requirements` record (from `requirements_none()`): a minimum API version, buffer device addresses and timestamps. Requirements filter devices before ranking. If no device that can render meets them, or `BOOM_DEVICE` names one that doesn't, init fails with `DeviceError.unmet` naming the missing requirement. Existing init calls require nothing and are unchanged.

## [0.47.0] - 2026-10-02

### Added
- `renderer_device_info(r)` reports the chosen device (#305): its name, type (`discrete`, `integrated`, `virtual`, `cpu`, `other`), vendor and device ids, API and driver versions, and on Vulkan 1.2 the driver's id, name and info. An app can tell when it runs on a software device.
- `BOOM_DEVICE` picks a device by index (as `vulkaninfo` numbers them) or by part of its name. A value that names no capable device stops `renderer_init` with `DeviceError.no_device_match` or `device_incapable`.

### Fixed
- Device selection prefers a real GPU (#305). It took the first device that could draw and present, so a software driver such as Mesa's lavapipe could be chosen over a GPU. Devices are now ranked discrete, integrated, virtual, other, then cpu, with buffer device address support and API version breaking ties within a type. Mesa's device-select layer order is honoured when `MESA_VK_DEVICE_SELECT` or `DRI_PRIME` is set.

## [0.46.0] - 2026-10-02

### Added
- Buffer device addresses (#297). On a Vulkan 1.2 device that offers `bufferDeviceAddress`, boom enables it and every storage buffer is made addressable, including buffers made inside a frame by `renderer_storage_buffer`. `storage_buffer_address(d, b)` returns a buffer's 64-bit address, so a shader can reach any number of buffers through pointers held in a table. A device without the feature refuses with `BufferError.no_device_address`. `renderer_limits` reports `buffer_device_address` and `max_memory_allocation_size`.

### Changed
- Requires mach 6.10.1 (`mach = "^6.10.1"`), whose SPIR-V physical pointers need no `int64` (briar-systems/mach#4401).

## [0.45.1] - 2026-10-02

### Fixed
- Glyphs with a round bottom no longer draw a pixel below their line at fractional scales (#299). The blit glyph source and boom's own text atlas place each glyph's bitmap a whole number of pixels from the pen and the baseline, so every glyph on a line shares one baseline whatever its fractional position.

## [0.45.0] - 2026-10-02

### Added
- `renderer_storage_buffer(r, size)` makes a storage buffer inside a frame without waiting for the queue or the device (#292). Its zero fill is recorded into the frame's command buffer between passes, behind a storage barrier, so anything recorded after it in the frame sees zeroes. `storage_buffer` is unchanged for callers outside a frame.

## [0.44.0] - 2026-10-02

### Added
- GPU timestamp queries (#281). `renderer_timer` hands out a `GpuTimer`, `renderer_timer_begin`/`renderer_timer_end` (or `pass_timer_begin`/`pass_timer_end` inside a pass) bracket recorded work, and `renderer_timer_take` returns its `Duration` a few frames later without waiting. `renderer_limits` reports `timestamp_valid_bits` and `timestamp_period`, both zero on a queue that cannot write timestamps.
- Batched buffer writes (#285). `renderer_buffer_update_batch` writes a list of `BufferWrite` regions through a per-frame staging buffer as one copy, with one barrier before and one after. Overlapping writes in a batch are refused with `BufferError.overlap`. `renderer_barriers` counts the storage barriers the last frame recorded.
- A frame clock (`src/graphics/retire.mach`, #282): every frame takes a serial, and work that waits on the GPU acts once that serial's fence has passed. Readback, deferred deletion and timers all run on it.

### Changed
- Deleting a mesh, texture, storage buffer, compute pipeline, readback, shader or render target no longer waits for the device (#282). It is queued and freed once the frames that may use it have finished. `vk_dnit` frees everything left at shutdown.
- `frame_begin` returns `res[FrameBegin, Error]` (#286): `begun`, `stale` or `busy`. `renderer_begin_frame` still returns `res[bool, Error]`, with a busy slot as `ok{false}`.

### Fixed
- A fence-wait timeout no longer reuses a frame slot the GPU may still be using (#286). The slot is left untouched and the frame is skipped, and the next frame waits on it again.

## [0.43.0] - 2026-10-01

### Changed
- Requires mach 6.9, and mach-shader moves to 0.5 (`^0.5`). mach 6.9 no longer accepts the 6-operand image handle mach-shader 0.4 uses, so boom 0.42 stops building under it. mach-shader 0.5 brings compute shared memory, barriers, atomics and subgroup operations to boom's shaders. A consumer that pins mach-shader itself moves its pin to `^0.5` with boom.

## [0.42.0] - 2026-10-01

### Changed
- blit moves to 0.12 (`^0.12`), which adds a wrapping flow layout (`layout.rows`, `widget.flow`, `begin_flow` / `end_flow`). A consumer that pins blit itself moves its pin to `^0.12` with boom.

## [0.41.0] - 2026-10-01

### Changed
- Breaking: boom depends on blit `^0.11` (#271), for the #92 epic's follow-ups in briar-systems/blit 0.11.0: a passthrough central dock node for an app's own view behind the docks, keyed toasts anchored to any rect, tab placement in a dock, docked body padding, label overflow and a main menu bar that takes its row from the free area. boom's API carries blit types, so a consumer moves its own blit pin to `^0.11` with boom.

### Fixed
- The demo manifests no longer set the deprecated `default = true` target key, so demo builds print no manifest warning (#273).

## [0.40.1] - 2026-10-01

0.40.0 was tagged but never published: its macOS build failed to link. 0.40.1 is the first release with the 0.40.0 changes below.

### Fixed
- boom links on macOS again (#267). It requires mach-glfw 0.11.2, which attributes the darwin imports its IME support added (`CFLocaleCopyPreferredLanguages`, `CFMakeCollectable`, `objc_autorelease`).

## [0.40.0] - 2026-10-01

### Added
- A blit input adapter in blitui (#255): `BlitInput` fills blit's frame input
  from a boom window, with the clock, pointer and presence, every button,
  both wheel axes in pixels, typed text, key presses and releases, held
  modifiers and button events with their positions (#259). It serves blit's
  clipboard requests and cursor shape, and hands blit's `next_frame` to the
  engine loop.
- IME composition in the adapter (#257): a `compose` event carries the IME's
  in-progress text and caret into blit's text fields, and blit's IME rect
  places the candidate window, converted from framebuffer pixels to window
  coordinates. Text input is on only while a blit field takes text.
- An opt-in wait in the engine loop: `context_wake` lets a frame ask for the
  next one now, at a time, or on input, the soonest request winning.
  `window_wait` and `window_wait_timeout` sleep until an event.
- Mouse buttons X1 and X2, the Home, End, Page Up, Page Down and Insert keys,
  super as a modifier, and nine standard pointer shapes
  (`window_set_cursor_shape`).
- Indexed, scissored drawing for blit's draw list (#256): `pass_list`,
  `pass_draw_list`, `pass_set_clip`, `pass_state`/`pass_restore`, a
  premultiplied blend mode and program, and blit consumer spans through
  `blit_renderer_on_span`.

### Fixed
- An idle loop sleeps (#263). The engine no longer resets the wake request to
  now each frame, and window waits keep sleeping through Wayland events that
  reach no callback, such as the buffer release after each present.

### Changed
- Breaking: blitui follows blit 0.10's draw contract (indexed, scissored,
  premultiplied runs) and glyph-source contract (an optional `shape`, `scale`
  as style size times interface scale). Depends on blit 0.10.1.
- Depends on mach-glfw 0.11 for IME support.
- demo/blit hosts blit's demo gallery on boom's renderer and draws nothing
  while idle.

## [0.39.0] - 2026-09-30

### Added
- `window_refresh_hz` (#247) reads the refresh rate of the display the window
  is on now, so moving a window to another display changes the answer. Zero
  means unknown and the caller picks its fallback.
- A renderer for blit's draw list (#242), exported as `boom.graphics.blitui`.
  `BlitRenderer` mirrors a blit context's atlas pages into boom textures,
  uploading only dirty rows, and allocates nothing per frame. `BlitGlyphs`
  answers blit's glyph source from a boom `Typeface`, so blit text is
  TrueType and rasterised at the interface scale. Depends on blit 0.9.
- `pass_draw_triangles_filtered` draws a triangle list with its texture
  filter named per draw.

### Fixed
- Virtual paths resolve with `/` on every OS (#251). Windows resolved
  `res://art/hero.qoi` to `assets\art\hero.qoi`, and a backslash root now
  converts too. A verbatim `\\?\` root keeps `\` joins, since Windows reads
  it literally.
- Float constants are written as the exact values their type stores, which
  mach 6.8 warns on otherwise. Nothing changes numerically.

### Changed
- std moves to 9.4.1.
- CI installs zig with setup-zig, which uses mirrors and caches.

## [0.38.0] - 2026-09-30

### Added
- Pointer presence (#243). `Input.pointer_in` is false until the pointer
  enters the window and false again after it leaves, and each enter or leave
  is queued as `Event.pointer` in order with the moves around it. While
  `pointer_in` is false, `mouse_x` and `mouse_y` keep the last position
  inside the window, so an app checks `pointer_in` before treating them as a
  pointer. Installing the event sink reads whether the pointer is already
  over the window.

### Changed
- CI moves to the family's per-repo template: each runner builds and tests
  its own target, and the release publishes the tag and these notes with no
  archives.

## [0.37.0] - 2026-09-30

### Added
- More than four storage bindings (#234). A dispatch or storage draw binds as
  many storage buffers as the device allows, up to a boom-wide cap of 16.
  `renderer_limits` reports the device's `max_per_stage_descriptor_storage_buffers`
  and `max_descriptor_set_storage_buffers`, and boom's own
  `max_dispatch_bindings` and `max_draw_bindings` (#238). A compute stage may
  bind up to the per-stage limit. A storage draw is capped at that limit less
  set 0's two storage buffers.
- Binding past a limit is refused: a list longer than the call's limit with
  `BufferError.too_many`, and a shader that declares a set 1 binding past it
  with `ShaderError.storage_binding` when it is built.

### Changed
- `MAX_STORAGE_BINDINGS` is now 16 and only a cap. Code reads
  `renderer_limits(...).max_dispatch_bindings` or `max_draw_bindings` instead.
  `storage_bindings_valid` takes the allowed count, and `BufferError.bindings`
  now only means a nil or deleted buffer at an index.

## [0.36.0] - 2026-09-30

### Added
- Clipboard access on the window (#217). `window_clipboard_get(a, w)` returns
  an owned UTF-8 copy, which reads as an empty string when the clipboard is
  empty, not text, or the window is closed. `window_clipboard_set(w, text)`
  writes it. A round trip runs under xvfb on both linux legs in CI.
- File drop events (#218). `Event.drop` carries the dropped paths, copied
  into one block the event queue owns. Its paths stay valid until the next
  `window_poll`, which frees the drops popped since the last poll for every
  window's queue, so an event loop needs no extra call.

### Changed
- `window_set_event_sink` returns `err[WindowError]`, with a new
  `WindowError.alloc` case, since registering a window's queue for drop
  release can fail to allocate. A closed window returns `closed`.
  `context_init` reports a failed registration as `ContextError.window`.

## [0.35.1] - 2026-09-30

### Fixed
- Text from a vector face renders evenly (#224). Its glyphs are placed at
  fractional pixels, and their atlas pages were point sampled, which dropped
  or doubled a stroke depending on where each glyph landed. A 2D draw can now
  state how its texture is sampled, and `text_draw` samples a vector face's
  pages linearly and a pixel face's with nearest, as before.

## [0.35.0] - 2026-09-30

### Added
- A `linux-arm64` target (`aarch64`, `linux`, `aapcs64`) on the library, the
  tests and every demo, built, tested and run natively in CI on
  `ubuntu-24.04-arm`, where the vulkan, compute and text demos run under
  xvfb (#215).
- Text input (#216). `Event.text` carries each unicode codepoint GLFW
  reports after layout, shift and dead keys, queued in order after the key
  event of the same press. It is queue-only, with no polled `Input` state.
- `renderer_limits` returns the physical device's `Limits`, read once when
  the device is picked (#219): `max_storage_buffer_range`,
  `max_compute_work_group_count`, `max_compute_work_group_invocations`,
  `max_compute_work_group_size`, `max_compute_shared_memory_size` and
  `min_storage_buffer_offset_alignment`. The record is zeroed until
  `renderer_init` succeeds. The compute demo fails if a device reports less
  than the Vulkan minimums.

### Changed
- Dependencies move to mach-glfw 0.10 (`^0.10`), mach-audio 0.11 (`^0.11`)
  and mach-vk 0.8 (`^0.8`), each of which adds linux aarch64 (#215). The
  glfw archive is now built position independent.

## [0.34.0] - 2026-09-29

### Added
- Compute on the GPU in the same frame as the draws (#207).
  `boom.graphics.compute` has `StorageBuffer` (device-local, zero-filled,
  with one-shot `storage_buffer_upload` and `storage_buffer_read` for load
  time and tests), `Compute`, a pipeline from a SPIR-V module whose entry is
  `comp_main`, and `Readback`, one host staging buffer per frame in flight.
  All three are counted in `Live`, so `renderer_dnit` refuses while they are
  held. `renderer_buffer_update`, `renderer_dispatch`,
  `renderer_dispatch_indirect` and `renderer_readback` record between passes,
  fenced by global memory barriers on each side, and are refused inside a pass
  or outside a frame. `renderer_readback_take` returns the newest finished
  copy and never waits. A dispatch or storage draw binds up to
  `MAX_STORAGE_BINDINGS` (4) buffers at `#[storage(1, n)]`, set 1
  (`STORAGE_SET`) for compute and graphics alike. `pass_draw_storage` and
  `pass_draw_storage_indirect` draw from storage buffers with a game shader
  and no vertex input. `demo/compute` steps, reads back and draws a cell
  grid, and CI runs it under xvfb.

### Changed
- The audio dependency is pinned at mach-audio 0.10.1, which builds for
  aarch64 darwin (briar-systems/mach-audio#75). `^0.10` already admits it.
- The graphics queue is taken from a family that also supports compute, so a
  device whose graphics family does not compute is refused (#207). A game
  `Shader`'s pipelines carry set 1 in their layout, and a pipeline for an
  empty vertex format declares no vertex binding. `buffer_copy` is fenced on
  both sides.
- CI seeds mach 6.7.0, the first release that compiles a compute stage, and
  the five built-in shaders and the `lighting` and `shader` demos are
  reformatted to its layout, with no other change (#207). The library's own
  `mach` requirement is unchanged.

### Fixed
- A readback is fast (#212). `Readback` slots and `storage_buffer_read`
  stage in host-cached memory where the device offers it, invalidate a
  non-coherent mapping before reading, and copy by words, where they copied
  byte by byte from uncached memory. `buffer_write` copies uploads by words
  too. `buffer_init_prefer` picks a memory type carrying a preferred property
  and falls back to the required ones, `buffer_invalidate` is new, and
  `renderer_readback` and `renderer_readback_take` keep their signatures.
- **Breaking.** A draw list's colours display as authored on an sRGB surface
  (#206). blit authors its vertex colours for display, and the ui fragment
  stage wrote them unchanged to an sRGB swapchain, which encoded them a second
  time, so `#141417` displayed as `#50555f`. `ui_frag` now decodes a draw
  list's rgb to linear, per fragment, when the surface encodes, and alpha is
  untouched. `ScreenUniforms` gains a `decode: Vec4` member, 1 in x when the
  run's colours are sRGB and the renderer is sRGB, and a game's own 2D shader
  drawing a list reads that decision from it. `Batch2D` records the
  `ColorSpace` of its run, and `batch_breaks` takes the incoming run's space
  and breaks on a change, so a draw list and a sprite from the same atlas no
  longer coalesce into one draw. Sprite and tile tints stay linear.
  Translucent UI still blends in linear light on an sRGB attachment. The
  vulkan demo checks that the surface target reads back its draw list's exact
  bytes.

## [0.33.0] - 2026-09-26

### Changed
- **Breaking.** boom requires mach 6 (`mach = "^6"`) and builds against std
  9.0, declared `^9.0` (#200). The graphics dependencies move to their mach 6
  releases: glfw `^0.9`, audio `^0.10`, image `^0.8`, font `^0.9`, vk `^0.7`,
  gltf `^0.8` and shader `^0.4`, each pinned by its gitlink (std 9.0.0, glfw
  0.9.0, audio 0.10.0, image 0.8.0, font 0.9.0, vk 0.7.0, gltf 0.8.0, shader
  0.4.0). Resolution is flat, so a consumer moves its root to mach 6 and std
  9 with this release. Nothing boom exports changes shape, and std 9's one
  behaviour change, an empty needle in `str_index_of` and its relatives,
  touches nothing boom calls. The demos declare `mach = "^6"` and pin std
  `tag/v9.0.0`.
- Every test is named by identifier (`test subject__case`), as mach 6
  requires, and the suite is pruned to mach's test policy, from 488 tests to
  246 (#200). Sweeps and near-duplicates fold into one test per subject, and
  checks of trivial code, the timing-dependent audio claim race, the
  environment-dependent live-clock and vfs user-root checks, and a face
  decode pin on a miscompile fixed in mach 5.2.1 are gone. Test-only helpers
  are `#[testing]`. `test/selections/verify.sh` matches declared tests to
  `mach test --list` by qualified name.
- CI seeds mach 6.1.0, and the library, its test fixture and the demos drop
  the 52 imports it reports as unused (#202).
- The examples move from `examples/<name>` to `demo/<name>` (#196), each still
  its own project, and their artifact entries move under `src/bin/`:
  `src/bin/main.mach` for each executable, and `src/bin/shaders/` for the
  lighting and shader demos' shader artifacts. Nothing boom exports changes.

### Fixed
- The CI fresh-root check builds the cube demo's source (#196). It copied the
  source beside the entry `mach init` scaffolds, where mach 5.12 never
  compiled it, so the check built a hello world that never reached boom.

## [0.32.0] - 2026-09-25

### Changed
- **Breaking.** boom builds against std 8.1 and requires mach 5.12 (#192).
  `[dep.std]` is `^8.1` and the graphics dependencies move to their std 8.1
  releases: glfw `^0.8`, audio `^0.9`, image `^0.7`, font `^0.8`, vk `^0.6`,
  gltf `^0.7` and shader `^0.3`, each pinned by its gitlink (std 8.1.1, glfw
  0.8.1, audio 0.9.1, image 0.7.1, font 0.8.1, vk 0.6.1, gltf 0.7.2, shader
  0.3.2). Resolution is flat, so a consumer must move its root to std 8 and
  mach 5.12 with this release, and rebuild anything that links std rather
  than only recompiling it. 8.1 is the floor because std 7.5 through 8.0
  overwrite the thread pointer the C runtime set, which crashes GLFW, the
  Vulkan loader and miniaudio on linux (briar-systems/mach-std#915). Nothing
  boom exports changes shape and no source changed for std: std 7 and 8
  changed `io.runtime.make`, `data.toml.Value` and `buffers.SecretSource`,
  which boom does not use, and made the page, testing and arena allocators
  honour `align`, which only ever returns a block at least as aligned as
  before from the page allocator boom uses.
- boom imports GLFW by its bare name, `use glfw;`, since glfw 0.8.1 moves its
  entry module to `glfw.lib.glfw` (#192). boom takes Vulkan's
  `vkGetInstanceProcAddr` from GLFW, so vk 0.6.1 no longer declaring the
  loader link changes nothing here.
- The text fixture's tests run under `mach test . --lib tests` (#192). mach
  5.12 tests only the selected artifact's closure (briar-systems/mach#3813),
  and the library does not reach `src/graphics/text/fixture.mach`, so
  `mach test .` alone dropped its 7 tests. The test-only `[artifact.tests]`
  (`src/lib/tests.mach`) reaches it, and `test/selections/verify.sh`, run by
  the CI verify hook, fails when a test declared under `src` is collected by
  neither run on any target. CI seeds mach v5.12.0 until the family pin moves
  (briar-systems/.github#103), and the examples pin std v8.1.1.
- The five `shader-*` artifact entries move from `src/shaders/` to
  `src/bin/shaders/` (#193), so every artifact entry sits under `src/lib/` or
  `src/bin/`. The modules' paths change from `boom.shaders.*` to
  `boom.bin.shaders.*`, which nothing imports: they are SPIR-V entry points
  the library embeds through `{artifact.shader-*.out}`, and that output path
  is unchanged. The built modules are byte-identical.

## [0.31.0] - 2026-09-19

### Changed
- boom builds against std 6.0 and requires mach 5.9 (#186). The glyph metrics
  and atlas cell maps key by `u32` and now use `std.collections.map`'s natural
  hash and equality (std 6 dropped the `hash_u32`/`eq_u32` helpers). Nothing
  boom exports changes shape. A consumer's root std moves to 6.0 with it, and
  its own std 6 migration is `dep/std/MIGRATION.md`.
- The seven library dependencies (glfw 0.7, audio 0.8, image 0.6, font 0.7,
  vk 0.5, gltf 0.6, shader 0.3) are declared by version range and pinned by
  their gitlinks, as std has been since 0.30.0 (#186). mach 5.9 seeds a
  transitive range from the declaring dependency's own pin, so a fresh
  `mach init` root that adds boom by path or by git realizes the whole
  closure. boom's examples are untracked roots with no pin of their own, so
  they resolve with `mach dep update . --all` rather than `mach dep pull .`.

## [0.30.0] - 2026-09-19

### Changed
- **breaking.** boom builds against std 5.7 and requires mach 5.7 (#184). std 5
  split the monotonic clock from wall-clock time: `time.monotonic()` is
  `time.instant()` and returns an `Instant`, so `Clock.start`, `Clock.last`,
  `clock_at(base)` and `clock_sample(c, now)` take `std.chrono.time.Instant`
  where they took `Time`. A fresh `mach init` root that depends on boom takes
  the std mach selects, which overrides every pin beneath it, and that is now
  what CI builds (`.github/ci/verify.sh`) so the consumer's shape is covered.
  Migration: move the root project's std to 5.7 and mach to 5.7, and anything
  that anchored a `Clock` or sampled it by hand passes an `Instant` from
  `instant()`. boom now declares std by version range (`^5.7.1`), so a
  consumer's `mach init` root and boom agree on the newest std the range
  admits instead of colliding on an exact tag, and takes the family releases
  built on std 5.7: glfw 0.6.0, audio 0.7.0, image 0.5.0, font 0.6.1, vk
  0.4.0, gltf 0.5.0, shader 0.3.0. Those stay exact tags until mach resolves a
  transitive range from the dependency's own pin (mach#3689, #186).

## [0.29.0] - 2026-09-19

### Added
- graphics: the window can be read back. `renderer_capture(r, out, len)` arms
  a copy of the frame being drawn, taken between its last pass and the present
  and delivered into `out` by `renderer_end_frame`; a presented image belongs
  to the presentation engine and cannot be read, so the read is of the frame
  in hand (#53). `renderer_window_readable` says whether the surface offered
  `TRANSFER_SRC` on its images (it is requested only when offered, never
  assumed), `renderer_window_bytes` is `width * height * 4`, and
  `renderer_window_bgra` gives the channel order. Refused with
  `RendererError.no_frame` outside a frame, the new
  `RendererError.window_readback` when the surface cannot be read, and
  `ImageError.readback_short` when `out` is too small. examples/vulkan checks
  the window's pixels against the frame's geometry, skips when the surface
  cannot be read, and fails on that skip under `--require-readback`, which is
  how CI runs it.

### Changed
- graphics: **breaking.** `renderer_dnit` returns `err[Error]` and refuses with
  `Error.in_use{Live}` while the game still holds a texture, mesh, model,
  render target, font (or standalone atlas) or shader created against its
  device, leaving the renderer as it was (#175). The device counts each kind at
  the public boundary, every `*_delete` decrements, and `renderer_retire_mesh`
  hands a mesh's count to the renderer. `renderer_live` and `device_live` read
  the counts. Migration: handle the result of `renderer_dnit`, and if it
  refuses, the payload says what was never deleted. A `Shader` counts once it
  has built a pipeline.

## [0.28.0] - 2026-09-18

### Removed
- physics: **breaking.** `boom.physics` is gone: `Physics`, `physics_new`,
  `physics_add`, `physics_remove`, `physics_set_velocity`, `physics_velocity`,
  `physics_set_restitution`, `physics_step`, `physics_contact_count`,
  `physics_contact`, `Contact`, `BodyId`, `PhysicsError` and `MAX_BODIES`, and
  with it `Event.collision` and `CollisionEvent`, which nothing raised, and the
  `phys` dependency (#170). mach-phys is the family's physics axis and nothing
  consumed boom's AABB solver. Migration: use
  [mach-phys](https://github.com/briar-systems/mach-phys) directly (its 2D
  rigid-body roadmap is mach-phys#5). What the wrapper added, writing a body's
  position back into a `Transform` and reporting contacts as `Vec3`, is a few
  lines in the game that owns the world.
- graphics: **breaking.** `boom.graphics.assets` is gone: `CAPACITY`, `Handle`,
  `Assets`, `assets_new`, `assets_texture`, `assets_texture_get`,
  `assets_release`, `assets_live_count`, and `Capacity.assets` (#156). The store
  was the one piece of boom that owned resource state and policy, it covered
  textures only, and nothing in boom or its consumers used it. Migration:
  `assets_texture(s, d, path)` becomes `texture_load(d, path)` plus whatever
  caching the game wants, `assets_texture_get` is the `*Texture` the game
  already holds, and `assets_release` is `texture_delete`. Shared ownership,
  generation-checked handles and hot reload belong in a library beside boom.
  `boom.vfs` and the vpath loaders (`texture_load*`, `mesh_load`, `model_load`,
  `font_load*`, `typeface_load`, `sound_load`) stay, as stateless conveniences
  over the byte constructors.

### Fixed
- graphics: a reversed-depth window pass that asks for no clear now draws.
  The first window pass of a frame loads depth at the far value of its own
  convention rather than a fixed 1.0, which a GREATER test could never pass
  (#162). The colour still loads black when the pass asks for none.

### Changed
- text: mach-font is v0.5.0, whose `glyph_info` measures a glyph's resolved
  outline rather than reading the glyf header, so a font whose stored boxes are
  stale or zero now places correctly. For every shipped font the numbers are
  identical, checked by the device-free fixture against DejaVu. A `Typeface`
  now owns the outline scratch its faces measure through, sized from the
  face's maxima, so `typeface_from_static` takes an allocator for it.
### Changed
- lifecycle: **breaking.** `context_shutdown` returns `err[ContextError]` and
  refuses with `ContextError.window{WindowError.in_use{n}}` while `n` renderers
  still hold a surface on the window, leaving it open (#157). Teardown order is
  resources, then the renderer, then the context: a renderer's surface is
  created from the window, and every resource is released against the
  renderer's device, so the reverse of creation is the only order in which
  nothing dangles. `window_close` returns the same result. Migration: tear the
  renderer down before `context_shutdown` (an `f_dnit` hook already runs before
  `run` returns), and handle the result. Deleting a resource after
  `renderer_dnit` is documented on every `*_delete` and not enforced.
- window: **breaking.** A refused mode says what was asked and what was
  missing (#157). `WindowError.no_monitor` carries `ModeRefusal{mode, part}`,
  with `part` either `monitor` or `video_mode`, and `WindowError.create`
  carries `ModeCreate{mode, cause}`. `window_error_message` names both. A
  caller can now fall back to windowed only when a monitor-attached mode was
  refused, rather than retrying every failure.
### Changed
- ci: release runs are serialized per tag, so a tag push GitHub delivers twice
  publishes once (#166).

## [0.27.0] - 2026-09-17

### Changed
- license: the copyright holder is Briar Systems LLC.
- build: every manifest declares `mach = "^5.3"`, so boom needs mach 5.3 or
  later and mach 5.3+ no longer warns about a missing compiler range.
- graphics: the window's render pass begins with the first pass drawn to it
  rather than in `renderer_begin_frame`, so that pass's `PassDesc.clear` is the
  window's clear on load (#113). It is the window's background colour, with no
  new API, and it no longer pays for a second full-window clear on top of a
  black one. The pixels are unchanged. Only a later window pass that clears still
  records a clear in place. At the frame loop level, `frame_begin` no longer
  opens the window pass, and `frame_end` clears to black when nothing drew.
- graphics: `frame_begin_pass` takes the depth value to clear to, after the
  colour (#113). It is not forwarded by `boom.graphics`.

## [0.26.0] - 2026-09-17

### Added
- graphics: text is three layers (#152).
  - `Typeface` holds a font file's bytes and parsed tables, with no size and
    no device: `typeface_from_bytes`, `typeface_from_static` for embedded
    bytes, `typeface_load` and `typeface_delete`.
  - `FontFace` is a typeface at one size and policy, and is everything layout
    needs without a device: `face_init`, `face_glyph` (glyph index, advance,
    bearing), `face_line_height`, `face_ascent`, `face_descent`,
    `face_measure`, `face_height` and `face_lines`.
  - `GlyphAtlas` holds the rasterized cells for one face and does the drawing:
    `atlas_init`, `atlas_preload`, `atlas_draw`, `atlas_cell_count`,
    `atlas_page_count` and `atlas_missing`.
  - The glyph index is the contract between face and atlas.
  - Layout, and tests of layout, no longer need a renderer. One file drawn at
    several sizes is held and parsed once.
- graphics: `text_next` is the UTF-8 walk every measure and draw uses. It lets
  layout built outside boom step by codepoint and read one advance per
  codepoint from `face_glyph`, instead of measuring one byte at a time.
- graphics: `font_typeface`, `font_face` and `font_atlas` expose the layers a
  `Font` owns.
- graphics: `TextError.in_use` refuses `typeface_delete` while a face still
  borrows the typeface, and `face_delete` while an atlas still borrows the
  face.

### Changed
- graphics: `Font` owns one `Typeface`, `FontFace` and `GlyphAtlas`, and every
  existing `font_*` and `text_*` signature is unchanged. It remains the API for
  one font at one size.
- graphics: `text_measure`, `text_height` and `text_lines` go through the face
  and never rasterize or upload. A measured string is rasterized the first
  time it is drawn or preloaded. `font_glyph_count` counts codepoints measured
  or drawn, and `font_missing` adds the glyphs whose metrics could not be read
  to those the atlas could not draw.
- graphics: `FontRaster`, `FontSizeMode`, `FontOptions`, `font_options` and
  `font_pixel_options` are declared in `boom.graphics.text.face`, and
  `ATLAS_PAGE`, `ATLAS_PAGE_MAX` and `MAX_PAGES` in `boom.graphics.text.atlas`.
  All of them are still exported from `boom.graphics` under the same names.

## [0.25.1] - 2026-09-16

### Changed
- build: builds with std 4.0 and the graphics releases on it: mach-glfw 0.5.1,
  mach-audio 0.6.1, mach-image 0.4.1, mach-font 0.4.1, mach-phys 0.3.1,
  mach-vk 0.3.1 and mach-gltf 0.4.1. mach-shader stays at 0.3.0. std 4.0 needs
  mach 5.2.0 or later. No std or dependency type in boom's public API changed.
  An `io.error.Error` that reaches a caller through `ContextError`,
  `EngineError`, the clock or a file load can carry a more specific `kind` than
  before (`IO`, `NOT_FOUND` and others instead of `OTHER`), and its `code` is 0
  when std raised the error itself.

## [0.25.0] - 2026-09-16

### Added
- graphics: `texture_upload_region` overwrites a rectangle of a texture that is
  already live and keeps everything it does not cover. The glyph atlas fills
  one cell at a time this way. Unlike a fresh upload it transitions from
  `SHADER_READ_ONLY_OPTIMAL` rather than `UNDEFINED`, because a partial write
  has to preserve the rest of the image. A rectangle outside the image is
  `ImageError.region`. Dimensions never change, since resizing a texture that a
  recorded quad samples would move that quad's source rectangle.
- graphics: `font_preload` rasterizes every codepoint in a string without
  drawing it, moving the first-use cost of a screen of text to load.
  `text_height` and `text_lines` report the block a string draws as, and
  `font_glyph_count`, `font_page_count` and `font_missing` report what the atlas
  holds.

### Changed
- graphics: **Breaking.** `FIRST_CP`, `LAST_CP` and `GLYPH_COUNT` are gone
  along with the fixed 95-glyph table behind them. A face's coverage is no
  longer a range that can be named at compile time. `ATLAS_PAGE`,
  `ATLAS_PAGE_MAX` and `MAX_PAGES` describe the paged atlas instead.
- graphics: **Breaking.** `text_measure` reports the widest line rather than
  the sum of every advance. For a string that is all ASCII and has no line
  break, the result is bit-identical to 0.24.0 at every size and in both raster
  modes. It differs in two cases only:
  - a string containing `\n` returns its widest line instead of the sum of all
    its lines
  - a byte of 0x80 or above now counts. A whole UTF-8 sequence measures as its
    glyph, and a byte measured on its own (a lead or continuation byte out of
    context) measures as U+FFFD. In 0.24.0 both measured 0. A caller that
    measures text one byte at a time now needs to measure whole codepoints.

### Fixed
- graphics: `text_draw` and `text_measure` display non-English text (#112).
  The atlas covered ASCII 32 to 126 and the string was walked one byte at a
  time, so every byte of a multi-byte UTF-8 sequence was dropped and Chinese
  text drew nothing. Strings are decoded as UTF-8 and any codepoint the face has
  a glyph for draws, so CJK, Cyrillic, Greek and accented Latin render. A
  codepoint the face lacks draws its `.notdef` box, and a malformed byte draws
  U+FFFD instead of stalling the walk. Glyphs are rasterized the first time they
  are asked for and kept for the face's life, since a CJK face carries tens of
  thousands of them. The atlas is paged and a page never resizes, so quads
  already recorded keep their UVs. A cell belongs to a glyph rather than a
  codepoint, so every unsupported character shares one `.notdef` cell. Past
  `MAX_PAGES` a glyph keeps its advance and draws blank, and `font_missing`
  counts it.
- graphics: `\n` starts a new line box instead of being dropped, and other
  control characters contribute neither a quad nor an advance.
- graphics: glyph outline scratch is sized from the face's `maxp` maxima and
  the rasterizer's curve subdivision at the cell size, not a fixed 512 points
  and 1024 edges that a dense Han glyph overflows.
- graphics: a `Font` owns a copy of its encoded bytes, because it rasterizes
  after load. `font_from_bytes` still borrows the caller's span only for the
  call. A face without a usable cmap or horizontal metrics is refused at load.

## [0.24.0] - 2026-09-16

### Added
- graphics: `pass_set_region` restricts the draws that follow to a pixel
  viewport and matching scissor inside the pass without changing its projection,
  so one target can hold several independently drawn cells such as a shadow
  atlas. Out-of-bounds regions are refused and counted in `renderer_refused`.
  `pipeline_bind_region` is the pipeline-level form.
- graphics: `model_joint` resolves a uniquely named joint to its skin index, and
  `skeleton_globals` exposes posed joint transforms, so a game can attach props
  to sockets without depending on exporter joint order.

### Changed
- build: **Breaking.** Builds with std 3.2 and the family releases on it:
  mach-glfw 0.5.0, mach-audio 0.6.0, mach-image 0.4.0, mach-font 0.4.0,
  mach-phys 0.3.0, mach-vk 0.3.0, mach-gltf 0.4.0 and mach-shader 0.3.0. A
  consumer that declares its own `std`, `image`, `audio` or `shader` moves those
  pins to the same releases. With std 3.2, Windows binaries link `advapi32.dll`.
- build: **Breaking.** Builds with Mach 5.0 and std 2.1. Dependencies are
  declared under their project ids (`std`, `glfw`, `audio`, `image`, `font`,
  `phys`, `vk`, `gltf`, `shader`) and pinned by the committed `dep/` gitlinks
  in place of `mach.lock`. Profiles state every field, and the linux target,
  debug profile and `boom` library artifact are the defaults, so a consumer's
  `use boom;` binds `boom.lib.boom`. A consumer declares `[dep.boom]` alone.
- build: the built-in shaders are `shader-*` artifacts on a `spirv` target in
  the `vulkan1.0` environment, which the library artifact requires and embeds
  through `{artifact.shader-<name>.out}`. The committed `res/spv` modules are
  gone: a library artifact's requirements travel with the dependency
  (mach#3420), so a consumer builds them as part of building boom. The modules
  are SPIR-V 1.0, which every Vulkan instance version accepts.
- api: **Breaking.** Every failure is a closed error tag and every absence is
  `opt`, following std 2's representation rules. `Result[T, E]` is `res[T, E]`,
  `Result[bool, E]` whose payload was always true is `err[E]`, and each error
  tag has a static `*_error_message` renderer.
- vfs: `vfs_resolve` and `vfs_user_data_root` return `res[str, VfsError]`,
  `vfs_register` returns `err[RegisterError]` (`builtin`, `full`), and the new
  `vfs_read_bytes` returns `res[Vector[u8], ReadError]` (`path`, `read`) for
  every loader.
- window: `WindowMode` is a tag (`windowed`, `borderless`, `fullscreen`) and
  `window_mode_is_valid` is gone. `window_open` and `window_open_mode` return
  `res[Window, WindowError]` (`init`, `no_monitor`, `create`, `closed`),
  `window_set_mode` returns `err[WindowError]`, `Window.handle` and
  `Window.monitor` are `opt`, and `window_handle` returns the optional handle.
- event: `Event` is a tag with one typed case per kind (`close`, `key`,
  `mouse_button`, `mouse_move`, `scroll`, `resize`, `collision`) in place of a
  kind field and four integer slots. `queue_pop` returns `opt[Event]` and
  `queue_push` returns `err[QueueError]`.
- context and engine: `context_init` returns `err[ContextError]` (`config`,
  `window`, `clock`), `Config.mode` is the `WindowMode` tag, `run` returns
  `res[i64, EngineError]`, `clock_new` returns `res[Clock, io_error.Error]` and
  `clock_tick` returns `err[io_error.Error]`.
- input and gamepad: `PAD_NONE` is gone and `pad_first_pressed` returns
  `opt[usize]`, `PadStick` is a tag, `gamepad_add_mappings` returns
  `err[glfw.Error]` and `gamepad_name` returns `opt[str]`.
- physics: `NO_BODY` is gone and body ids are slot indices. `physics_add`
  returns `res[BodyId, PhysicsError]` (`full`, `no_body`), the velocity and
  restitution setters return `err[PhysicsError]`, `physics_velocity` returns
  `opt[Vec3]` and `physics_contact(p, index)` returns `opt[Contact]`.
- audio: `audio_init` returns `err[AudioError]`, the sound loaders return
  `res[Sound, AudioError]`, and `audio_dnit` and `sound_free` return
  `err[allocator.Error]`. `AudioError` wraps mach-audio's `BufferError`,
  `DeviceError` and `DecodeError`, a `vfs.ReadError` as `load`, and boom's
  `empty_clip` and `zero_frames`. `voice_none` is gone and `audio_play` and
  `audio_play_ex` return `opt[VoiceId]`.
- graphics: the inline-message `Error` record, `error` and `error_msg` are
  replaced by the `Error` tag, whose cases name the refusing layer (`alloc`,
  `vulkan`, `loader`, `device`, `uninitialized`, `full`, `load`, `buffer`,
  `image`, `shader`, `pipeline`, `target`, `renderer`, `mesh`, `model`,
  `texture`, `text`) with `error_message` and `vk_result_message`.
- graphics: `renderer_init(r, window: *Window)` and
  `renderer_init_with_present(r, window, present)` take the boom window and
  read its size, and return `err[Error]`. `renderer_begin_frame(r)` returns
  `res[bool, Error]` in place of its out parameter, and `renderer_end_frame`,
  `renderer_resize`, `renderer_set_present_mode`, `renderer_retire_mesh` and
  the `renderer_storage_*` writes and reserve return `err[Error]`.
- graphics: `PassDesc` is `{target: opt[*RenderTarget], view: PassView, clear:
  opt[Vec4], depth, cull: bool}`, with `PassView` a tag (`pixels`,
  `world: *Camera2D`, `scene: *Camera`) in place of `perspective`, `camera`,
  `camera2d` and `clear_color`. `pass_set_region` and `pass_set_user` return
  `err[Error]`, `pass_clear_user` clears the block, and `pass_set_shader`,
  `pass_set_material`, `pass_draw_sprite`, `pass_draw_sprite_uv`,
  `pass_draw_triangles` and `tile_sheet` take their shader, material or texture
  as `opt`.
- graphics: `renderer_mesh_begin` returns `res[MeshUpload, Error]` and
  `MeshUpload.ok` and `reason` are replaced by `live`.
- graphics: `PresentMode`, `BlendMode`, `DepthConvention`, `RenderFormat`,
  `ColorSpace`, `ImageUsage`, `TextureFilter`, `Projection`, `FitMode`,
  `FontRaster` (the pixel case carries its threshold, replacing
  `FontOptions.threshold`), `FontSizeMode`, `ChannelPath` and `Interp` are tags
  in place of integer constants, and `present_mode_valid` and
  `depth_convention_valid` are gone with the values they rejected.
- graphics: textures, meshes, models, fonts and render targets return
  `res[T, Error]`. `model_player` fails with `model.no_clip`, `model_joint` with
  `joint_name_empty`, `joint_ambiguous` or `no_joint`, and `model_delete`
  returns `err[allocator.Error]`. `mesh_data_max_joint` returns `opt[usize]`,
  `Skeleton.parents` holds `opt[usize]`, `Model.joint_names` holds `opt[str]`,
  and `AnimationPlayer.clip` is `opt[*Animation]`.
- graphics: `handle_none` and `handle_is_none` are gone, `assets_texture_get`
  returns `opt[*Texture]` and `assets_release` returns
  `res[bool, allocator.Error]`. `material_add_texture` returns
  `err[MaterialError]` and `material_texture` returns `opt[*Texture]`.
  `tilemap_at` returns `opt[u16]`, `tilemap_frame(sheet, tile)` returns
  `opt[Rect]` and `fit_unproject` returns `opt[Vec2]`.
- graphics: the lower layers follow the same rules: `NO_FAMILY`,
  `NO_MEMORY_TYPE`, `NO_SLOT`, `NO_STORAGE_SIZE` and `FORMAT_UNSUPPORTED` are
  gone, `pick_memory_type`, `attribute_format`, `vertex_attributes`,
  `descriptors_take`, `storage_size_for`, `image_raw_bytes` and
  `render_target_raw_bytes_at` return `opt`, `buffer_map` returns
  `res[ptr, Error]`, `transition_masks(old, new)` returns
  `opt[TransitionMasks]`, `stream_push` returns `opt[StreamSpan]`, and the
  `spirvread` lookups return `opt`.

### Fixed
- graphics: render passes store depth and declare attachment read and write
  access in their subpass dependencies, so a loading continuation after an
  offscreen excursion sees the depth drawn before it and an attachment reused
  across passes is synchronized.

## [0.23.0] - 2026-09-01

### Added
- graphics: `renderer_mesh_with_bounds` uploads runtime geometry with an
  `Aabb` the caller supplies, skipping the per-vertex `mesh_bounds_of` walk for
  a game that already knows the extent of the geometry it generated. The box is
  taken as given and is not validated against the vertices.
- graphics: `renderer_mesh_begin` reserves host-visible staging and hands back
  writable vertex and index pointers, and `renderer_mesh_end` submits the
  transfer with caller-supplied bounds. Geometry generated in place is written
  once instead of being assembled in a game's own array and copied again.
  `renderer_mesh_cancel` releases a reservation that will not be finished, and
  `renderer_mesh_reserved` reports how many are open. Each reservation owns its
  own staging, so several may be open at once, and an open one is charged
  against the pending upload budget until it is ended or cancelled.

### Changed
- graphics: `renderer_mesh` is now the begin, copy, end path with walked
  bounds, so runtime uploads have one implementation rather than two. Its
  signature, its errors, and the geometry it produces are unchanged.

## [0.22.0] - 2026-09-01

### Added
- graphics: `PipelineDesc` exposes constant, clamp, and slope-scaled raster
  depth bias so shadow caster passes can offset stored depth in fixed-function
  pipeline state.

## [0.21.0] - 2026-09-01

### Added
- graphics: `renderer_mesh` uploads runtime geometry to device-local buffers
  without idling the graphics queue. The renderer retains fenced staging
  resources until each transfer completes, while preserving queue-ordered
  visibility for draws submitted behind it.

## [0.19.0] - 2026-08-31

### Added
- graphics: `renderer_retire_mesh` transfers a mesh to the renderer for
  destruction after the owning frame fence is signalled. Streaming worlds can
  evict persistent chunk meshes without a device-wide idle wait on every
  eviction. `renderer_retired_meshes` reports the queued resource count.

## [0.18.0] - 2026-08-31

### Added
- window: `window_set_cursor_captured` captures or releases the pointer for
  relative first-person input, enables raw mouse motion where the platform
  supports it, and rebases cursor state so changing modes does not create a
  synthetic movement event. `window_cursor_captured` reports the active mode.

- graphics: `pass_draw_shaded_triangles` streams caller-owned, non-indexed 3D
  triangle vertices through a game shader without creating a persistent mesh.
  Dynamic draws use the regular material, transform, descriptor, culling, and
  draw-accounting paths, with a caller-supplied vertex format and local bounds.

- graphics: reversed infinite perspective cameras and depth-aware render passes.
  `camera_perspective_reversed_infinite` removes the far clipping plane while
  carrying a reversed depth convention through frustum extraction, pass clears,
  built-in and custom shader pipelines, and depth comparison. Existing cameras
  and passes retain forward depth by default.

## [0.17.0] - 2026-08-23

### Added
- graphics: a per-frame storage buffer, for data a shader needs more of than a
  uniform block holds. A draw's game-supplied block is one aligned region, so
  `USER_BYTES` is 256 bytes and sixteen vec4s, and a list does not fit that
  shape: a traced light is two vec4, which leaves six lights after a header
  where a scene has forty. `renderer_storage_write` fills one buffer per frame
  in flight and every draw in the frame reads it at binding 8, under std430,
  which is the point: copying a payload larger than a slot into each draw's slot
  would defeat the exercise. `renderer_storage_write_at` packs several arrays
  into it. The buffer grows to whatever a game writes and keeps what it grew to,
  retaining the buffer it replaced because draws already recorded name it, so
  growth is paid in the first frames and never again. Reserve at least what the
  shader declares with `renderer_storage_reserve`: the descriptor's range is the
  capacity, and a block larger than the range is invalid usage a driver may
  honour anyway. It grows no further than `STORAGE_MAX_BYTES`, which is the
  smallest `maxStorageBufferRange` any Vulkan implementation may report rather
  than a budget: the descriptor names the whole buffer, so a capacity past that
  is one a conforming device is entitled to reject.
  `renderer_storage_capacity`, `renderer_storage_used`,
  `renderer_storage_buffers` and `renderer_storage_refused` report what it costs
  and whether anything was lost. The distinction from `pass_set_user` is that a
  block is copied per draw and this is the frame's, so per-draw parameters stay
  in the block and the array the draws index into goes here.

- graphics: `renderer_refused` counts uniform blocks `pass_set_user` turned away
  for being larger than `USER_BYTES`. A caller that ignored the answer used to
  get no sign at all, and the draws that followed read whatever their slot's
  user region last held.

- graphics: a game chooses how finished frames reach the display.
  `PRESENT_VSYNC` waits for the display, `PRESENT_MAILBOX` renders uncapped
  without tearing, and `PRESENT_IMMEDIATE` renders uncapped and tears, which is
  the mode to profile under: under vsync every frame reads as the display
  interval no matter what it cost. `renderer_init_with_present` selects one at
  start-up and `renderer_set_present_mode` changes it with the game running,
  rebuilding the swapchain rather than requiring the renderer to be torn down
  and every resource reloaded. Vsync is the only mode Vulkan requires an
  implementation to support, so anything else is a request:
  `renderer_present_mode_supported` asks in advance,
  `renderer_present_mode` reports the mode actually in use, and
  `renderer_present_mode_requested` reports the one asked for, which is the one
  a settings screen saves. `renderer_init` is unchanged and presents with vsync.

- graphics: `renderer_wait_idle` blocks until the GPU has finished everything
  the renderer has submitted. A full pipeline stall, for tooling that
  coordinates several readbacks without paying the drain in each one, or that
  measures GPU work which would otherwise still be in flight.

- graphics: the renderer comes up on macOS. Apple ships no Vulkan driver, so a
  macOS build runs against MoltenVK, and the loader refuses to hand an instance
  a translation layer unless the application says it can cope with one: the
  instance now enables `VK_KHR_portability_enumeration` and sets the matching
  enumeration flag, and the device enables `VK_KHR_portability_subset`, which
  the spec requires of any device advertising it. All of it is compiled in on
  Darwin only and no other platform changes. Older Intel machines also need
  `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS=0` in the environment, which the
  README explains.

### Fixed
- graphics: a draw refused because its uniforms could not be uploaded is counted
  in `renderer_dropped` instead of returning in silence. Refusing to record a
  draw whose parameters could not be written is correct; saying nothing about it
  is not. A full-screen stage that does not run leaves everything downstream
  reading whatever its target already held, nothing is logged, and no validation
  layer fires, so from outside it is indistinguishable from the shading being
  wrong. It cost a day in a consumer before the block size was the suspect. The
  slot writes on both the mesh and the batched paths, the palette upload, and
  two descriptor calls whose answers were discarded outright all count now; the
  discarded ones could leave a set bound with descriptors nothing had written.

- graphics: a descriptor block, palette ring or vertex arena block whose
  creation failed part way is destroyed rather than abandoned. The counter a
  teardown iterates is only advanced once a block is whole, so a block that
  failed after its pool or its buffer existed left a handle nothing would ever
  destroy. Only reachable when the device runs out of memory, which is the
  moment least able to afford leaking what it just failed to fill.

- graphics: `render_target_read` and `render_target_read_raw_at` wait for the
  device before copying, so a target read while the game is running returns a
  complete image instead of one the GPU was part way through writing.
  Previously the copy was submitted alongside the frames still in flight and
  ordered against nothing, and consecutive reads of an unchanging target could
  differ. A read reports the last frame that was submitted, so one taken between
  `renderer_begin_frame` and `renderer_end_frame` does not include the open
  frame's draws.

- graphics: a batched 2D run pushed without a texture of its own takes its atlas
  from the material bound with `pass_set_material` again, instead of the
  renderer's white texel. 0.12.0 gave a run's own texture binding 1
  unconditionally, and a run pushed with `nil` has no such texture: what it got
  bound was the white texel it had already been defaulted to, so every sampler
  read 1.0. Not a blank picture, a saturated one, which is why it survived a
  look at the screen. `examples/lighting` wrote a white G-buffer and ten of its
  pixel checks came back reading 255 or 0. A run that does carry a texture still
  owns binding 1, so a material naming a different sheet still cannot redirect
  uvs that were normalised against the run's own.

- graphics: a pass rendering to the window clears to the colour it was given.
  `PassDesc.clear` and `clear_color` were read on the offscreen path only: a
  window pass took the colour, dropped it, and left standing the black the
  frame had cleared to on load, with nothing at the call site to say the
  request had gone nowhere. A game asking for a background colour had been
  getting black for as long as it had asked, and it took a bug report from
  outside the project to notice. The frame's render pass has been recording
  since `renderer_begin_frame`, so the load-time clear is spent before any pass
  opens and the window clear is a `vkCmdClearAttachments` recorded into the
  open pass instead. That is not free the way a clear on load is, and it erases
  what earlier passes in the same frame drew, which is what asking a pass to
  clear means: `pass_overlay` and `pass_world` still declare no clear, so an
  overlay does not wipe the scene under it. Depth is cleared with the colour,
  as it already is for an offscreen target.

## [0.16.0] - 2026-08-10

### Added
- graphics: `font_from_bytes_oversampled` and `font_load_oversampled` rasterize
  extra glyph coverage while preserving logical text measurement and layout.

### Fixed
- graphics: Font atlas cells have transparent-white gutters, allowing linear
  filtering to scale glyph coverage without bleeding neighbouring glyphs or
  introducing dark fringes.

## [0.15.2] - 2026-08-10

### Fixed
- input: Cursor positions, movement deltas and `MOUSE_MOVE` payloads use
  framebuffer pixels, matching `Window.width`, `Window.height`, renderer
  viewports and 2D projections on scaled displays. Resizing or changing content
  scale rebases the absolute position without reporting synthetic motion.

## [0.15.1] - 2026-08-10

### Fixed
- window: Escape is delivered as ordinary application input instead of setting
  the platform close flag unconditionally. Window-manager close requests still
  stop the run loop, and applications choose whether Escape pauses, navigates,
  or calls `context_stop`.

## [0.15.0] - 2026-08-10

### Added
- audio: `sound_from_bytes` decodes and conforms a borrowed WAV byte stream
  into an owned `Sound`, allowing compile-time embedded clips without a
  filesystem round trip.
- graphics: `font_from_bytes` rasterizes a borrowed TrueType byte stream into
  an owned glyph atlas, allowing compile-time embedded fonts. The existing
  path loaders remain wrappers with unchanged behaviour.

## [0.14.1] - 2026-08-10

### Fixed
- documentation: declaration annotations now describe only fields owned by
  their record, restoring warning-free Mach 4.18.3 builds for Boom and its
  consumers.

## [0.14.0] - 2026-08-09

### Added
- graphics: opaque, source-alpha, and additive blend modes for game shaders.
  Additive passes sum overlapping HDR contributions without using source alpha
  as a colour factor.
- graphics: `texture_load_as` and `texture_from_bytes_as`, explicit-colour-space
  forms of the decoded image loaders. Use `COLOR_LINEAR` for normal, roughness,
  metallic, occlusion and mask maps so sampling reads their RGBA8 bytes through
  a linear UNORM image instead of applying an sRGB transfer function. The
  existing loaders remain sRGB wrappers and keep their previous behaviour.

### Changed
- graphics: `PipelineDesc.blend` is now a `BlendMode`. Migrate `false` to
  `BLEND_OPAQUE` and `true` to `BLEND_SOURCE_ALPHA`; use `BLEND_ADDITIVE` when
  both source and destination colour and alpha channels should be summed.

## [0.13.0] - 2026-08-09

### Added
- graphics: explicit per-attachment render formats, including linear RGBA8 and
  floating-point RGBA16. Mixed-format MRT targets let deferred renderers keep
  colour, data and HDR emission in representations suited to each channel.
- graphics: nearest or linear filtering per material texture binding. Existing
  bindings remain nearest by default.
- graphics: format-aware raw target readback and byte-size queries. The legacy
  RGBA8 readback refuses wider formats instead of underallocating its staging
  buffer.

### Changed
- graphics: built-in and game shader pipelines are cached by render-pass
  compatibility rather than a window pass or raw handle. Equivalent ping-pong
  targets share a pipeline; targets with different attachment formats cannot
  reuse an invalid one.

## [0.12.0] - 2026-08-09

### Fixed
- graphics: **a batched run's own texture owns binding 1.** `pass_set_material`
  documented that the sprite's texture stays the first binding and then let
  `fill_views_mat` overwrite it with the material's first. A batched run's UVs
  are normalised against the texture its sprites were pushed with, so a material
  naming a different sheet made every vertex sample the right coordinates in the
  wrong atlas: plausible-looking garbage rather than an error. The material
  supplies the companion channels at 5, 6 and 7; it does not replace the sheet
  the geometry was built for.
- graphics: **the game's uniform block reaches a batched 2D run.**
  `pass_set_user` had no effect on the batch path, so a game shader driving the
  batcher read an undefined block at binding 4. In `examples/lighting` the
  composite went black while the lamp, the bloom and the deferred light target
  stayed correct, which is the shape of bug that survives a look at the screen.

## [0.11.0] - 2026-08-09

### Added
- graphics: **`pass_set_shader` and `pass_set_material` on a 2D pass.** A batched
  sprite run was locked to the built-in UI program and to a single texture, which
  kept the entire 2D path out of a deferred geometry pass: that program declares
  one colour output, and the run carried one texture, so it could neither write
  four attachments nor read a material's four sheets.

  A deferred game had to fall back to `pass_draw_shaded`, one draw and one
  descriptor slot per sprite. A screenful of floor at 32 units a cell is around
  510 of them, so the whole floor cost a frame's slots and the raised layer had
  nothing left.

  Setting either flushes the open run, so a run never spans two programs or two
  materials. The multi-attachment refusal in `batch_flush` now applies only when
  no shader is set, because a game's shader declares its own outputs.

## [0.10.0] - 2026-08-09

### Fixed
- graphics: **uniform slots grow instead of running out at 512.** A draw that
  changes texture or uniforms takes a slot, and slots were a hard 512 per frame.
  Past that, draws were dropped.

  It is not a hypothetical limit. A painter's-ordered layer sorted by depth
  interleaves textures by construction, so every item is a texture change, every
  texture change is a flush, and every flush is a slot. A consumer's arena
  reached **1757 items in a frame** and everything past 512 silently did not
  appear. `renderer_dropped` counted it, which is the only reason it was found
  at all — three separate pixel checks read green while most of the layer was
  missing.

  Slots now grow a **block** at a time, up to 8192. A block cannot be resized:
  draws already recorded this frame hold its descriptor sets and point into its
  ring, so enlarging one would move memory under them. Adding a block leaves
  every recorded draw alone. That is the same shape the palette rings already
  used.

  Growth happens inside a frame, which is the only time it can — the frame that
  needs the slots is the frame that discovers it needs them. Exhaustion is still
  reportable when the block ceiling is reached or a block cannot be allocated,
  and still counts a dropped draw rather than wrapping onto a live one.

  A one-slot-per-pass fix was considered and is wrong: every flush in a pass does
  write identical uniforms, but the texture lives in the same descriptor set, and
  rewriting that set would change what already-recorded draws sample.

## [0.9.0] - 2026-08-09

### Fixed
- graphics: **a draw binds a material's four textures, not only its first.**
  Closes #71. `set_layout_full` declared one combined image sampler; a `Material`
  has always held `MAX_TEXTURES` of them and `material_texture` returned
  `textures[0]`. A deferred pipeline needs albedo, normal, material and emissive
  reachable from one fragment stage, and a composite needs albedo, light and
  emissive at once, so one sampler was not a tight fit for that work, it was a
  wall.

  Bindings 5, 6 and 7 now carry a material's second, third and fourth textures.
  Index 0 stays at binding 1 so every shader boom already ships is unchanged.

  **The old limit did not announce itself.** A shader declaring a sampler at a
  binding the layout called a uniform buffer built a pipeline the driver returned
  success for, was not dropped, and read the uniform's bytes as an image. Only
  the validation layers said anything.

  Unfilled slots are written with the renderer's white texel rather than left
  alone, so a shader sampling a texture the material never set reads a known
  value instead of whatever the previous draw left in that descriptor set.

  Proven in `examples/lighting --probe-two-samplers`, which was written to
  demonstrate the failure and now demonstrates the fix: two distinct G-buffer
  attachments bound to one material, added by the stage, read back as
  **lamp 255, floor 93** — the emissive attachment's own values — with **zero
  validation errors**. Sabotaged by filling only slot 0: both texels saturate to
  255 as the second sampler falls back to white, and both checks go red.

- graphics: the descriptor pool was sized at two uniform buffers per set and the
  full layout has declared three since the game's own block was added at binding
  4. A pool is sized by what a set's *layout* declares, not by what a draw
  writes. Every driver this has run on allocated the sets anyway; a stricter one
  would have failed with an out-of-pool-memory error naming the pool rather than
  the layout that caused it.

## [0.8.0] - 2026-08-09

### Added
- engine: **`Config.frame_dt`, a pinned frame delta.** The loop feeds the
  wall-clock delta into the fixed-step accumulator, so the number of ticks a run
  executes depends on how busy the machine was. That is correct for a game and
  wrong for a measurement: a run that draws a fixed number of frames still
  simulates a variable number of steps, so anything read back afterwards moves
  between two runs of the same binary.

  Measured in a consumer rather than argued: onslaughter reads its scene target
  back after `--frames 240`, and coverage moved between 357109 and 361863 pixels
  across runs of the same binary with no rebuild between them. About one percent,
  and a band wide enough to hide a real regression inside it.

  Set `frame_dt` and a run becomes a function of its inputs alone. Eight runs of
  that same probe are now byte identical. Zero, the default, is the wall clock and
  the previous behaviour exactly, so no existing caller changes and nothing about
  a shipped game is affected.
- clock: `clock_advance(c, dt)`, which advances by exactly `dt` instead of
  reading the wall clock. Every derived field stays consistent with a clock that
  had genuinely advanced, so `elapsed` and `fps` remain sensible under a pinned
  clock rather than freezing or reading zero.

## [0.7.0] - 2026-08-09

### Added
- graphics: **a tilemap draw path.** `pass_draw_tilemap` turns the visible
  rectangle into a column and row span and walks only those cells, rather than
  testing every cell in the grid. A 128x128 field with a playing camera visits
  480 cells instead of 16384. It appends into the existing 2D batch, so a field
  shares a texture bind and a draw with the sprite work around it, and it appends
  once per chunk rather than once per tile.

  Measured headlessly against the per-cell loop a game writes today, same quad
  count from both paths: **12.9x** at a playing camera, 1.5x zoomed out four
  times, and 1.05x with the whole field on screen. The last figure is the one
  worth reading: where there is nothing to cull this costs nothing rather than
  regressing.

- graphics: `boom.graphics.tilemap`, holding the parts that need no device, so
  the span arithmetic and the chunked expansion are testable without a GPU
  rather than only reachable through a draw.

- examples/tilemap-bench: the benchmark behind those numbers, runnable without a
  GPU, reporting cells visited and quads emitted alongside the timings. A
  tilemap that were fast because it drew less would not be a result.

### Notes
- Tile index 0 is the hole, matching `boom.graphics.assets` where slot zero is
  the handle no resource ever has. An index past the sheet's frame array draws
  nothing for that cell, so a map that does not match its sheet renders holes
  rather than sampling past the array.
- Culled cells are not counted in `renderer_culled`. Counting them would mean
  walking the whole grid to produce the number, which is the work this exists to
  avoid, and the doc comment says so.

## [0.6.1] - 2026-08-09

### Fixed
- graphics: **`PassDesc.clear` was ignored for offscreen targets.** A
  `RenderTarget` owned exactly one render pass, built to clear, and `pass_begin`
  began it regardless of what the caller asked for. Every pass touching a target
  wiped it, and a game setting `clear = 0` got no error and no effect. Targets
  now carry a loading pass alongside the clearing one and `pass_begin` selects
  on `d.clear`.

  This made anything that accumulates across frames impossible to express. A
  decal layer stamped one quad at a time could only be built by redrawing every
  previous mark, which is the growing cost such a layer exists to avoid.

  The two passes are render pass compatible, so one set of pipelines still works
  in both: load and store operations and attachment layouts are exactly the
  members compatibility exempts, and they are the only members these differ in.

### Added
- graphics: `pass_loading_mrt`, the multiple-attachment form of `pass_loading`,
  with the entry layout named rather than fixed. A target enters in
  `SHADER_READ_ONLY_OPTIMAL`, where its own pass leaves it, while the window's
  resume pass enters in `COLOR_ATTACHMENT_OPTIMAL`. Naming the wrong one still
  creates the pass and preserves nothing.
- examples/shader: a readback probe that draws into a target, opens a second
  pass with `clear = 0`, and reports through the exit code whether the pixels
  survived. This class of bug is invisible to every test without a GPU, which is
  why it lasted this long.

## [0.6.0] - 2026-08-09

### Added
- graphics: **multiple render targets.** `render_target_mrt` creates a target
  with up to four colour attachments, which is what a deferred pipeline needs:
  albedo, normal, material and emissive written by one geometry pass instead of
  four passes resubmitting the same geometry. Four is Vulkan's guaranteed
  minimum for `maxColorAttachments`, so a target built to this limit works
  everywhere without querying a device.
- graphics: `render_target_texture_at` and `render_target_count`. An index past
  the count returns the first attachment rather than addressing past the
  record, so a caller that miscounts samples the wrong picture instead of
  reading memory that is not a Texture.
- graphics: `pass_clearing_mrt`. An attachment count of zero or above the limit
  is clamped, because both are caller errors that Vulkan would otherwise turn
  into a pass that does not exist.

### Changed
- graphics: `pipeline_init` takes the colour attachment count of the pass it is
  built against. A pipeline's blend state needs one entry per attachment or it
  is invalid in that pass, and the count cannot be recovered from a
  `vk.RenderPass` handle, so it travels beside it. `shader_pipeline` likewise.
- graphics: the built-in programs are **refused** in a multi-attachment pass and
  the draw is counted, because they declare one colour output and their
  pipelines are built for one attachment. A deferred geometry pass belongs to a
  game's own `Shader`. Submitting an incompatible pipeline instead would be a
  device loss rather than a reported drop.

## [0.5.0] - 2026-08-09

### Added
- input: **gamepads.** Up to 16 pads, with the keyboard's edge semantics: a
  press belongs to exactly one tick whether the frame ticked three times or
  none. Sticks use a radial deadzone with the magnitude rescaled from the
  deadzone edge, so a diagonal push is not faster than a straight one and a rig
  can still walk slowly. Triggers are exposed both as an axis and as a
  synthetic button with separate down and up thresholds, because a single
  threshold turns a trigger resting on it into a continuous fire. A pad that
  disconnects releases what it was holding rather than latching it.
- gamepad: the platform boundary, mapping GLFW to the state above, and
  `gamepad_add_mappings` so a pad newer than the bundled SDL database can be
  taught without a GLFW upgrade. Unmapped joysticks are reported absent rather
  than exposed with an uninterpretable button order.
- audio: per-voice **pan**, with a constant-power law so a source crossing the
  centre does not dip, **pitch** via the clip's playback rate, and gain, pan and
  rate all settable while a voice plays.
- audio: **voice classes and budgets.** `audio_set_class_limit` caps how many
  voices a category may hold, which is what keeps a weapon audible when the
  screen is full of impacts. A class at its budget refuses the new sound rather
  than stealing a playing slot, because only the audio thread may free one and
  a steal would cost the table its lock-free invariant for no audible gain.
- audio: `audio_play_ex`, taking pan, rate and class. `audio_play` is unchanged
  and plays centred at natural pitch in the default class.

### Changed
- deps: mach-audio 0.4.1, for the playback rate and per-channel mixing this
  builds on.

## [0.4.1] - 2026-08-09

### Fixed
- graphics: `texture_load` and `texture_from_bytes` now decode PNG. mach-image
  0.3.0 shipped a PNG decoder and boom's dispatch never called it, so loading a
  `.png` failed with "unsupported image format" while the decoder sat in the
  dependency. PNG is what art tools export, which made the gap a conversion step
  in every consumer.
- deps: refreshed `mach.lock`, which still pinned mach-image 0.2.0 despite
  tracking `branch/main`. A `branch/*` ref is resolved at update time, not at
  build time, so a pin that reads as current can still build against an old
  commit.

## [0.4.0] - 2026-08-09

### Added
- shaders: `examples/shader` compiles a vertex and fragment stage of its own and draws with them, which is the shape a game copies: boom does not compile shaders and does not need to. Its fragment stage shades entirely from the block `pass_set_user` delivers at binding 4, so the second cube is evidence the descriptor arrives rather than a demonstration that the call does not crash. Confirmed in the emitted SPIR-V, which needs no GPU: it declares set 0 bindings 1 and 4 and nothing else, from a module boom never saw.

- graphics: **a game can draw with its own shaders.** `boom.graphics.shader` takes a pair of SPIR-V modules and gives back a `Shader`; `pass_draw_shaded` and `pass_draw_shaded_skinned` draw with it. This is the supported way to do lighting: boom ships one lit program as a default and does not intend to grow a lighting system, because how a surface responds to light is the game's decision and an engine that decided it would be wrong for the next game.

  A `Shader` owns its pipelines rather than exposing them, so a game never names a `Pipeline`, a `RenderPass` or a descriptor set, and never imports `vk`. A Vulkan pipeline bakes the stages together with the vertex layout and the render pass it is used in, so one pair of shaders needs a different pipeline for every mesh layout and every target it is drawn into; those are built underneath the `Shader` on first use, keyed by the pass and the layout each draw actually needs. `shader_pipelines` reports how many, which is the cheapest signal that something is generating render targets or vertex layouts per frame. Exhausting the cache drops the draw and counts it rather than evicting a pipeline a command buffer may still be executing.

  Before this, the documented path was "build a `Pipeline` against a pass", which was not callable: there was no way to get a pass handle, `set_layout_full` was not exported, and no draw call took a pipeline. The claim had no executing coverage, which is where every defect found in this engine so far has been.

- graphics: `pass_set_user`, a game-owned uniform block delivered at binding 4. Without it a custom shader can only shade with constants baked in at compile time, which does not cover the case it exists for. The block is copied per draw, so a game may change the struct between draws and each draw keeps what it was submitted with. A uniform slot grew from 512 to 768 bytes to hold it, since a 256-byte alignment leaves only two usable offsets in 512; that is 384 KB of uniform ring across both frames, up from 256 KB.

- examples/shader: two cubes side by side, one through the built-in program and one through the game's own `Shader`.

- graphics: frustum culling. A pass resolves what it can see when it opens and skips draws whose bounds fall outside it. On by default, since a draw that cannot be seen is not worth submitting and a game should not have to remember to ask; `PassDesc.cull = 0` turns it off for a pass whose output is not what the camera sees, such as a shadow map, or for a game culling upstream. `renderer_culled` reports the count.

  `Mesh` gains a local-space `bounds`, computed once at upload from the POSITION attribute, since that is the only moment the vertices are on the CPU. Skinned meshes are bounded by their pose rather than their rest position, by transforming the rest box through each joint matrix and unioning: a character who reaches or is flung leaves the box it was authored in, and culling against that box pops it out of view while it is plainly still on screen. The joint matrices are already built for the palette upload, so this reuses them.

  2D sprites are culled against the camera's visible rectangle before expansion rather than after, because the cost avoided is the six vertices in the frame's arena, not the draw: a large world is mostly off screen and expanding all of it fills the arena with geometry nothing can see.

- math: `boom.math.aabb` and `boom.math.frustum`. Planes are extracted from the view-projection by the Gribb-Hartmann identity rather than rebuilt from camera parameters, so there is one description of what is visible and it is the same one the GPU clips against; a projection the extraction does not understand cannot exist. The box test is conservative: it rejects only a box wholly outside a plane, so it can keep something invisible but never removes something visible.
- graphics: `rect_overlaps`.

- graphics: `camera2d_height`, a camera that holds a fixed world height and lets the horizontal extent follow the viewport's aspect. A wider window then shows more world rather than the same world magnified, and every window shows the same distance vertically, which is what keeps a game fair across differently shaped monitors. All of the camera's conversions route through one `camera2d_scale`, so the projection, both point conversions and the visible rectangle cannot disagree about it.
- graphics: `boom.graphics.fit`, which computes where a fixed-size image belongs inside a window: stretch, contain, cover and whole-number scaling, plus `fit_scale` and `fit_unproject`. The engine does not pick a policy, because rendering at a fixed low resolution, laying out to the window, and letterboxing are all legitimate and different choices. It provides the arithmetic, because every game that scales needs it and the aspect-correct cases are easy to get subtly wrong in a way nothing reports until a window is an unusual shape.
- graphics: `renderer_width` and `renderer_height`. The swapchain adopts the surface's extent when it rebuilds, so it can differ from the window's reported size for the frame in which a resize is applied, and anything placed in framebuffer pixels has to use the renderer's.
- graphics: `material_texture_named`. The built-in programs sample one albedo texture, but a glTF material routinely carries normal, metallic-roughness and emissive maps too, and a game supplying its own pipeline needs them. The extra slots are storage for the game's use rather than a promise the built-in shader reads them, which the documentation now says outright.

- graphics: `Camera2D` and `pass_world`, so a 2D pass can pan, zoom and roll. See below for why a hand-rolled camera fails quietly.
- graphics: `camera2d_screen_to_world`, `camera2d_world_to_screen` and `camera2d_visible`. A pointer arrives in target pixels and a game has to answer world questions with it, so without these every game inverts the camera by hand; `camera2d_visible` is what bounds a tile field or a cull to what is actually on screen rather than to the target size, which is only the visible area at zoom 1.
- graphics: `camera_orthographic`, a 3D camera without foreshortening. Isometric and 2.5D views are not expressible by a perspective camera at any field of view, and `camera_perspective` was the only constructor.
- graphics: `camera_ray`, the ray through a viewport pixel, for picking and aiming. Built from the camera basis rather than by inverting the view-projection, so it needs no general 4x4 inverse and cannot go singular. Perspective and orthographic differ in the way they should: one fans out from a fixed origin, the other keeps one direction from a moving origin.
- math: `boom.math.ray`, with `Ray`, `ray_at` and `ray_plane_y`. A camera ray against a plane at constant height is what clicking on the ground, placing a building and aiming at a floor all reduce to. It reports whether it hit rather than returning a sentinel, so a click on the sky is distinguishable from a click at the origin.
- math: `mat4_project_point`, which divides through by w.

- graphics: `renderer_draws` reports the draw calls recorded in the most recent frame, which after batching is the number worth watching: a count that tracks the sprite count means something is breaking the run. `renderer_stream_blocks` and `renderer_stream_reserved` report the arena's growth and what it costs in host-visible memory.

- graphics: `pass_draw_triangles`, for a stream of already-placed, per-vertex-coloured triangles. A sprite is one rectangle placed by a model matrix, which is the wrong shape for an immediate-mode UI, a particle system or a debug overlay: those produce thousands of triangles that are already in the right place, each with its own colour, rebuilt every frame, and they belong in one draw. Geometry goes through a new per-frame vertex arena (`boom.graphics.stream`), one per frame in flight, because writing this frame's list into memory the GPU is still reading for the last one is a race whose symptom is a UI that flickers under load and looks correct when you stop to inspect it.
- graphics: `vertex_format_ui`, the layout that path takes: position in pixels, uv, then rgba, eight f32 at a 32-byte stride. **This is blit's `Vert` exactly**, so a blit draw list uploads with no repacking, and a test asserts the two agree rather than leaving it to luck.
- shaders: `ui_vert.mach` and `ui_frag.mach`. One shader draws both solid and textured geometry, which is what lets a whole UI reach the GPU in one draw: a solid quad samples a reserved white texel so `colour * texel` is the flat colour, and a glyph samples its cell. No tint uniform, because a tint is per draw and this is one draw for a whole list.
- graphics: `renderer_stream_dropped`, counting draws the vertex arena refused. Separate from `renderer_dropped`, which counts uniform slots: they run out for different reasons and the fix differs.


- examples: `audio`, a runnable smoke test for the sound path. It generates a mono 44.1 kHz clip and a stereo 48 kHz one, writes them to disk, loads them back through `res://`, and checks that each plays to its end and returns its voice, that two overlap, and that a looping voice can be taken back. `boom.audio` had a full API and no executing coverage at all, which is how a mono clip being silent forever went unnoticed.

### Changed
- shaders: follow mach 4.18.0. The SPIR-V types moved out of the compiler and into the target (mach#2888), so `sampler2d` and a hand-declared `#[spirv_op]` sampling instruction are gone; the fragment stages take `tex.Sampler2D` and `tex.sample_2d` from `shader.texture`, and mach-shader moves from `tag/0.1.0` to `branch/main`. `lit_frag`, `mesh_vert`, `ui_vert` and `ui_frag` are byte-identical across the change; only `skinned_vert` differs, and it is 988 bytes smaller.
- graphics: 2D draws are batched. A sprite used to be a draw of its own holding a uniform slot for its model matrix, tint and source rectangle. The slot ring is a fixed per-frame reservation shared by every draw in the frame, so a few hundred sprites exhausted it, and because draws are refused in submission order the ones lost were whichever came last. In a game that renders its world to an offscreen target and composites it afterwards, the last draws are the composite and the UI, so **a screenful of sprites did not lose some sprites, it lost the picture** and the drop counters that would have explained it were part of the UI that vanished. Measured in the onslaughter testbed: 600 drones submitted 687 draws against 512 slots, refused 175, and rendered a black window.

  A sprite is now expanded to six vertices in the frame's vertex arena and a run of sprites sharing a texture is drawn as one call holding one slot, which is the path `pass_draw_triangles` already used for immediate-mode geometry. This collapses the sprite path into that one rather than adding a third: sprites, text and UI share a buffer, a shader and a pipeline, and geometry from the same atlas coalesces across them. A run breaks on a texture change so submission order is never altered. The same testbed now draws 16000 drones in 6 draw calls with nothing refused, against the 16087 the old path would have submitted: one per sheet, one where the drone run crosses an arena block boundary, plus the composite and the UI.

- graphics: The vertex arena grows. It was a single fixed 1 MiB reservation per frame in flight, which after batching became the next hard ceiling at roughly 5400 sprites with the same failure mode. It is now a chain of blocks that doubles up to a 32 MiB step, so a frame that needs more room gets another block. Blocks are retained rather than freed, since a frame that needed the room will need it again and releasing memory the GPU may still be reading is the race the arena exists to prevent, so growth is paid once in the first frames. `renderer_stream_blocks` and `renderer_stream_reserved` report what it has grown to.

### Removed
- graphics: the sprite program. 2D batching made it unreachable a release ago: a sprite has not been a draw of its own since, it is expanded into the frame's vertex arena and drawn through the immediate-mode program with everything else. The pipeline was still built and warmed at `renderer_init` and its unit quad still uploaded, for nothing. Gone with it: `PROGRAM_SPRITE`, `sprite_vert` and `sprite_frag` and their SPIR-V, `SpriteUniforms`, `src_uv_unit`, `vertex_format_sprite`, `SpriteResources`, and `set_layout_sprite`.

### Fixed
- graphics: boom requests **no optional device features at all**, where 0.3.1 required `shaderInt64` and `vertexPipelineStoresAndAtomics` and refused any device without them. Neither was asked for by a shader: the skinned stage's palette indices lowered to 64-bit locals and declared Int64 (mach#2878), and a storage buffer that is only read was not decorated `NonWritable`, so a driver had to assume the vertex stage might write it (mach#2879). Both are fixed in mach 4.18.0. Verified in the emitted module rather than from the release notes: `skinned_vert` declares `OpCapability Shader` alone and carries `OpDecorate NonWritable`, and `tools/check-uniform-layout.py` now fails on any capability past `Shader`.
- build: the shader build step copied `shaders/out/obj/shaders/*.spv` into `res/spv`. A glob takes whatever is in the directory, including the output of a shader that has since been deleted, so a removed module could be embedded again by the next build. The modules are named now.
- graphics: **a window resize was not applied at all** unless the driver happened to report the swapchain out of date. Measured on lavapipe under Wayland: a window taken from 1280x720 to 640x640 left the renderer at 1280x720 for as long as it ran, stretched, with no validation error anywhere. The renderer now compares the framebuffer size at the top of each frame and rebuilds when it differs, because the swapchain has to match the surface or presentation is undefined, so it is not a policy a game is entitled to decide differently, and anything a game must remember to call every frame is something it will one day forget. `renderer_resize` is now idempotent, so the per-frame check costs nothing when the size is unchanged.
- graphics: the joint palette ring was a flat 32 entries, so **the thirty-third skinned draw in a frame was refused**. Refusal is in submission order, so a crowd lost whichever characters were submitted last, silently: the same failure the sprite path had. The ring now grows in blocks of 32 up to 512 and retains them, so a game with a handful of characters pays for 32 forever and a game with a crowd pays for the crowd once.

- math: `cos64` was `sin64(x + pi/2)`, which is exact in arithmetic and wrong in practice: shifting by a quarter turn lands every small angle on the far end of sine's reduced range, exactly where the truncated series is least accurate. **`cos(0)` returned 1.0000035, greater than one.** A rotation matrix built from it is not orthonormal and feeding it to `acos` is outside the domain. Cosine now evaluates its own series, so the common case of a small angle sits where the series is exact and `cos(0)` is exactly 1. Worst-case error over sixteen pi improves from 3.5e-6 to 4.6e-7.

  Sine gained a fifth term at the same time. Its worst case was the same 3.5e-6, about thirty ulp in f32, so it was visible through the f32 wrappers everything else calls; it is now 5.6e-8, below what f32 can represent. Found because a camera test that should have been exact was not.

- math: `mat4_transform_point` silently returned unclipped coordinates when handed a projection, because it applies no perspective divide. That is correct for a model or view matrix and wrong by a factor of w for a projection, and the error approaches zero near the view axis, so it looks right exactly where it is checked first. The contract is now documented and `mat4_project_point` does the divide. Two call sites had already hand-rolled it.

- build: The compiled SPIR-V is committed under `res/spv/` instead of being gitignored. **boom could not be consumed as a git dependency at all**: the modules are `#[embed]`ed, an embed is not an edge in the build graph, so nothing ran the `build-shaders` step on a consumer's behalf and every `#[embed]` failed with "no such file or directory" (mach#2887). Every example resolves boom by path into a tree that had already been built locally, so all three passed CI for weeks while the library was unbuildable downstream. The first consumer that pulled it over git found it immediately.

  CI asserts the committed modules match a fresh build, which is the cost of committing a generated file and the reason the check had to exist.
- graphics: `texture_load`, `mesh_load` and `model_load` resolve their path through `boom.vfs`. They took a raw filesystem path while `sound_load` and `font_load` resolved `res://`, so the same spelling loaded a sound and failed for a texture with nothing but "no such file or directory" to go on. A path with no scheme is still passed through unchanged.


- vfs: `vfs_register` refuses `res` and `user` rather than accepting them and doing nothing. `vfs_resolve` answers those two from `res_root` and `user_root` before it consults the table, so an entry under either name could never be used, and returning true told the caller it had redirected `res://` when every asset would still load from the old root. Assign `res_root` or `user_root`; both are public.


- audio: A decoded clip is conformed to the device's format at load. mach-audio's `pull` emits silence and does not advance its cursor when a stream's channel count differs from the device's, and it does not look at sample rate at all. So **a mono clip against a stereo device was silent forever and its voice was never reclaimed**, and a 44.1 kHz clip on a 48 kHz device played sharp. Both are the common case: sound effects are usually mono and usually 44.1.

  Neither is a bug below this layer. `pull` is a primitive that says what it does; boom is what opens a device at a chosen format and then accepts arbitrary files against it. The conversion happens at load rather than in the render callback, which must not allocate, so it costs one pass per clip and nothing per frame. Linear interpolation for rate; a mono source fans out, and a source with more channels than the device is averaged rather than truncated to its first.

## [0.3.1] - 2026-08-08

### Fixed
- graphics: The device was created with `pEnabledFeatures = nil`, so the two optional features the skinned vertex stage requires were never enabled and **every skinned draw was invalid usage on every device**. It drew correctly and reported nothing. `vk_init` now checks for `shaderInt64` and `vertexPipelineStoresAndAtomics`, requests them by name, and refuses to start with a message naming the missing one rather than proceeding.

  Neither requirement comes from anything the shaders ask for. The palette index arithmetic is written in `u32` and lowers to 64-bit locals, declaring the `Int64` capability (mach#2878), and a storage buffer that is only ever read is not decorated `NonWritable`, so the driver must assume a vertex stage might write to it (mach#2879). Both requests can go once either is fixed.

### Added
- ci: `tools/check-uniform-layout.py` asserts which SPIR-V capabilities each module declares. A capability is a hardware requirement, and both of the above arrived from codegen without anyone choosing them; this is the check that catches the next one, and it needs no GPU.
- examples: The `vulkan` smoke test draws a skinned mesh and checks where it lands. Every vertex is weighted half to an identity joint and half to a translated one, so the cube must land at half the translation. A palette that never arrived, a wrong joint index and a wrong weight all draw a perfectly good cube in the wrong place, which is how the skinned path went unverified through a release.


## [0.3.0] - 2026-08-08

### Added
- graphics: `render_target_read` and `image_read`, which copy a rendered target back to host memory. Presenting a frame proves the calls succeeded and nothing about what was drawn, and this is the same operation a screenshot is.
- graphics: `render_target_bgra`, reporting the channel order a readback comes back in. It follows the surface format, which is the surface's choice, and a caller that guesses gets red and blue swapped with no diagnostic.
- graphics: `boom.graphics.pass`, the one render pass description every pass is built from. Render pass compatibility covers the subpass dependencies as well as the attachments, and a pipeline may only be used inside a compatible pass, so a pass that would be incompatible with the shared pipelines is no longer expressible.
- graphics: A pipeline cache (`boom.graphics.cache`), keyed by program and vertex layout. Vulkan bakes vertex input into a pipeline, and a glTF primitive decides its own layout, so pipelines are built on demand rather than once at startup.
- graphics: Skinned draws reach the GPU. `pass_draw_skinned` and `pass_draw_skinned_material` upload the pose's joint matrices into a per-frame storage buffer that `shaders/src/skinned_vert.mach` reads.
- graphics: `boom.graphics.device.Device`, the upload context every resource constructor now takes, since Vulkan has no implicit current context.
- graphics: A shared depth attachment helper (`boom.graphics.image.depth_attachment_init`), used by both the frame loop and offscreen targets.
- shaders: `skinned_vert.mach`, and texturing plus a base colour in `lit_frag.mach`.
- ci: The examples are built on every pull request. They resolve boom by path, so a change to the public API fails the build that made it rather than the next one.

### Changed
- graphics: The instance requests Vulkan 1.3, clamped by `vkEnumerateInstanceVersion` where that entry point exists. The SPIR-V version a driver accepts is fixed by the API version the instance declared, and 1.0 permits only SPIR-V 1.0 while mach emits 1.6, so every `vkCreateShaderModule` was invalid usage.
- graphics: The surface colour format is chosen once, in `vk_init`, and stored on `Vk`. The swapchain and any offscreen target must agree on it, because two render passes are compatible only when their attachment formats match and boom shares one set of pipelines between them.
- graphics: `image_init` takes a Vulkan format and an intended use rather than a colour space. A texture derives its format from what its bytes mean and a target derives it from the surface, and neither is expressible in terms of the other. An offscreen target's colour image now also carries `COLOR_ATTACHMENT_BIT` and `TRANSFER_SRC_BIT`.
- graphics: The transition to a presentable layout belongs to `frame_end` rather than to a render pass. A frame runs one pass, or three when the game renders into an offscreen target part way through, and no pass knows whether it is the last one.
- graphics: The render-finished semaphore is per swapchain image rather than per in-flight frame. It is waited on by the present of one specific image and is known to have retired only when that image is acquired again, and two frames against three images do not divide.
- graphics: Resource deletes wait for the device to go idle. A resource may still be referenced by a submitted command buffer; a deletion queue retired behind the frame fences is the eventual design, and a wait costs nothing where deletion happens today.
- graphics: **The renderer is Vulkan.** The OpenGL backend is gone, along with `boom.graphics.shader` and the `mach-gl` dependency. Shaders are Mach source under `shaders/`, compiled to SPIR-V at build time and embedded, so there is no runtime shader compilation and no shader source in a shipped binary.
- graphics: One `Renderer` per window, and it presents. A Vulkan frame is bracketed by an acquire and a present around one command buffer, so compositing several sources into a frame is done with passes and render targets rather than with several renderers.
- graphics: `renderer_begin_frame` reports through an out parameter whether a frame opened. A `false` is an out-of-date swapchain that was rebuilt, which every resize causes.
- graphics: Resources are created against the `Device` that `renderer_device` returns: `texture`, `texture_load`, `mesh`, `mesh_load`, `model_load`, `render_target`, and their deletes.
- graphics: `Material` no longer carries a shader; `material()` takes no arguments and `material_texture` replaces `material_bind`.
- graphics: The window's render pass has a depth attachment, so 3D drawn straight to the window depth-tests and its pipelines are compatible with an offscreen target's pass.
- graphics: A draw's slot is two 256-aligned sub-slots rather than two packed blocks. A uniform descriptor's buffer offset must satisfy `minUniformBufferOffsetAlignment`, which is up to 256, so a colour block packed at 144 bytes into the slot is accepted on hardware reporting 16 and rejected on hardware reporting 256.
- graphics: `descriptors_bind_slot` refuses a nil image view rather than leaving binding 1 unwritten. Every fragment stage boom ships samples, so the untextured case is the renderer's 1x1 white texture, not a skipped write.
- graphics: `mesh_load` conforms a glTF primitive to one of two canonical vertex layouts, standard or skinned, filling in attributes the asset omits. A shader input with no vertex attribute behind it is invalid rather than merely unused.
- math: `mat4_perspective` and `mat4_orthographic` target the Vulkan clip volume: depth in [0, 1] and Y increasing downward. Under the OpenGL forms the near half of every frustum was clipped away and everything rendered vertically mirrored. The Y flip does not change the winding the rasterizer sees, since Vulkan's framebuffer is already Y-down, so `frontFace` stays counter-clockwise.
- window: `window_open` creates a window with no client API; `window_open_vulkan` and `window_swap` are gone.
- examples: `cube` and `animation` are ported; `vulkan` is now a renderer-level smoke test rather than a parallel hand-built path. All three resolve boom by path.
- manifest: Re-touched root and example manifests (`mach.toml`) to RFC-exact totality per mach#1964/mach#1979.

- window: `window_open` records the framebuffer size in pixels rather than the requested size in screen coordinates, which differ on a scaled display. `window_refresh_size` re-reads it, and the engine loop calls it once per frame, so `ctx.window.width` is true after a resize instead of frozen at startup.
- graphics: `renderer_resize` adopts the extent the surface actually granted rather than the one requested. A surface reporting a concrete `currentExtent` overrides the request, so recording the request left the viewport and the 2D projection sized for a window that no longer existed.
- examples: `cube` and `animation` recompute their camera aspect each frame and skip drawing while minimized.

- graphics: `skeleton_pose` fills the joints past `count` with identity. A skinned draw uploads the whole `MAX_JOINTS` palette in one copy, so an out-of-range joint index would otherwise transform a vertex by uninitialized floats.

- graphics: **Colours look different.** The swapchain is an sRGB format, which encodes on write, but textures were UNORM, so the shader received raw sRGB bytes as though they were linear and the result was encoded a second time. Textures and offscreen colour attachments are now sRGB formats, so sampling decodes to linear, the shaders work in linear light, and the surface encodes once. Output was washed out before this and is correct after it.
- graphics: `texture` takes a `ColorSpace`. `COLOR_SRGB` for anything authored to be looked at, `COLOR_LINEAR` for data stored in an image. `texture_load` picks `COLOR_SRGB`, since QOI and TGA carry nothing else.
- graphics: The swapchain accepts either sRGB surface format rather than only `B8G8R8A8_SRGB`. `renderer_is_srgb` reports a surface that offers neither, which renders darker than authored and is otherwise indistinguishable from a shader bug.

- graphics: `model_load` rejects a model whose vertices reference a joint the skin does not have. The skinned vertex stage indexes a fixed-size palette with whatever `JOINTS_0` holds, so an out-of-range index reads outside it.

- graphics: A render target's colour image is put into a readable layout at creation. A game may sample a target before its first render, at which point the image was in `UNDEFINED` while the descriptor claimed `SHADER_READ_ONLY_OPTIMAL` — a lie about the layout, not merely undefined contents.

### Fixed
- graphics: `frontFace` was CLOCKWISE, on the reasoning that the projection's Y flip reverses winding. It does not: Vulkan's framebuffer already has Y increasing downward, so negating Y converts a Y-up view space into that convention rather than mirroring what the rasterizer sees. It culled part of every closed mesh, invisibly, because the faces behind the culled ones are drawn instead and reach the same silhouette.
- graphics: `load_device` was passed `vkGetDeviceProcAddr`, which is the global `load_device` itself sets, so the bootstrap was nil and was called: a jump to address zero on the first device created.
- graphics: `VK_INCOMPLETE` was treated as an enumeration failure. It means the array was smaller than the full result, which is exactly as useful here, and it is invisible on hardware with short lists and fatal on hardware with long ones.
- graphics: The window's render pass and an offscreen target's differed in subpass dependency count, which is enough on its own to make every draw into a target invalid.
- graphics: The window pass declared `PRESENT_SRC_KHR` as its final layout, so the resume pass used after an offscreen excursion began with the image in a layout its `initialLayout` contradicted.

### Removed
- graphics: `Shader`, `shader`, `shader_delete`, `SKINNED_VERTEX_SRC`, and every GLSL string.

## [0.2.0] - 2026-07-07

### Changed
- manifest: Migrated root and example manifest layouts (`mach.toml`) and dependencies to the V2 manifest specification.
