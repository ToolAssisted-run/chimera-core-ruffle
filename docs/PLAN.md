# Chimera core: Ruffle (Flash / .swf)

Chosen by the user 2026-09-03, after RPCS3. Ruffle (github.com/ruffle-rs/ruffle,
pinned dc8c838a3998) is the Rust Flash Player emulator. ROMs are `.swf` files
plus any associated files; input is keyboard + mouse; no firmware.

## Why this fits chimera

Ruffle is **not deterministic by design**. TASers today
(tasvideos.org/EmulatorResources/Ruffle) force determinism onto the stock
desktop binary with **libTAS** (Linux syscall hooking), and it is fragile:
desyncs from lag frames, leftover `.sol` save data, a runtime libopenh264
download, and needing `clock_gettime` monotonic hooked. The waterbox sandbox
provides all of that by construction (every syscall trapped; one guest thread
at a time under vsched), so chimera gives Ruffle the determinism libTAS only
approximates. That is the pitch.

## The two hard parts

1. **Rust guest toolchain.** Every core so far is C/C++ on the musl-GCC guest
   toolchain. Ruffle is Rust/Cargo. We need `ruffle_core` (+ deps) built for
   `x86_64-unknown-linux-musl` (installed; rustc 1.97), static, linked against
   the miniBox guest ABI / syscall shim - the Rust analogue of the C++ guest
   toolchain. Main unknown.
2. **Rendering.** Ruffle renders via `render/wgpu` (also `render/canvas`,
   `render/webgl`); no obvious CPU rasteriser. For a deterministic TAS the
   picture must land in guest memory: wgpu on the GL backend over the guest
   Mesa softpipe + GPU bridge, or a software path. **M0 needs no renderer.**

## Key in-tree facts (from extern/ruffle)

- `core` is backend-agnostic: Renderer/Audio/Navigator/Ui/Log are traits the
  frontend supplies. `render/src/backend/null.rs` is a NullRenderer; core ships
  null audio/navigator/ui/log too. All-null = a headless deterministic core.
- Driving a movie (tests/framework/src/runner.rs):
  `PlayerBuilder::new().with_movie(m).with_autoplay(true)` -> build ->
  `player.preload(&mut ExecutionLimit::exhausted())` -> per frame
  `player.tick(frame_time); player.run_frame(); player.audio_mut().tick();`
  -> `player.render()`.
- **Oracle for free:** each of the 4869 tests in `tests/tests/swfs/` ships
  `test.swf` + `output.txt` (the SWF's `trace()` output captured by a log
  backend) + `test.toml` (`num_frames`/`num_ticks`). Reproducing `output.txt`
  proves determinism AND correctness, with no copyrighted content.
- Input model (`tests/input-format`): `AutomatedEvent::{Wait (=frame boundary),
  MouseMove{pos}, MouseDown/Up{pos,btn}, key events}` - maps onto chimera's
  frame-advance + mouse-as-2-axes + buttons + keyboard.

## Milestones (native reference first, like every core)

- **M0 DONE (2026-09-03).** `waterbox/run-native` drives ruffle_core with
  null backends + a trace-capturing log, loads a SWF, runs `num_frames` at the
  movie's own rate, prints the trace + a summary (`traceSha1`). The native gate
  (`waterbox/run-gate.sh`) is **120/120**: every test in
  `tests/oracle-list.txt` reproduces ruffle's committed `output.txt` byte for
  byte AND is identical across three runs. Determinism separately spot-checked
  93/93 SWFs. The ~26% of simple corpus tests that null backends cannot serve
  (navigator/network, input injection, fonts) are deferred to M2/M3/M5, not on
  the list. Java: a portable JDK lives at ~/.local/jdk (asc.jar needs it);
  `build-native.sh` puts it on PATH.
- **M1 DONE (2026-09-03).** The Rust-in-waterbox toolchain is PROVEN (2026-09-03):
  a trivial Rust guest (std Vec/sort/hash) runs inside miniBox byte-identical
  to native (digest 885242c4a6382a93) and savestate round-trips. Recipe
  (waterbox/build-guest.sh, waterbox/guest/): nightly `-Z build-std`
  recompiles std for x86_64-unknown-linux-musl with LARGE code model + static
  reloc (the waterbox base) against our musl; `panic = "immediate-abort"`
  (cargo-features opt-in) strips the unwinder; inert abort() stubs
  (unwind-stubs.c) satisfy std's leftover libgcc `_Unwind_*` refs instead of
  the host's small-model glibc libgcc_eh; `musl-gcc` links with emulibc +
  cxxglue + linkscript.T, exports forced with `-u`. FINDINGS (recon done): ruffle_core
  compiles AND links AND runs for the musl guest with ZERO undefined symbols -
  the big dep tree is not the problem. It runs past getrandom(318) (std's
  HashMap seed), now implemented deterministically in miniBox (cb7bed6).
  **Flash now runs inside the waterbox.** The gate is 120/120 on all three
  properties: the trace matches ruffle's own committed output.txt, three runs
  agree, and the SANDBOX trace is byte-identical to the native one. Needed
  (a) guest %fs TLS (miniBox 62ca831) and (b) fcntl's descriptor-flag commands
  (miniBox 7e3d82e). The export surface is waterbox/guest/src/lib.rs
  (AllocSwf/Init/FrameAdvance/GetTty/GetTtySize/GetTraceDigest/GetFrameCount/
  GetLoadError/IsRunning) driven by waterbox/run-wbx.c.

  **KNOWN BUG, deferred: Rust std file IO inside the sandbox.** musl's open
  returns a good fd (3) but Rust's File reports a corrupted one
  (as_raw_fd gave 16728), so std::fs::read fails; reproducible in a ten-line
  guest, and NOT caused by the %fs work (it happens with the swap forced off).
  M1 sidesteps it - the host hands the movie over through AllocSwf, writing
  guest memory directly - but M5's navigator (associated files, URL spoofing)
  will need it fixed. Was: guest %fs TLS - the wbx has .tdata/.tbss and 149 %fs:
  accesses, and Init faults at the first thread_local read (HashMap
  RandomState) because the guest thread pointer is not established (arch_prctl
  158 absent from miniBox's dispatch; host-context %fs switching unwired).
  NEXT: make guest TLS work, then wire the core's exports
  (Init/FrameAdvance/memory domains/GetTty for trace) and reproduce M0's trace
  digests in the sandbox.
- **M2 DONE (2026-09-03): input.** Mouse as two axes (stage pixels) plus
  Left/Middle/Right, and a 100-key keyboard, as LEVELS in waterbox.config's
  wire order (generated by waterbox/input-table.py, the one source of truth
  for guest/src/input_table.rs and the config). The guest turns level changes
  into Ruffle's edge events at the END of each frame step, exactly where ruffle's runner injects: `run_frame;
  update_timers(frame_time); audio.tick; inject; render()`. Two hard-won
  facts: (1) ruffle's frame-counted runner never calls `tick()` - that is the
  wall-clock path with its own accumulator and AVM2 catch-up, and calling it
  too doubled frame work in exactly the timer-/input-sensitive movies (the
  trace-only corpus tolerated it, which hid the bug through M0/M1); (2) the
  viewport must be the movie's own stage size at scale 1, or pointer pixels
  are not stage pixels and per-object hit tests silently miss while root
  handlers still fire. Printable keys also type their character (TextInput)
  by default, the way an OS delivers typing; `SetTextInput(0)` reproduces
  ruffle's scripted protocol, which the oracle needs. Gate: the 17 corpus
  input.json streams the level model can express (tests/input2moves.py, block
  k -> frame k) replay 17/17 trace-identical; the full gate stays 120/120.
  Not mapped yet: MouseWheel, TextControl, IME, clipboard, focus; a press AND
  release inside one frame is inexpressible as levels (every core's limit).
  **M3 DONE (2026-09-03): audio.** Ruffle's own software mixer (AudioMixer,
  44.1 kHz stereo) driven a frame at a time - the same backend shape as
  ruffle's TestAudioBackend, via `impl_audio_mixer_backend!`, so the corpus's
  amplitude assertions are a valid oracle. The player sizes the buffer itself
  through set_frame_rate; tick() mixes one frame; the guest hands it to the
  host as i16 through GetAudio/GetAudioSampleCount (capacity 44100 frames, a
  1 fps movie). ruffle_core is built with the harness's feature set
  (audio, mp3, aac, default_font) in both the guest and run-native.
  ONE FACT THAT COST A ROUND: ruffle's harness rounds the INTERLEAVED sample
  count, which is odd at 24 fps (88200/24 = 3675, a lone left sample); native
  wrote it, the sandbox's len/2 dropped it, and every test's audio digest
  differed by two bytes. Both sides now round the FRAME count (whole stereo
  frames - the only thing a host can take, and the mixer never sees half a
  frame). Gate: every one of the 120 oracle tests now also requires native
  and sandbox audio digests to be identical; the audio leg (tests/audio-list.txt,
  tests/audio-assert.py mirroring the harness's test_audio) requires ruffle's
  amplitude assertions to hold, native == sandbox byte for byte, and reruns
  identical. Three assertion tests are excluded with reasons: their sound
  reaches the movie through the navigator (loadMovie/loadSound) and native
  is just as silent - M5, not audio.
- **M4** rendering (wgpu/Mesa-softpipe over the GPU bridge, or software).
- **M5 DONE (2026-09-03): navigator.** A movie's associated files
  (loadMovie/loadSound/loadVariables/URLLoader/getURL of a relative file) are
  served from the guest VFS the host mounts (run-wbx --file name=path); the
  guest navigator (waterbox/guest/src/navigator.rs) ports ruffle's
  TestNavigatorBackend - resolve relative to file:///, read the file - but reads
  through std::fs (now that guest file IO works) and runs the load futures on an
  IN-HOUSE executor. futures::executor::LocalPool parks a thread and never polls
  in the single-threaded sandbox, so the navigator queues futures and the
  machine polls them each frame with a no-op waker (deterministic: no wall
  clock, no external wakeups). URL spoofing: SetSpoofUrl before Init sets the
  movie's base URL (Flash domain checks; where relative loads resolve). Gate:
  94/106 navigator-candidate corpus tests (tests/navigator-list.txt) load their
  files with the trace ruffle expects, reruns identical. The 12 excluded (with
  reasons on file) either need ruffle's TEST navigator to LOG its fetches into
  the trace (a harness oracle detail; the file still loads), or fonts/image
  decode (M4), or are the audio-via-navigator tests (M3's amplitude leg).
  Also fixed here: the guest std file-IO bug was a STALE musl sysroot - the
  arg-clobber fix (91b3e30) never recompiled; meson now rebuilds musl on source
  change (miniBox af5d43a).
- **M6** savestates. **M7** frontend leg + package + keybinds.

## Rules

Never push without explicit say-so. No copyrighted SWFs in the repo (ruffle's
own MIT test corpus only). Witness gate before chimera commits. Gates run one
at a time, never concurrent.


## M4 - the picture (DONE)

ruffle's own wgpu renderer runs in the guest; the OpenGL it draws with belongs
to the host. Every GL call leaves through the single callback miniBox allows a
guest, and the driver executes it in the same address space, so vertex data and
textures are read where they already are. 709 entry points, both sides
generated from glad's declarations by `tools/gen-gl-bridge.py`.

**Gate:** `ruffle image gate: 197/197` - each movie's frame compared against
ruffle's own `output.expected.png` (8 per channel, 99% of pixels; ruffle's own
harness allows up to 128 for the same reason) and rendered twice to show the
frame does not wander. The other legs are unchanged and still green: 120/120
trace, 92/92 navigator, 17/17 input, 2/2 audio.

**What this costs, plainly:** the GPU is outside the sandbox, so it is outside
the savestate and different on every machine. The machine's own state stays
deterministic - the frame is computed from the display list, not read back from
it - with one exception worth naming: `BitmapData.draw()` rasterises display
objects into a bitmap ActionScript can then read, and there the picture does
feed the machine.

### What was tried first, and why it was abandoned

A software rasteriser INSIDE the sandbox would have made the picture
deterministic too. Mesa's **softpipe** was built for the guest and proven to
draw (the smoke test's `hash=a2962dc5`), but it cannot draw ruffle's frames: it
reads ruffle's second uniform block as zeros, every vertex collapses, and
nothing rasterises - with no GL error anywhere. This is not a sandbox problem;
it reproduces natively with the system Mesa under `GALLIUM_DRIVER=softpipe`,
while llvmpipe renders the same code correctly. Every individual primitive
(clears, uploads, shader draws, indexed draws, sampling, render-then-sample,
stencil attachments, uniform buffers with and without dynamic offsets) passes
on softpipe in isolation, so no minimal trigger was found.

llvmpipe does work, but it is llvmpipe because it JITs through LLVM, and that
means carrying LLVM in the guest.

**Overturned 2026-09-11** - see "The software renderer" below. softpipe was
never unable to draw ruffle; wgpu was handing it shaders that could not carry
their own bindings, and any GL 3.3 driver draws the same black frame.

### Three bugs this milestone found

- **miniBox** ran host callbacks on the guest's `%fs` (fixed there, 9b3fa9d).
- **wgpu's GL backend claims 2x/4x MSAA whatever `GL_MAX_SAMPLES` says**, so
  ruffle asked for a multisampled stencil buffer softpipe cannot allocate.
- **`panic = "immediate-abort"` while std still unwinds** is undefined, and it
  showed up only once the core did real work. The guest now uses `abort`.


## M6 - savestates (DONE)

`ruffle state gate: 30/30`. Each movie runs twice: once normally, once with the
whole machine saved and reloaded before EVERY frame. Both runs agree on the
trace, the audio AND the picture, byte for byte - across trace movies, movies
that take input, and movies that draw.

The picture surviving is worth a note, because the GPU is outside the sandbox
and therefore outside the savestate: it survives because ruffle redraws each
frame from the display list rather than accumulating it, so a reloaded machine
draws the same frame again from the same state.

Getting here needed a fix in miniBox (96514d3): page snapshots were taken with
malloc inside the SIGSEGV handler, which is not async-signal-safe. It survived
while few pages were taken and stopped surviving the moment a core was sealed -
sealing marks every dirty page clean, so the next frame takes thousands of
snapshots at once while the graphics driver is itself allocating, and the
handler re-enters the allocator on a held lock. The failure was mute (a fault
inside the handler is delivered with SIGSEGV blocked, so the process is killed
with no diagnosis). Snapshots now come from pages miniBox maps itself.


## M7 - the core in Chimera (DONE)

`ruffle.chimeraCore` builds, loads in the frontend's engine, and draws.

`tests/run-frontend.sh`, 3/3:
  * **package** - core.wbx, waterbox.config, default_keybinds.json,
    file_slots.json, licences, provenance; packaged deterministically, so the
    SHA1 is the core's identity and a movie can cite it.
  * **keybinds** - all 103 buttons and both axes have a default binding.
    Flash is played with the keyboard and mouse a desktop already has, so the
    default is the identity: every key drives the key of the same name.
  * **engine:picture** - chimera-run (the same session the GUI drives) plays a
    movie and writes a frame that matches ruffle's own expected PNG to 0.356%
    of pixels - the same figure the core's own image gate reports.

What the engine needed that the core did not have:

  * **the movie from the VFS.** The engine mounts the game as a file named by
    `romFile`; Init now reads it, and AllocSwf remains for the gate's runner.
  * **the shared opcode table.** The core generated its own numbering at
    first, which meant nothing to the engine: opcodes live in miniBox
    (source/gl) precisely because a package is a guest binary while the host
    half lives in whatever runs it. 169 entry points a wgpu renderer names
    were appended there (append-only), and the core now generates against it.
  * **the frame rate per movie.** A SWF carries its own, and it is not always
    whole, so GetVsyncNumerator/Denominator report a ratio. A movie can also
    change it from ActionScript 3; see "A movie that changes its frame rate"
    (2026-10-15).
  * **the pointer, normalised.** The frontend sends a position across the
    range the config declares and the core scales it to the movie's stage,
    which is the same shape as a light gun's screen axes on other cores. The
    gate keeps exact stage pixels through SetMousePixels.
  * **memory domains, honestly empty.** A movie's state is a garbage collected
    object graph; there is no address that means the same thing twice, and
    publishing the guest heap as "RAM" would look searchable and quietly lie.

And one bug the engine found that the core's own gate could not: the GL
extension filter (buffer_storage) had been implemented in the gate's host, so
it did not apply under the engine's context and every upload failed there.
It now lives in the guest, where it belongs - the core knows it cannot use a
persistent mapping across the bridge, whoever is hosting it.

## What the crossings actually cost (2026-09-11)

The bridge was the suspect: ruffle's wgpu backend makes about six thousand GL
calls in an ordinary frame and fifty thousand in a heavy one, and every one of
them leaves the sandbox through a single callback. So batching them looked like
the next thing to build.

It is not, and the reason is a number. `run-wbx --bench-crossings N` makes N
crossings of GL_OP_CONTEXT_ID - the opcode the host answers from a variable,
touching no driver - and divides:

| | |
| --- | --- |
| one crossing | **4.0 ns** |
| six thousand of them | 24 us |
| fifty thousand of them | 200 us |

A fifth of a millisecond in the worst frame there is. The boundary is not what
those six thousand calls cost; the DRIVER is, and batching them would move the
same work to the same place. Written down rather than built.

The bench is kept because the next person will have the same suspicion, and
because a change to miniBox's callback path would show up here first.

Two real things came out of the same look:

* **the runner's own dispatcher asked the environment on every crossing.**
  `getenv("CHIMERA_GL_TRACE")`, per GL call - the same mistake the engine's
  bridge made and had fixed (chimera e00b19c); this copy was still there. Read
  once now. It never affected a shipped core, because Chimera's engine is the
  host in a real session and this file is only the gate's, but it made every
  measurement taken with the gate's runner a measurement of getenv.
* **GL_OP_CONTEXT_ID had no case here at all**, so it fell through to the
  default, printed a complaint, and told the guest "cannot tell" - which is the
  answer that disables the renderer-rebuild check. Answered now.

## SetRenderingEnabled (2026-09-11)

A seek replays hundreds of frames nobody sees and a turbo run replays them as
fast as the machine will go. Every core that can tell the difference is told,
through `SetRenderingEnabled`, and this one exported none - so it drew, read the
picture back off the GPU and converted it, for frames that were thrown away.

(Since 2026-12-11 the readback runs on every frame too, and only the copy
into the picture is skipped: see "2026-12-11: the picture is read back on
every frame" at the end.)

**What is skipped is the READBACK and nothing else.** `Player::render` still
runs, because it is not only drawing: it broadcasts `Event.RENDER` to the
display list, updates the bitmap caches and sweeps the font caches, and all of
that is machine state a movie depends on. Skipping it would be a desync wearing
an optimisation's clothes. The readback is pure output - a whole-frame copy off
the GPU, which blocks until the GPU has finished, and then a per-pixel RGBA to
BGRA pass over three hundred thousand pixels - so leaving it out changes nothing
the machine can observe. The buffer keeps whatever was last drawn into it, so a
host that asks for the picture anyway gets the last real one rather than
garbage.

Measured with `run-wbx --no-render`, 300 frames of Corporate Climber under
llvmpipe:

| | seconds |
| --- | --- |
| drawing and read back | 5.32 |
| read back, digest skipped | 4.82 |
| neither | 3.00 |

So the readback and its conversion are 1.82 s of 300 frames - about 6 ms a
frame - and the runner's own picture digest is the other half a second.

**That 6 ms is llvmpipe's, and it does not transfer.** Measured afterwards on a
GTX 1060 through `chimera-run --gpu` (frames differenced to remove startup):
18.59 ms a frame drawing, 17.05 ms a frame not - so **1.5 ms**, not 6. On a
software rasteriser the readback is a copy out of system memory that the CPU
just wrote; on a real GPU it is a transfer that the driver has already had to
wait for anyway. Worth having, and a quarter of what the first measurement
suggested. Never quote a GPU number taken on llvmpipe.

That middle row is the lesson, not a detail. The first attempt measured
`--no-render` as 25% SLOWER, repeatably. The cause was the harness: the runner
digests every pixel of every frame, and with the readback skipped it was
digesting a stale pointer into an empty vector. A flag that says "nobody is
going to look at this frame" has to mean it in the runner too.

### One cache the render epoch did not reach (found 2026-09-11, fixed 2026-09-15)

The renderer-rebuild path bumps `ruffle_render::render_epoch` so that
ruffle_core's own GPU-handle caches re-register from the display list and
library rather than draw with the dangling handles they still hold. That was
true of every cache that stamped the epoch - `BitmapData`, `Character`,
`Drawing`, glyphs, morph shapes, the graphic tessellation cache - and NOT of
`BitmapCache`, the one behind `cacheAsBitmap` and filters, nor of a graphic's
own base shape handle (`GraphicShared::render_handle`). Both decided staleness
without the epoch, so a handle made by a previous backend survived the bump and
was drawn with.

It went unseen until Chimera began treating every restore as a new context
(its issue #43, 2026-09-15): then a rebuild happened on every rewind, and the
first rewind of a project aborted in wgpu with "Cannot get non-existent
resource BindGroupId". Patch 0004 stamps both with the epoch: `BitmapCache` is
dirty and drops its texture when the epoch moved, and the graphic re-registers
its shape from the library.

### Old handles delete new names (2026-09-15)

With every cache re-registering, a rewind still came back with most of the
picture missing and GL_INVALID_VALUE on glBufferSubData and glUseProgram. A GL
name is a small integer that a context hands out again once it is free. The
old backend was dropped after the new one was built, and ruffle_core's caches
let their old shapes and bitmaps go over the frames after that. Every such drop
deleted its objects by name, and when the new backend had since been given the
same number, the new backend's buffer or program went with it.

Only the guest can tell an old handle from a new one, and not at the delete -
it is the same number. So the numbers are kept apart. `gl-map.cpp` notes every
name as it is made; `renderer::new_gl_generation()`, called when the context
changed, marks them stale; a gen the driver answers with a stale number holds
that number back and asks again, and only the old handle's delete frees it. A
stale program or shader the driver never had (after a reopen, all of them) is
not deleted, since GL calls that an error. The old backend is also let go
before the new one is built.

Chimera's buffer pool had the same symptom for a different reason - it served
a twice-deleted name to two owners - and was fixed there. And a diagnostic in
the guest cannot be switched on from the host's environment: under
`chimera-run` on Windows the guest's `getenv` saw nothing, so gl-map.cpp's
`CHIMERA_GL_STALETRACE` (every bind of a name the current generation did not
make) had to be forced on in a build to be read.

Measured on the GTX 1060 with both fixes, against a run that never stopped,
with `CHIMERA_GL_CHECK` on and no GL error anywhere:
- a project rewound three times to frame 300 and replayed to 600: 0 of 220,400
  pixels differ;
- a state saved at 300 and loaded in a new process, on a movie with no input:
  19 and 20 frames on it matches the straight run's frames 319 and 320
  exactly, where neighbouring frames differ by about 48,700 pixels.

A reopen on a movie WITH input needs the movie wound to the state's frame;
`chimera-run --state` does not do that, and comparing such a run with a
straight one measures the harness, not the renderer.

### What a rebuild left behind, and the frame that ran before it (2026-09-15)

With the names kept apart, a rewind still drew 3 pixels differently on some
frames - edge pixels on a moving character - and a user stress-testing on a
GTX 1060 saw glitches right after a rewind that cleared once the movie had
played on. Three more things, found by drawing the FIRST frame after a rewind
rather than the last frame of a long replay, and by walking every GPU handle
ruffle_core keeps:

- **The tessellation cache was emptied, not rebuilt.** A graphic keeps up to
  four meshes at different scales and draws the nearest. Emptied by the epoch,
  it tessellated at this frame's scale where a run that never rebuilt still
  drew a mesh cached frames earlier: different edge pixels that stayed
  different until the cache turned over. `take_stale_scales` now hands the
  scales back, least recently used first, and the graphic tessellates each
  again onto the new backend, so the cache comes back as it was (patch 0005).
- **The frame's scripts ran before the check.** `FrameAdvance` ran
  `run_frame` and only then asked whether the context had changed, so the
  first frame after a load ran its ActionScript against the dead backend -
  `BitmapData.draw`, `applyFilter` and every read-back of a GPU-drawn bitmap.
  The check now comes first.
- **A GPU copy queued on the old device was resolved on the new one.**
  `BitmapData::sync` resolved a `GpuModified` sync handle whatever epoch it was
  made in: through dead or reissued names, or - for a copy not yet issued -
  into the new device's encoder, which panics. A stale one is now dropped and
  the CPU pixels kept, the answer `try_bitmap_handle` already gives (patch
  0005). Pixels that existed only on the GPU at the save are still lost; that
  is the one thing a savestate cannot carry.

Measured on the GTX 1060, `CHIMERA_GL_CHECK` on, against runs that never
stopped: the first and the tenth frame drawn after rewinding to 150, 300, 450
and 520, five rewinds in a row to 300, and three to 300 replayed to 600 - every
one 0 of 220,400 pixels different and no GL error. Before these the rewind to
300 left 3 pixels.

What is still not covered, because nothing in the gate or the test movie uses
it and each would panic rather than glitch: `Drawing.bitmaps` from
`beginBitmapFill`, a `DisplacementMapFilter`'s map, Pixel Bender shaders and
blend shaders, and Stage3D. Video has no decoder wired in, so it cannot hold a
stale frame.

## Where a New Star Soccer frame actually goes (GTX 1060, 2026-09-11)

The user's own report - Flash is slow in Chimera and not in vanilla Ruffle -
finally measured on the machine it was reported from, with `CHIMERA_GL_PROFILE`
(chimera's engine): every crossing timed and counted by opcode.

`chimera-run --gpu --render-every-frame`, frames differenced to remove startup
and the 7MB SWF parse:

| | ms a frame |
| --- | --- |
| the whole machine frame | 18.59 |
| ... of which inside the GL driver | 13.50 |
| the same frame, not drawing | 17.05 |

So **73% of the frame is inside the driver**, and this is what it is made of:

| call | a frame | ms | share of the driver |
| --- | --- | --- | --- |
| `glGetSynciv` | 56 | 7.22 | 53% |
| `glGenBuffers` | 140 | 1.65 | 12% |
| `glClientWaitSync` | 1 | 0.96 | 7% |
| `glGenTextures` | 101 | 0.93 | 7% |
| `glReadPixels` | 1 | 0.81 | 6% |
| `glGetBufferSubData` | 1 | 0.42 | 3% |
| **all 40,000 others** | 39,898 | **~1.5** | 11% |

Read that last row twice. **Forty thousand GL calls cost a millisecond and a
half between them.** `glDisable` alone is 10,610 calls for 0.30 ms. The call
COUNT was never the problem, which is the same conclusion the 4 ns crossing
measurement reached from the other end, now confirmed against the driver itself.

What IS the problem is two things that are the same thing:

- **8.2 ms a frame waiting on GPU fences.** 56 `glGetSynciv` calls averaging
  129 microseconds each is not a status poll, it is a block. The pipeline is
  being drained every frame rather than allowed to run ahead.
- **140 buffers and 101 textures CREATED every frame**, 2.6 ms. A renderer that
  allocates fresh resources each frame has to wait for the GPU to finish with
  the last ones, which is where the fences come from.

That is the signature of wgpu's OpenGL backend, which this core is on because
the bridge speaks GL and nothing else. Vanilla Ruffle on Windows runs the same
wgpu on DX12 or Vulkan, where the same frame recycles its buffers and does not
stall - which is the honest answer to "why is it slower here".

Two ways out, both real work and neither started: stop the per-frame resource
churn (upstream-shaped, in wgpu-hal's GL backend or in how ruffle drives it), or
teach the bridge a second backend so the guest is not forced onto GL. Written
down rather than guessed at.

**The tools are kept**, because the next person will ask the same question:
`CHIMERA_GL_TIME=1` adds the driver total to the per-frame line, and
`CHIMERA_GL_PROFILE=1` dumps calls and milliseconds per opcode every 300 frames
and again at exit. Opcodes are the master list's order (miniBox
`source/gl/gl-entry-points.txt`, first entry is 100). `chimera-run
--render-every-frame` is the other half of the A/B: without it the runner draws
only the frames a screenshot asks for, which makes it a measurement of a seek.

## The software renderer (2026-09-11)

The hardware path was too unstable for the user, so the core now draws in
software by default: ruffle's same wgpu renderer, on a Mesa softpipe compiled
into the guest behind OSMesa. Nothing crosses the sandbox boundary to draw. A
`renderer` setting chooses: `software` (default) or `opengl-hw` (the old path,
renamed from `wgpu-hw` so the wizard labels it "Hardware (OpenGL)" like every
other core).

### What renderers actually exist in the pinned ruffle

`render/` has three backends and one of them can run here. `render/canvas` and
`render/webgl` are browser backends (web-sys; no canvas or WebGL exists outside
a browser). `render/wgpu` is the only native one, and wgpu has no CPU backend of
its own - its software options are a software DRIVER underneath (llvmpipe or
lavapipe, both LLVM JITs) or Mesa's softpipe on the GL backend. There is no
CPU rasteriser crate in the tree; writing a `RenderBackend` on something like
tiny-skia would be a new renderer, not a setting. So: wgpu on softpipe, which
is what M4 tried and gave up on.

### Why M4's softpipe drew black

Reproduced first on the host, with the old core: `GALLIUM_DRIVER=softpipe` on
run-wbx's EGL context gives `litPixels=0` for avm1/color. Two separate bugs,
found in order:

1. **wgpu claims multisampling the driver does not have.** Its GL backend
   reports 2x and 4x as supported whenever `GL_MAX_SAMPLES` is below 8 (it reads
   a low answer as an iOS Safari quirk). softpipe's is 1. ruffle asks for 4 at
   the default quality, `glRenderbufferStorageMultisample(samples=4)` fails, the
   framebuffer is incomplete, and every clear and draw after it is refused.
   Seen with `MESA_DEBUG=1`; M4 had noted this one, then worked around it.
2. **The real black frame: bindings a GLSL 3.30 shader cannot write.** With the
   sample count forced to 1 there are no GL errors at all, and still nothing
   draws. A probe in a scratch copy of gl-host.c that reads the framebuffer back
   after every draw showed the clear lands and every draw - including the final
   full-screen copy - changes nothing. The decisive A/B: **llvmpipe told to
   report GLSL 3.30** (`MESA_GL_VERSION_OVERRIDE=3.3
   MESA_GLSL_VERSION_OVERRIDE=330`) draws the exact same black frame, digest for
   digest (13ab10433231a583). So it was never softpipe.

   naga writes `layout(binding = N)` only from desktop GLSL 4.20 up; below that
   the bindings have to be set after linking with `glUniformBlockBinding`. wgpu
   does that only when it believes the shader could not, and it decides that
   from `GL_ARB_compute_shader` rather than from the GLSL version
   (`SHADER_BINDING_LAYOUT = supports_compute`, wgpu-hal 30.0.1
   gles/adapter.rs). softpipe is GL 3.3 AND offers compute shaders, so every
   uniform block landed on binding 0 and ruffle's second one - the transforms -
   read as zeros. Every vertex collapsed. `MESA_EXTENSION_OVERRIDE=-GL_ARB_compute_shader`
   on the host's softpipe then drew **ef37bc5c264bfd83, byte-identical to
   llvmpipe**.

Both fixes live in `waterbox/gl-map.cpp`, in the extension filter that already
withheld buffer_storage, and both loaders go through them:
`GL_ARB_compute_shader` is withheld exactly when the context's GLSL is below
4.20, and the three calls that allocate multisampled storage clamp their sample
count to `GL_MAX_SAMPLES`. Neither is softpipe-specific - a GL 3.3 host GPU
across the bridge had the same two bugs - and neither touches `extern/`, so the
patch series is unchanged (verified: a fresh worktree at the pin plus 0001 and
0002 differs from extern/ruffle in 0 files).

### What was built

- `waterbox/setup-mesa.sh` - Flycast's recipe (Mesa 24.0.9, softpipe + OSMesa,
  static, no LLVM), with one fix: the cross file points pkg-config at an empty
  directory. On this machine a host libdrm has appeared since Flycast's Mesa
  was built; Mesa found it, turned on externalobjects.c, and stopped at
  `<linux/types.h>`, which the guest sysroot does not have. Flycast's copy has
  the same latent problem.
- `waterbox/gl-osmesa.cpp` - the OSMesa context and the software loader; a
  build without a guest Mesa compiles it as two refusals, so the core still
  builds bridge-only on a machine that cannot build Mesa.
- `renderer.rs` / `lib.rs` - `renderer::build(w, h, Which)`. The software path
  answers `context_id() = 0`, so the rebuild-on-context-change check never fires
  on it: its GL objects are guest memory and the savestate already has them.
  `opengl-hw` with no bridge refuses to start, naming the setting, rather than
  quietly drawing in software - the two draw different pixels.
- `run-wbx --no-gpu`, and a host with no GL context is no longer fatal to
  run-wbx (the software renderer does not need one).
- Mesa added to `package-licenses.json` (MIT). core.wbx is 116 MB, the package
  44 MB - in line with Flycast, which carries the same Mesa.

Proof there is no bridge in the software path: `CHIMERA_GL_TRACE=1` counts
**one** crossing for a whole run (the opcode-list handshake at SetGpuBridge,
before the renderer exists), and `run-wbx --no-gpu` draws the same
ef37bc5c264bfd83.

### The price: no anti-aliasing

softpipe cannot multisample at all, so every edge is hard. The image leg, run on
both renderers against ruffle's own expected pictures at 8 per channel:

| | within 1% of pixels | worst movie |
| --- | --- | --- |
| opengl-hw (host llvmpipe, 4x MSAA) | 197/197 | - |
| software (guest softpipe, 1x) | 190/197 | 2.4% |

The five past 1% are all text and gradient edges
(define_font_glyph_table_order 2.4%, overlay_onto_stage 2.1%,
edittext_selection_font_size 1.5%, acid-text-2 1.4%, acid-color-2 1.0%). The
gate now runs the image leg twice, software with `--no-gpu` at a stated 3%
budget and hardware at the old 1%; the per-channel tolerance is 8 in both, so a
pixel of the wrong colour still fails either. Of the seven software failures
at 1%, five are those edges; the other two were NO FRAME and an empty second
digest (bitmapdata_applyfilter_colormatrix, blend_scroll). mcl_target_gif89a,
which failed the same way in an earlier pass, drew identically three times
running alone, so these read as run-wbx exiting when its host EGL context failed
- which it no longer does - rather than as the renderer. That is an inference;
the gate run below is the measurement.

### What it costs: speed

New Star Soccer (nss102.swf, spoofed to kongregate.com), a blank 300-frame
movie, `chimera-run` on this WSL box (20 cores, no GPU), one run at a time.
Frames 0-60 are the loader and nearly free on either renderer, so the rate is
taken over frames 60-300 - the language screen, which ruffle redraws in full
every frame (`Player::render` always runs; see SetRenderingEnabled above).

Seek mode (the runner's default: frames drawn, not read back):

| | 60 frames | 300 frames | frames 60-300 |
| --- | --- | --- | --- |
| software, run A | 3.15 s | 285.0 s | **1174 ms a frame** (0.85 fps) |
| software, run B | | 293.1 s | 1208 ms a frame |
| opengl-hw on host llvmpipe, run A | 1.49 s | 70.7 s | **288 ms a frame** (3.5 fps) |
| opengl-hw on host llvmpipe, run B | | 71.0 s | 290 ms a frame |

So on the same box and the same frames the software renderer is **about 4x
slower than the bridge on llvmpipe**. That comparison is the only fair one this
machine can make, and it flatters the hardware path's absence: llvmpipe is
itself a software rasteriser, JIT-compiled and multithreaded. Against a real
GPU the gap is far wider - the GTX 1060 figure above is 18.59 ms for a New Star
Soccer frame, which would make softpipe on the order of 60x slower - but that was
measured on another machine, on another part of the game, and the rule above
about quoting llvmpipe as a GPU applies in reverse: this is an order of
magnitude, not a measurement.

Play mode (`--render-every-frame`: every frame read back, as a person watching):

| | 60 frames | 300 frames | frames 60-300 |
| --- | --- | --- | --- |
| software | 3.20 s | 279.5 s | **1151 ms a frame** (0.87 fps) |
| opengl-hw on host llvmpipe | 1.47 s | 70.4 s | **287 ms a frame** (3.5 fps) |

Reading the picture back costs the software renderer nothing measurable -
play mode is not slower than seek mode, within run-to-run noise - because the
"readback" is a copy out of memory the rasteriser has just written. All the time
is softpipe drawing. The ratio is 4.0x in both modes.

### Determinism

Same movie, same renderer, two separate processes, savestate at frame 250 and
screenshots at 150 and at the end:

| | pictures A vs B | savestate A vs B (101 MB / 89 MB) |
| --- | --- | --- |
| software | identical (f8f3604423e5a432) | 5,476 bytes differ |
| opengl-hw (llvmpipe) | identical (d65925b6624280ef) | 6,497 bytes differ |

The pictures agree on both. This is a static screen, which makes that the weaker
half of the evidence - and the final screenshot of a turbo run is not proof of
anything by itself, because chimera-run reads a frame back only when a
screenshot asks for that frame, so a final picture can be the last one read. The
reload runs below, which ask for frames 10 and 49 with every frame read back,
show the language screen really is unchanged. The savestates are the interesting half, because they differ
for **different reasons**:

- **software: every one of the 5,476 bytes is one host address.** The value
  0x5db878f27d88 in run A and 0x59ba6841ad88 in run B - a host heap address
  under ASLR (same low twelve bits, different base) - stored 1,043 times, plus a
  handful of tagged and shifted copies of the same page base. With it masked the
  two states are byte-identical. It sits in one repeated guest structure
  (guest pointer, 0, HOST, guest pointer, guest pointer; 936 copies) whose type
  words point into the first heap allocations after `_end` and have no symbol.
  The obvious suspect is ruled out as far as a static look can rule it out:
  the only guest code that reads `%gs:0x18` (the one host-owned slot a guest
  can see) is musl's own threading and locale code, every site going through
  `__pthread_self`, which dereferences the slot to a guest pointer rather than
  keeping it. Who does write the address is **not found**; that needs an
  instrumented guest. It does not appear in the hardware state at all, so it
  arrived with the in-guest Mesa stack or with something only that path
  exercises.
- **opengl-hw: none of its 6,497 bytes is a host address.** They are real data
  (the first is a double, 144.77 in one run and 114.28 in the other) - state
  the machine computed differently because the frames came back from a driver
  outside the sandbox at different moments.

So the claim that can be made with numbers: the software renderer's machine
state is identical run to run **except for one leaked host address**, while the
GPU path's state differs in the values themselves. Byte-identical savestates
cannot be claimed.

What the leak does NOT do, measured: break a state reopened in another process.
Saved at frame 250 in one chimera-run, loaded into a fresh one, every frame read
back:

| | straight through | reopened in a new process, frames 10 and 49 later |
| --- | --- | --- |
| software | f8f3604423e5a432 | **f8f3604423e5a432, both** |
| opengl-hw (llvmpipe) | d65925b6624280ef | 3aaaa5bc94aa9fc8, both - rebuilt its renderer, drew something else |
| software, avm1/color, saved at 5 | 883c227ffe3b3acc | 883c227ffe3b3acc |

That is the determinism result that matters for a TAS, and it is the software
renderer's: a greenzone reopened from disk draws what it drew, where the GPU
path, even on the same machine and driver, does not. (Which of the rebuilt
backend's caches is responsible on the GPU side was not chased; the BitmapCache
epoch gap above is a candidate.)

A first attempt at this test asked only for `--final-screenshot` and got a
blank 1920x1080 frame from BOTH renderers - the runner's picture when nothing
was read back, not a broken state. Worth knowing before trusting a turbo run's
final screenshot.

Two controls, with the pre-change package still installed on the Windows side
(ruffle-fef5fcf36163-dirty+local, hardware only, no guest Mesa), same movie,
same box:

- **the old core's savestates were never identical either.** Two runs to
  frame 250 did not even agree on the SIZE of the state (94,673,726 and
  92,023,614 bytes). Byte-identical savestates across processes is not a
  property this core had and lost; it is one the software renderer is now one
  leaked address away from.
- **the hardware path's picture is unchanged by this work.** Frame 150 through
  the old package, the new package's opengl-hw, and a second run of each: all
  d65925b6624280ef. On llvmpipe (GLSL 4.50, 4 samples) neither gl-map.cpp fix
  triggers, which is the point of keying them on what the driver says.

### The gate

`waterbox/run-gate.sh`, one run, alone, 1904 s:

| leg | result |
| --- | --- |
| trace / determinism / sandbox | 197/197 |
| image, software (--no-gpu, 97%) | **197/197** |
| image, opengl-hw (99%) | 197/197 |
| state (save and reload before every frame, now on software) | 30/30 |
| navigator | 92/92 |
| audio | 2/2 |
| input | 17/17 |
| sub-frame | 11/11 |
| settings | **16/17** |

The one failure was this work's, and it was the test's premise that had to
change, not its budget. `quality:low` must draw a different frame from the
default - and on the software renderer it cannot, because softpipe has one
sample and low and high both mean one sample. The quality checks now run on
opengl-hw against a base of their own (where they still prove the setting
reaches the renderer), and two assertions were added that are true of the new
default: on software, `quality:low` draws the SAME frame as the default (if that
ever fails, softpipe has learned to multisample and the 3% image budget should
come down), and `renderer=software` at its declared default is inert. That leg
alone was rerun after the edit: 14/14 picture checks, and its five address
checks were untouched and had passed. **The whole gate was not rerun after that
edit.**

The two NO FRAME results from the earlier standalone software pass did not
recur in the gate's software pass.

## The default goes back to the GPU (2026-09-12)

The software renderer landed the day before as the default, for determinism
and because the hardware path had been unstable in use. Both halves of that
changed within a day.

The instability was not the renderer. It was a sandbox bug on Windows: the
guest's %fs is lost across any context switch there, not merely across a
fault as had been believed, so Mesa's glapi read a dispatch table through a
null thread pointer and the process died with an access violation. Fixed in
miniBox a6e6f0b, which repairs the pointer at the fault and retries the
instruction.

The speed is decisive on its own: about 0.87 frames a second on New Star
Soccer, against 18.6 ms a frame on a GTX 1060 from the measurements above.
Deterministic and unplayable is not a default, so `opengl-hw` is the default
again, by the user's decision.

`software` stays exactly as built, and it is the answer whenever a replay has
to reproduce the picture rather than just the machine. The setting's
description now names which is which and why, instead of asserting that
whichever renderer it happens to mention first is the default - the shape of
prose that goes stale the moment a default moves.

## The frame-0 anchor was the one state that did not rebuild (2026-09-21)

Chimera issue #126, reported and fixed on PCSX2 first: a bridged core stores the
host's GL context id beside its GL objects and rebuilds when the stored id no
longer matches the live one, and the guard skips exactly one state. This core
had the same hole, arrived at independently of PCSX2's wording but identical in
effect.

`Machine::gl_context` is written in exactly two places. `Init` sets it to the
literal `0` in the struct that creates the machine - it builds the hardware
backend against the live context and never asks which one that is - and
`FrameAdvance` writes the live id at the BOTTOM of the frame, under the rebuild
test. So the greenzone's **frame-0 anchor**, taken right after Init and before
the first frame advance, is the only state in a session that carries a zero
while real GL objects already exist in the driver. `live != 0 && m.gl_context !=
0 && live != m.gl_context` read that zero as "the bridge cannot tell, nothing
moved". What it means is "this state was taken before anyone looked", and the
objects wgpu's names refer to were whatever the frames after the anchor had left
behind.

It reaches a person because TAStudio goes to a frame by loading the state BEFORE
it and emulating one forward, so frames 0 and 1 both load the anchor and frame 2
is the first that does not - the boundary the reporter of #126 described.

The fix keeps the host's word rather than inferring it from the number. The core
now implements the engine's optional `StateLoaded` export (forced into the link
in `build-guest.sh`, or it would be stripped), which sets `STATE_LOADED`; the
frame takes and clears that flag and the guard became `live != 0 && live !=
m.gl_context && (m.gl_context != 0 || after_load)`. The flag is set AFTER the
load, so the load cannot wipe it, and a fresh boot has had no load and still
does not rebuild. Recording the id in Init instead would put it in the SEALED
baseline, where no state carries it as a delta, and the cross-session rebuild
would stop happening; a non-zero "never seen" sentinel fails identically,
because the anchor carries whatever the initial value is.

The rebuild now also says so on stderr - `ruffle: GL objects came from context
X, now Y; rebuilding` - which every other bridged core already did. Without it a
rebuild is only a frame that cost more, and on a busy movie that difference
vanishes into the noise: on Corporate Climber the frame after restoring the
anchor went 15,208 -> 16,155 calls, a 6% change that no threshold should be
asked to see.

**Measured, not reasoned.** `chimera-run --gpu --greenzone 4096 --rewind-loop
N,1` on the corpus SWF `text/br_at_start` under `CHIMERA_GL_TRACE=1
CHIMERA_GL_STATEAUDIT=1`, counting bridge crossings on the frame after the
restore. An ordinary frame of this movie is 457 calls and its busiest frame with
no restore at all is 1102:

| restore to | before | after |
|---|---|---|
| frame 0 (the anchor) | **1102 - no rebuild** | 2049, and it announced it |
| frame 2 (an ordinary state) | 1714, and it rebuilt | 1714, and it rebuilt |

The leg is `engine:rebuild-at-zero` in `tests/run-frontend.sh`, which is where
this core's chimera-facing legs live - `waterbox/run-gate.sh` drives run-native
and run-wbx, and run-wbx's `--rerecord` calls `wbx_load_state` directly, so it
never calls `StateLoaded` and never mints a context id. Neither could have
witnessed this. NEGATIVE CONTROL: a package built with the announcement present
but the guard left as it was - so the leg fails for the right reason and not
merely for want of a log line - FAILS by name: "restoring the frame-0 anchor
made 1102 GL calls on the next frame, against 1102 for the busiest frame of a
run with no restore, and the backend was never rebuilt". It passes on the fixed
package. Frontend gate 5 ok, 0 failed.

**What the leg does not stand in for** (chimera `docs/gates.md`, E): that SWF
draws static text, so the backend it rebuilds is holding almost nothing - no
bitmap library, no filters, no offscreen pool worth the name - and llvmpipe is
not a driver. What is established is that the rebuild RUNS after every restore,
not that a real movie's picture is right on real hardware. No wrong picture was
reproduced here on any core; what connects the fix to the report is that it is
the one thing that differs between the frames the reporter says are broken and
the frame they say is not.

## The heap is a bus (issue #216, 2026-10-07)

User-decided, 2026-10-07, reversing M-era "memory domains, honestly empty"
above. That entry's reasoning stands as a description - a movie's state is a
garbage collected object graph, not a machine's RAM - and the decision goes
the other way with it in view: the heap is the only place a movie's values
are, and finding one, watching it, poking it and reading it from a script is
worth having even though what is being looked at is Ruffle's memory and not
Flash's. Asked for by a Flash TASer (chimera#216) after RAM Search was greyed
out for this core (chimera#197).

What is published: one bus, "Heap" - the program break's heap, from the
sbrk arena's start (the sandbox's layout, `__wbxsysinfo`) to the break. Not a
memory domain: a domain is a pointer and a length the host reads by itself,
its length is taken once, and the heap grows; the pages past the break are
not there to be read. So the bus is as long as the arena can get (1 GiB;
256 MiB until 2026-10-23), reads zeros past the break and ignores writes
there, and is writable below it. A run inside the heap is answered with a
pointer into it, so reading copies nothing and dirties nothing; the one
buffer used for a run across the break is invisible to savestates.
`GetMemoryDomainCount` stays 0.

What a person finds there, measured with a three-frame counter movie
(`tests/make-counter-swf.py`: `v = v + 1; trace(v)` once a frame) at frame
40, where the movie says 123456828:

- the value as an f64 at three places. A frame later all three hold
  123456829 - two are the AVM's stack (the leftovers of `v + 1` and of the
  `trace`), written over every frame, and one is the variable;
- which is which is found the way a person finds it: poke another number
  in. At two of them the movie carries on as before; at the third its next
  trace is the poked number plus one;
- 35 MiB of the 256 is heap at that point, and a whole-bus search costs
  about a second;
- the same places on a second run (one build of the core, one machine);
- reading the whole bus leaves the trace of the run as it would have been.

Through the frontend the same: headless Chimera's Lua (`memory.*` on the
domain "Heap") finds the three, follows them, and the poke that takes is
the third.

What it is not:

- Not everything. The allocator maps anything over about 230 KiB elsewhere
  (bitmaps, long arrays), and that is not on the bus. A movie's objects and
  their tables are far under that.
- Not stable across builds. Addresses repeat for one build of the core and
  move with any other; a project pins its build, so a watch file belongs to
  the project it was made in.
- Not Flash's types. A number is eight bytes of IEEE double, and the
  frontend's RAM Search and RAM Watch take one, two and four byte values
  (RAM Search stays that way, by the user's decision: it searches bytes). A
  clip's `_x` is not a number at all but twentieths of a pixel in an i32.
  The next section is the answer to this: variables by name, with their
  types.
- Not safe to scribble on. A poke on a pointer kills the machine (the guest
  dies and Chimera says so; a state load brings it back). A poke on a value
  is what the tool is for.

Gate: "ruffle heap gate", six legs on the counter movie through the bus's own
exports (run-wbx `--heap-probe V [--heap-poke W]`): found, poked, absent (a
number the movie never held follows nothing - the control), untouched,
repeat, bounded.

## A movie's variables, by name (issue #216, 2026-10-07)

The bus gives bytes. This gives names: every ActionScript 1/2 variable that
has a place in memory is a game property on the Heap bus, called what a
script calls it - `_root.v`, `_root.hero.hp`, `_root.grid[3]`,
`_level2.score`, `_global.lives`. User-decided, 2026-10-07: the user asked
for a dialog of every variable with its type and address and a way to watch
one; it was built as chimera's own Add Game Properties with a DYNAMIC
property table (chimera docs/game-cores.md), ActionScript 1/2 first, and RAM
Search left alone.

Two exports, both JSON in the engine's table format:

- `GetGameProperties()`: `{"dynamic": true, "properties": [...]}` - the
  listing, made when the engine asks (the dialog opening, Refresh,
  `game.list()`);
- `GetGameProperty(name)`: one entry, or "" - where that variable is NOW,
  asked before every read and write, because a variable moves.

What has a place, and its type there:

| in the movie | listed as | |
|---|---|---|
| a number | `f64` | writable |
| a boolean | `bool` | writable |
| a string | `string`, `latin1` or `utf16le`, its length now | read-only: a string is shared and never changed in place |
| a clip's `_x`, `_y` | `s32`, in twips (20 to a pixel) | read-only: the position has caches behind it |
| a clip's `_currentframe` | `u16` | read-only |

Reached from: every level's clip tree (a child by its instance name, unless
a variable of that name hides it, as it would from a script), each clip's
own variables, objects and arrays those hold (to 12 deep, each object once
however many variables hold it), and `_global`. Not listed: a property with
a getter (it has no place, and nothing is called to ask), a property hidden
from enumeration, a name with a dot or a bracket in it, a value that lives
outside the small heap (a constant string in the program, a string over
about 230 KiB), `undefined` and `null` (no type to show; listed once they
hold something). `_root.$version` is listed because it is a real variable
of every movie.

THE RULE: asking changes nothing. The heap IS the machine, so the walk
(`core/src/chimera_vars.rs`, patch 0006) allocates nothing - names are spelt
into a buffer on the stack, the set of objects already seen is a table in
`.ldata.invis`, the JSON is written into `.ldata.invis` - and calls nothing
of the movie's. It does not use `child_by_name`, which allocates when a
removal is pending. To make that a measurement and not a claim, the guest's
allocator is wrapped by a counter (`variables::Counting`, itself in
invisible memory): `GetVariableListCost` is how many allocator calls the
last answer made.

Measured (tests/make-variables-swf.py, whose list is known from the script):

- 17 properties listed at frame 20, in 1903 bytes; allocator calls 0 of
  150696 made so far; the heap byte for byte what it was;
- the counter movie's `_root.v` is at the address the Heap gate's poke
  proved to be the variable;
- in the movie that makes a new variable every frame, `_root.v` is at three
  different addresses over 40 frames and is read right at each;
- a number written where the name points is where the movie goes on from;
- a version-6 movie's names fold case, a version-8 movie's do not.

Controls, both caught: a 24-byte `Vec` made and dropped inside the answer
(the count says 1 per answer, and the heap compares CHANGED - so the rule is
not pedantry); every offset reported 8 bytes on (values, same place,
followed and poked all fail; the poke kills the guest, which is what a poke
on the wrong eight bytes does).

Through the frontend: headless Chimera's Lua reads all of them by name
(`game.get("_root.o.inner.depth")`), `game.describe` shows the address
moving, `game.set("_root.v", 500)` is 501 a frame later, and a string or a
clip's `_x` refuses a set with the reason.

Gate: "ruffle variables gate", ten legs (run-wbx `--variables`,
`--variable NAME`, `--variable-frames K`, `--variable-poke W`): listed,
values, same place, followed, poked, free, undisturbed, absent, case, as3.

Not done: a clip's other built-ins (`_xscale`, `_rotation`, `_visible`,
`_alpha`); text field contents.

## ActionScript 3 variables too (issue #216, 2026-10-08; user-decided)

The same list, for a movie in ActionScript 3 (extern patch 0007, in
`chimera_vars.rs` beside the first half). Names start at `root`, the
document class's instance: `root.score`, `root.player.hp`, `root.grid[3]`,
`root.player.x`.

- **A variable is a slot** of its object, found through the object's vtable
  (`chimera_slots`, a new accessor on the script object: the trait's name,
  the slot's address, whether it is a constant), **whatever its namespace** -
  a `private var` is as much the game's state as a public one - or a
  **dynamic property** with a text or number name (`chimera_dynamic`).
  Getters and methods have no place and are not listed.
- **A number is four bytes or eight.** The player keeps a whole number as an
  `int` and any other as a double, and a variable goes from one to the other
  as its value does. The list says which it is now (`s32` or `f64`); a watch
  asks again by name before every read, so it follows.
- **An object on the stage** is listed where a variable first leads to it
  (`root.player`, which is what the game calls it), and under its instance
  name inside its parent otherwise. Each object once, to 12 deep.
- **The same two rules**: nothing is allocated, nothing is called. The trait
  map and the dynamic map are walked in place.
- **Names are exact**, as the language is (Chimera's dynamic tables are, since
  chimera 3e9d999).

Not listed: class (static) variables - nothing on the stage leads to them -
and whatever only a closure or a Dictionary keyed by objects holds. An
instance also has the private variables of the classes the player itself
writes in ActionScript (`root._needsSoftKeyboard`); they are real slots and
are listed.

Measured on tests/make-as3-variables-swf.py - a document class written out as
bytecode, since there is no compiler here - whose list is known from its
source: 10 properties at frame 20, allocator calls 0, the heap untouched;
`root.count` followed by name over 40 frames, one more each; 500 written
there and the movie traces 501, 502; the private `root.secret`, the dynamic
`root.inner.depth`, the instance's `x` and `currentFrame` each by name;
`root.COUNT` is not there. Seven legs in the variables gate (as3 listed,
followed, poked, named, absent, free, undisturbed) replace the one that said
an ActionScript 3 movie lists nothing.

Not verified: a real game (none was run), and the frontend's dialog on an
ActionScript 3 movie.

## 2026-10-14: the default bindings name keys Chimera sends

Left Shift, Left Control and Left Alt were on their left names alone; they are
on Shift and LeftShift, Ctrl and LeftCtrl, Alt and LeftAlt. Chimera hands a
key to the bindings under one name: the name Chimera gives it ("Number1", "Enter", "Backtick", "KeypadAdd") or else its own name ("Up"); and unless told otherwise it reads the left and right Shift, Ctrl
and Alt as one key each, "Shift", "Ctrl" and "Alt". A default binding to another name never fired,
so those controls shipped unbound on the keyboard. Checked on a virtual display: with 1,
Return, left Shift and Up held, Chimera reports Number1, Enter, Shift and Up.
Left and right names stay beside the merged one, for a setup with the merging
off.

## A movie that changes its frame rate (2026-10-15)

The owner's report: Corporate Climber played right, but its encode ran far
too fast. The SWF header says 24 frames a second and the game sets
`stage.frameRate` from ActionScript 3, which Flash Player obeys from the
next frame on. The core did not. It stepped the movie by the header's rate
and told the engine that rate, while ruffle resized the sound buffer to the
new one (it calls the audio backend's set_frame_rate whenever the rate
changes). A test movie of our own (`tests/make-frame-rate-swf.py`, 24 in the
header, 60 set in its first frame) measured: the engine told 24/1, one movie
frame per host frame, and 735 stereo samples a frame where a 24th of a
second is 1838. That is two fifths of the sound. Chimera's encoder, with the
sound in charge of the timing, keeps a video frame only when enough sound
has come, so it kept two in five and the file played 2.5 times too fast.

What the owner chose: follow the live rate, as Flash Player does.

- At the default (`fps` 0) each host frame is still one movie frame, and
  after a change it is a frame of the new length: the timers, the clock and
  `getTimer` move by it, the frame holds that much sound, and
  GetVsyncNumerator/Denominator report the new rate, which the engine reads
  after every shown frame. The window and an encode then both run at the
  game's real speed.
- With `fps` raised, the host frame stays and the movie frames are counted
  again from the last one that ran: the next is due one whole frame of the
  new rate after it.
- The sound is sized by the host frame it is mixed for, never by the
  player's call, so a change made in the middle of a frame does not change
  that frame's sound.

A movie that never changes its rate runs exactly as before: the same frame
length to the last bit, the same sound per frame, the same movie frames
(every existing test passes unchanged). A project recorded in a game that
does change its rate may go out of sync, because its timers now advance by
the new frame length.

Measured on the test movie, 48 frames at the default: rate 60/1 after the
first frame, 47 movie frames traced, 1838 + 47 x 735 = 36383 stereo
samples. At `fps` 120 for 120 frames: rate 120/1, 59 movie frames traced
(the old core ran 23, still at 24 a second), 368 samples a frame. Both run
in the gate's sub-frame leg, and both failed against the core from before
the change. The whole gate: 120/120 trace-identical, image 394/394 on both
renderers, state 30/30, sub-frame 13/13, every other leg passing, no
failures.

## A rebuilt renderer kept the old one alive (Corporate Climber, 2026-10-22)

The owner's Corporate Climber project stopped at frame 48775 with "the core
aborted. It said: memory allocation of 12800000 bytes failed". The log
(`minibox-diag.log` beside Chimera) showed it three times, each right after
the renderer was rebuilt for a load, and the sandbox's area for large blocks
full: 512 MiB, 80 MiB free, no free run longer than 11 MiB. The ordinary heap
(256 MiB) was full too, which is why small blocks had spilled into that area
and cut it into pieces.

The game alone does not need that much. Played straight to the end, without
a single load, it peaks at 354 MB of live Rust memory, the ordinary heap stays
under its limit and the large blocks reach 203 MB.

What filled it: a load in a new GL context makes the core build a new
renderer and drop the old one, but every wgpu object keeps its device alive,
and ruffle_core lets go of its old handles only when it draws them again. A
shape not drawn since the load, or a BitmapData that is garbage the collector
has not reached yet, kept the whole old device and what it owned. Measured
with a rebuild forced before each of 600 frames: 207 old devices still alive
at the end, held by 824 old textures from `register_bitmap` (384 of them the
same 261x15 bitmap, garbage waiting for collection) and about 600 old meshes;
35 MB more live memory than the run without rebuilds. Building and dropping a
renderer on its own leaks nothing (the same run with a spare renderer built
and dropped every frame is identical byte for byte), polling the old device
before dropping it changes nothing, and wgpu's `Device::destroy` only marks
the device invalid.

A full garbage collection after each rebuild did free it (60 MB below the
straight run, which carries garbage of its own), but it is not the fix: Flash
clears weak references (ActionScript 3 weak dictionaries and listeners) when
the collector runs, so collecting at a different time could change what a
movie does after a load, and a replay must not change.

Patch 0008 instead has a dropped renderer take back the GPU objects of every
texture and mesh it made. Each `Texture` and `Mesh` keeps them in a
`Releasable`; the backend keeps a weak list of what it issued (pruned when it
has doubled) and empties every live one when it is dropped. A handle that
outlives its renderer is an empty shell until its holder registers it again,
which every cache does first, on the render epoch. A use that slipped past
that check would panic with "a GPU object was used after the renderer that
made it was replaced" - where before it drew with another device's objects,
which wgpu also refuses. Nothing here allocates on the collector's heap, so
the collector runs exactly when it did.

With the fix, the 600 forced rebuilds leave 1.5 MB more live memory than the
straight run, flat after the first 150 frames, against 34.9 MB and climbing.

The new test is `engine:rebuild-frees` in `tests/run-frontend.sh`. A movie of
our own (`tests/make-shapes-swf.py`) shows a different shape on every one of
240 frames, each only once, and chimera-run plays it twice, drawing every
frame: once straight and once with a state loaded before every frame. The
size of a saved state is the guest's memory. Building a second renderer costs
about a megabyte once, so the test compares how much the state grows over the
last 120 frames: 0 KiB with the loads and 0 KiB without on the fixed core,
11,684 KiB with the loads on the owner's package (0b2b5dd), and 11,628 KiB
with the fix built but its release switched off.

On the GTX 1060 (Chimera 4fb2b73), Corporate Climber, 600 frames each drawn,
a state loaded before every frame: the state at frame 599 is 33,184 KiB
larger than the straight run's with the owner's package and 3,900 KiB smaller
with the fixed one. The last picture is the straight run's in both, the
straight pictures of the two packages are the same, and five rewinds to frame
2000 of a 3000-frame run end on the straight run's picture.

The core's test script, all of it, passes: 120/120 traces identical in the
sandbox, pictures 394/394 on both renderers, states 30/30, navigator 92/92,
audio 2/2, input 17/17, sub-frame 13/13. The frontend tests pass 6/6 and
Chimera's package contract tests 22/22.

On the GTX 1060, 3000 frames each drawn with a state loaded before every
frame: the state is 418, 429 and 442 MB at frames 1000, 2000 and 2999 with the
owner's package (and the ordinary heap ran full), and 373, 375 and 378 MB with
the fixed one; the last pictures are the same. The owner's package keeps
growing with every load, at about 12 MB a thousand loads here; the fixed one
grows 4 MB over the same 2000 frames. On llvmpipe the owner's package grows far less
per load (the state stays at 457-461 MB over 3000 loads from frame 47000), so
the GPU's own driver is where each kept renderer costs the most.

Not tested: the abort itself. It came at the end of the owner's TAStudio
session, which cannot be played again as it happened, and at the rate
measured it would take about 20,000 loads to reach. Also not tested: a movie
that draws through the paths named above as not covered (`beginBitmapFill`,
a displacement map, Pixel Bender, Stage3D) across a rebuild, which panicked
before and now panics with the message above.

## Corporate Climber ran out of room at frame 55836 (2026-10-23)

With the fix above (62db567), the owner's Corporate Climber project stopped
at frame 55836, every time: "memory allocation of 12800000 bytes failed".

This time nothing was kept that should have gone. A replay of the whole
movie on the GTX 1060 (Chimera 4fb2b73, every frame drawn, no state loaded)
stopped at the same click, there with "Failed to decode BitmapData: ...
OutOfMemory". States saved along the way show why. The sandbox gives the core
two places for its memory: the ordinary heap (256 MiB) and an area for large
blocks (512 MiB). The heap was full by frame 20000. From then on the C
library's allocator grew the heap inside the large-block area, in pieces it
never gives back, between large blocks that come and go (a 2000 by 1600
picture is one of 12.8 MB). The large-block area in use: 154 MiB at frame
10000, 211 at 20000, 209 at 30000, 255 at 40000, 240 at 48000, 277 at 52000
and 288 at 55000. At frame 55835 it had 224 MiB free, but no free run longer
than 31 MiB, and the click opens the "13th Floor" screen, which needs about
100 MiB of new pictures at once.

The fix gives the core 1 GiB of heap and 1 GiB for large blocks
(`memoryLayoutMiB` in waterbox.config, and run-wbx.c to match, so the tests
run the machine Chimera runs). The guest program is the same, byte for byte.
The sandbox only spends memory on the pages a movie touches: a whole state at
frame 55000 is 541 MB before and 539 MB after. With it the same replay plays
all 55848 frames of the movie: the heap reaches 315 MiB, and the large blocks
222 MiB by frame 55835 and 320 MiB after the click. The states each package
saved at frame 55000 give the same pictures 0, 1, 100, 400 and 834 frames
later.

The "Heap" bus is now 1 GiB long. Its offsets have not moved (they count from
the heap's start), and a variable on a heap that used to spill is now on the
bus. RAM Search keeps about a byte for every byte of a bus, so searching the
Heap costs about 1.1 GB while it is open, rather than about 290 MB.

The new test is `engine:big-movie` in `tests/run-frontend.sh`: a movie of our
own (`tests/make-bitmaps-swf.py`) keeps 20 pictures of 12.8 MB on the stage,
about 490 MiB of large blocks with the in-sandbox renderer, and must play all
30 frames. The old layout stops before the 15th picture ("memory allocation of
12800000 bytes failed", seen in the test with the old layout put back); the
new one holds 30 and stops by 35.

Tested: the core's test script, all of it (120/120 traces identical in the
sandbox, pictures 394/394 on both renderers, states 30/30, navigator 92/92,
audio 2/2, input 17/17, sub-frame 13/13, heap 6/6, variables 16/16, settings
19/19), the frontend tests 7/7, and Chimera's package contract tests 26/26.

Not tested: the owner's movie past frame 55848, where its input ends, and
Chimera's own window (the 1060 runs used chimera-run.exe, the same engine).

## The GL names a state holds (chimera#367, 2026-10-24)

miniBox's generator (96762cf, b7bc1a2) makes the guest keep the highest GL
name of each kind it has been given in its own memory, so every state holds
it, and tell the host where it is (GL_OP_NAME_MARKS). After a load Chimera
keeps every number up to those marks from new objects, which covers a state
taken by another process (a project opened again with its greenzone read
back from disk). This core keeps its generated files in the repository, so
`waterbox/generated/` was generated again: the guest half gains the marks,
and the host half the test runner uses answers the new opcode with nothing.
Gate: 120/120 and the sub-frame gate 13/13.

## Fonts the project holds (chimera#525, 2026-11-06; user-decided)

A Chinese Flash game showed no Chinese text. Flash draws much of its text with
the computer's own fonts, by name ("SimSun") or as `_sans`. The sandbox gives
the core no computer fonts, so a movie draws the same text on every machine,
and the one font Ruffle carries (a subset of Noto Sans) has no Chinese,
Japanese or Korean letters. Ruffle left such letters out.

The owner chose to have the person add the fonts, rather than ship a Chinese,
Japanese and Korean font in the package (15-20 MB more). A project gets a
"Fonts" slot (`.ttf`, `.otf`, `.ttc`, `.otc`). The project pins each file's
SHA-1, so a movie replays with the same fonts. In the guest
(`waterbox/guest/src/fonts.rs`):

- each face of each file is a device font under every family name the file
  gives it, in every language (a Chinese font is asked for by its English or
  its Chinese name), bold and italic as the file says;
- each regular face is added after Noto Sans to every default font (`_sans`,
  `_serif`, `_typewriter` and the Japanese ones). Text in those, or in a font
  nobody has, takes the letters Noto Sans lacks from the added fonts.

Ruffle used only the first default font it found (a TODO in `library.rs`).
Patch 0009 keeps every one, and its text set falls back from one to the next
for a letter the first does not have. Latin text still draws in Noto Sans.

Not done: a movie that names a font the project holds draws all its text in
that font. A letter that font lacks is not taken from Noto Sans. A real
Chinese font has the Latin letters, so this shows only with a font that has
not.

Tested: the core's test script, all of it (120/120 traces identical in the
sandbox, pictures 394/394, states 30/30, navigator 92/92, audio 2/2, input
17/17, sub-frame 13/13, heap 6/6, variables 16/16, settings 19/19, and the
new fonts leg 5/5, of which the core from before this change fails 2),
Chimera's package contract tests 24/24, and a test movie with Chinese text in `_sans`, in "SimSun" and in
a font nobody has, drawn through chimera-run with Windows' simsun.ttc in the
project: all three show the letters, and none without the font.

## 2026-12-11: the picture is read back on every frame (owner, 2026-12-11)

Decision (owner, 2026-12-11): the core always draws. All the drawing work,
the readback off the GL target included, runs on every frame, also one
nobody looks at; a frame not looked at skips only the copy into the picture
handed out.

**Why.** Chimera's Turbo seek runs frames with `SetRenderingEnabled(0)` and
stores savestates on the way, and TAStudio's state history compares them with
states stored after the same frames drawn. `chimera-run --check-turbo-states`
plays a movie both ways and compares the bytes. Until now the readback ran
only on drawn frames. It allocates on the guest's heap and makes GL calls into
the Mesa inside the core, so a run with frames not read back had its heap laid
out differently from one that read them back. On a 240-frame movie of
`tests/make-shapes-swf.py`, software renderer, the states at frames 100, 200
and 239 differed by 766,847, 677,226 and 753,033 bytes in 5,758 to 7,628
places, nearly all of them in the allocator (`mal`, `end.0`) and the pages of
the heap; the published package (61d5d58) gave the same. Ruffle can depend on
where its objects are (maps keyed by address), so this could even have made a
movie play differently after a seek, not only store other bytes (not seen).
The picture handed out (`Machine::video`, a heap `Vec`) and the drawing switch
(`Machine::rendering`) were in the state too.

The other way, declaring `video.drawEveryFrame` in `waterbox.config` so that
Chimera never turns drawing off, also passes the check (a test with the
published package, at about 5% more time on llvmpipe). It was not chosen: it
keeps the picture in every state and does the RGBA to BGRA copy on every
frame of a seek, where the change in the core does neither.

**What changed** (`waterbox/guest/src/lib.rs`):

- `FrameAdvance` reads the frame back on every frame and works out the
  picture's size from it on every frame.
- The picture is a static buffer in the guest's invisible section (in no
  savestate), as big as the largest stage the package declares (1920x1080);
  only a drawn frame copies into it. The drawing switch
  (`picture::NOT_DRAWN`) is an invisible static too. A bigger stage gets its
  buffer from the heap, on whichever frame first needs it, so only that movie's
  states hold its picture. (miniBox's `alloc_invisible` was tried first: it
  prints to stdout, and every trace test of the gate failed.) `core.wbx` is
  8.3 MB bigger, the package 11 KB.
- The id of the host GL context the renderer was built on (`GL_CONTEXT`,
  until now `Machine::gl_context`) is an invisible static (Chimera's GPU
  bridge decision, owner 2026-12-11). Chimera gives the core a new context
  with a new id after every load, so every state stored after a load held a
  different id. Out of the state, after a load in the same process it still
  holds the old id, and in a fresh process 0 with `StateLoaded` set: the
  renderer is rebuilt either way.
- `tests/run-frontend.sh` runs the check (`engine:turbo-states`).

**Measured** (jaffanator01, shared; `chimera-run`, 1200 frames of a
1200-frame shapes movie at 200x200, three runs each, before and after taken
one after the other; the load moved the times a lot, so each block gives its
load average):

| | before | after |
|---|---|---|
| software, Turbo (no frame drawn), load 90 to 120 | 6.27, 6.27, 6.43 s | 7.27, 7.31, 7.31 s |
| software, every frame drawn, load 90 to 120 | 7.19, 7.22, 7.30 s | 7.27, 7.42, 7.32 s |
| software, Turbo, load 400 (the final build) | 13.97, 14.01, 14.39 s | 15.75, 15.38, 15.74 s |
| software, every frame drawn, load 400 | 15.64, 15.75, 16.81 s | 16.06, 16.52, 16.35 s |
| opengl-hw on llvmpipe (`--gpu`), Turbo, load 400 | 16.79, 18.85, 17.47 s | 19.33, 19.96, 18.05 s |
| opengl-hw on llvmpipe, every frame drawn, load 400 | 19.60, 17.79, 18.96 s | 18.45, 18.87, 19.24 s |
| the check on software, frames 100, 200, 239 | differs at all three | the same at all three |
| a savestate at frame 1199, software, drawn | 24,974,820 bytes | 24,806,838 bytes |

About 5 of the seconds at the lower load are starting the core. A Turbo
seek now costs what play costs: on software about 0.8 ms more a frame at the
lower load, the readback. On the GPU bridge the readback was measured at
1.5 ms a frame on a GTX 1060 (2026-09-11 above); no real card was used now.
The check takes about 8 to 15 s (four runs of 239 frames).

**On opengl-hw (`--gpu`, llvmpipe, no real card) the check still differs**,
after this change and with Chimera 99aae0d5 (the GPU bridge gives the same
GL names after every load): 3 to 9 bytes in 2 to 5 places on the heap, no
symbol. Before this change it differed by about 662 KB, as on software, and
by the context id (`Machine::gl_context`). What is left is not the Turbo
seek: two runs that both draw every frame, in two processes, differ the same
way, by 21 bytes in 5 values. Each value is about 3e10 and moves between
runs; they look like a host clock in nanoseconds (about 30 s) that some GL
call answers through the bridge, but the call was not found. The check line
in `tests/run-frontend.sh` is therefore on the software renderer only.
(They were not a clock but the names of GL fences, and the check passes on
opengl-hw since 2026-12-12: see "2026-12-12: the turbo states check passes on
the GPU" at the end.)

**A load still rebuilds the renderer** on opengl-hw (`--gpu`, llvmpipe): a
straight run of 240 frames, a run with a state history and one rewind to
frame 150, and a fresh process loading the straight run's state of frame
150 end on the same picture at frame 239; the rewind and the fresh process
each rebuilt the renderer once. The `Heap` domain at the end differs by
about 960 bytes after a rebuild, the same as with the package from before
this change (961 and 964). `engine:rebuild-at-zero` and
`engine:rebuild-frees` (a load before every one of 240 frames, 240
rebuilds) pass.

**Broken on purpose.** With the buffer and the switch put back in ordinary
memory, the check fails at all three frames and names them:
161,649 bytes in `picture::STAGE` and `picture::NOT_DRAWN`.

**Tested:** `tests/run-frontend.sh` 8 of 8, `engine:turbo-states` included (with
the package from before this change: 7 of 8, `engine:turbo-states` failing);
Chimera's `test-packages`: 29 passed, 0 failed; `waterbox/run-gate.sh`:
every test passes but one, navigator 91 of 92: `avm2/audio_computespectrum`
ran past the gate's 60-second limit on the loaded machine (load average
400). Run alone it gives upstream's trace, in 70.0 s with this change and
68.9 s with the core from before it.

**Not proved.** The check was run on the `software` renderer only; on
`opengl-hw` the picture comes from a GPU outside the sandbox. Windows and
macOS were not run, and no real Flash game was played, only the test movies.

## 2026-12-12: the turbo states check passes on the GPU

The bytes that still differed on `opengl-hw` (`--gpu`) after the change
above were not a clock. They were the names of GL fences. Chimera's GPU
bridge names a fence `generation << 32 | slot + 1`, and it counted the
generations from a number taken from the process; Ruffle's renderer keeps
fence names in its memory, so every state held numbers that depended on the
process that stored it. Since Chimera 414da0c9 (miniBox 133ea2c6; Chimera's
docs/gpu-bridge.md, "What the bridge writes into a state is the machine's
own") the guest half of the bridge keeps the highest generation it was
handed among its name marks (`CHIMERA_GL_NAME_SYNC`), and the bridge counts
from 0 in a new session and from that mark after a load. A core gets this
only when its generated GL files are made again, and this core keeps them in
the repository (`waterbox/generated`).

**What changed:**

- `waterbox/generated/gl-bridge-guest.cpp` and `gl-bridge-ops.h` were made
  again with miniBox 133ea2c6's `source/gl/gen-gl-bridge.py` (the command in
  AGENTS.md). The guest keeps 13 name marks instead of 12, and its
  `glFenceSync` raises the fence mark. `gl-bridge-host.inc` came out the
  same. The length of miniBox's list of GL functions that the guest is built
  against went from 752 to 1275 (miniBox added the compatibility profile's
  functions on 2026-12-08). A guest built against a longer list than the
  Chimera running it does not use the bridge (miniBox's
  `source/gl/README.md`, "How a mismatch is caught"), so this package draws
  on the GPU only in a Chimera built since then. That was not tried.
- `tests/run-frontend.sh` has a new test, `engine:turbo-states-gpu`: the same
  check as `engine:turbo-states`, on `opengl-hw` with `--gpu`, at frames 100,
  200 and 239 of the shapes movie. It says SKIP when the machine gives the
  bridge no GL context.
- The workflow's frontend job installs Mesa's software OpenGL by name
  (`libegl-mesa0`, `libgl1-mesa-dri`), for the tests that run with `--gpu`.

**Measured** on jaffanator01 in the build container, Chimera 414da0c9,
llvmpipe from Mesa 25.2.8 (no real card), the 240-frame shapes movie on
`opengl-hw`, the package built from 8367776 with the files as they were
(before) and with the files made again (after), both against the same
miniBox:

| | before | after |
|---|---|---|
| `--gpu --check-turbo-states 100,200,239` | differs: 9, 3 and 3 bytes in 5, 2 and 2 places | the same at all three (13,272,504 bytes) |
| two straight runs in two processes, every frame drawn: bytes that differ in the states at frames 100 and 200 | 21 and 8 | 0 and 0 |
| a straight run against one with a state history (no load): `Heap` fingerprints at the end | 8 bytes differ | the same |
| a rewind to frame 150, and a fresh process loading the straight run's state of frame 150: the picture at frame 239 | the straight run's | the straight run's |
| the same two: `Heap` fingerprints at the end, against the straight run | 964 and 961 bytes differ | 956 and 959 bytes differ |

The `Heap` difference after a load is the renderer built again (one rebuild
each, as before). The check takes 10.6 to 12.5 s (four runs of 239 frames).

**Tested:** `tests/run-frontend.sh` 9 of 9 (with the package from before: 8
of 9, `engine:turbo-states-gpu` failing at frame 100 with 9 bytes in 5
places); Chimera's `test-packages`: 29 passed, 0 failed;
`waterbox/run-gate.sh`: every test passes (trace 120 of 120, image 394 of
394 with `opengl-hw` 197 of 197, state 30 of 30, navigator 92 of 92, and the
rest), in 7,678 s on a busy machine. The renderer's log shows no error in
any of the checks, and in each check run it was built again after each of
the three loads.

**Not proved.** No real card: llvmpipe only. Windows, macOS and aarch64 were
not run. No real Flash game, only the test movies. A Chimera older than
2026-12-08 was not tried with this package.

## Stale shader stand-in deletion and live-name GL bridge regeneration (2026-12-16)

Built against miniBox `c655054` and Chimera `fc46f70d` (PR #845), whose
bridge writes live OpenGL name bitsets in guest memory and returns deleted
names up to each kind's mark. Two updates complete this for Ruffle:

- `waterbox/gl-map.cpp`: `chimera_glDeleteShader` previously skipped
  sending stale names to the driver whenever `glIsShader(name)` returned
  false. Because Chimera's empty stand-in for a restored shader name in a
  fresh context is a program, `glIsProgram(name)` returns true while
  `glIsShader(name)` returns false; `chimera_glDeleteShader` now forwards
  stale names that satisfy either `glIsShader` or `glIsProgram` so Chimera
  frees the stand-in program and unmarked shader bit.
- `waterbox/generated/gl-bridge-guest.cpp`: regenerated from miniBox
  `c655054`'s `gen-gl-bridge.py` to emit `ChimeraGlNameMarksLive` and
  `chimera_gl_unmark*` tracking across delete calls (so dropped buffers,
  textures, and shaders are reclaimed instead of pushing high-water marks up
  across loads).

**Tested** on Linux x86-64 against Chimera `fc46f70d` (plus measurement
patch) and miniBox `c655054`:

- **NVIDIA GeForce GTX 1060 6GB, 100 chained savestate loads (30 drawn
  frames each) after frame 300 on two SWF movies (`opengl-hw`):** all seven
  active OpenGL name kinds stayed flat across loads (movie 1: `texture`
  160->6 and `buffer` 1127->76 from load 1 to 2, then flat at `texture=6`,
  `buffer=76`, `framebuffer=2`, `renderbuffer=2`, `sampler=24`,
  `vertexarray=1`, `program=43` through load 100, `reserveNames` mean
  0.060 ms / max 0.071 ms; movie 2: `texture` 135->11, `buffer` 3019->155,
  `program=43`, flat from load 50 to 100, `reserveNames` mean 0.063 ms /
  max 0.077 ms).
- **Pixel check (movie 1, post-load settle probe):** 0.00% of pixels
  differed across 20 drawn frames after load, and frames 1..4 matched the
  prior published package bit-for-bit.
- **Test scripts:** `test-packages` passed all 28 checks (0 failed);
  `tests/run-frontend.sh` passed 9 ok, 0 failed.

**Not proved.** The full `waterbox/run-gate.sh` script was not run locally
(GitHub Actions CI runs it on push); Windows, macOS, and aarch64 were not
run locally.
