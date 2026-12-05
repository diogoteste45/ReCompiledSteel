# Opt-in Vulkan optimizations

The **Zandatsu optimizations** setting is saved with the game's other graphics
settings. It defaults to off. The reference is [Zandatsu at 0d98d11](https://github.com/dfdx047/Zandatsu/tree/0d98d11)
and its ReNUT patches.

| Reference | ReCompiledSteel behavior |
|---|---|
| ReNUT 0027, fold full-target clears | Converts a queued clear to attachment `loadOp=CLEAR` when the clear covers the whole Vulkan rendering area. Partial or mid-pass clears keep their original commands. |
| Plume redundant render state filtering | Reuses an unchanged graphics pipeline inside a game render pass. The next pass starts with no cached binding. |
| Upload overhead | Reuses the zero-filled vertex stream within a frame. Each draw keeps its own geometry and shader constants. |
| ReNUT 0040, mailbox when vsync is off | The renderer already prefers mailbox before immediate presentation. |
| ReNUT 0019 / 0067, upscaling / interpolation | FSR 1.0 and compute frame interpolation have separate settings. Frame interpolation samples successive rendered frames without running game simulation an extra time. |
| ReNUT 0047, omit depth attachments for post passes | The depth attachment is part of this renderer's pipeline and resolve model. It needs separate depth-free pipelines and pass classification before enabling. |
| ReNUT 0020 / 0028, compact texture layouts | Shaders from XenosRecomp target globally indexed texture heaps. Porting this requires regenerating shaders and changing descriptor indexing together. |
| ReNUT 0050 / 0051 / 0055, Mali texture compression and pipeline policy | These require driver feature probes and targeted validation on Mali. |
| ReNUT 0042 / 0043 / 0045, display pacing and Android performance hints | These need separate Android display and performance-hint integration. Midpoint presentation currently uses the measured render cadence and swapchain availability. |
| Game-specific CPU dispatch, shadow and menu hacks | These patch Metal Gear Rising's own job dispatcher, shaders, or UI code. Their guest addresses and assumptions do not apply to Real Steel. |
