Welcome to the config wiki page. This page should help to understand how to configure `vibe`.

# General config file

`~/.config/vibe-daemon/config.toml` contains the config `vibe-daemon` itself and has the following options:

```toml
[graphics_config]
# Decide which gpu vibe should prefer.
# Can be either "low-power" (often your integrated GPU) or "high-performance" (your external GPU)
power_preference = "low-power"

# Set backend which you'd like to use. Can be any of those entries with `pub const <NAME>`: https://docs.rs/wgpu/latest/wgpu/struct.Backends.html#implementations
# Note:
#  - It's recommended to let it be `VULKAN`
#  - Writing each letter CAPITALIZED is required!
backend = "VULKAN"
```

# Output config file format

### Location

Each output (monitor) has its own config file which can you find in `~/.config/vibe-daemon/output_configs/<output-name>.toml`.

### Format

Each output-config has the following structure:

```toml
# set to `false` if you don't want to have any shaders on the given output
enable = true

[[components]]
# now add as many components/shaders as you want. They will be rendered sequentially.
# See below for a list of components which you can copy+paste and tweak afterwards
```

## Components

A component is an animation/effect you can add to the `components` block of the config of the given output.
For example you can add the `Bars` component to let `vibe` render bars with audio visualizing and effects.

### Bars

Displays the frequency bars as in [cava]/[glava].
There are multiple variations of this (bars with different effects/how you can decorate them).

The general config looks as follows:

```toml

[components.Bars]
# set the maximum height for the bars.
# Examples:
#   - `1.0` means 100% (it will use your full monitor height for the bars)
#   - `0.25` means 25% of your full monitor height will be used for the bars
max_height = 0.75

# set the amount of bars you'd like to display
[components.Bars.audio_conf]
amount_bars = 60

# Set the frequency range (in Hz) which it should visualize.
[components.Bars.audio_conf.freq_range]
start = 50
end = 10000

# Set the bar sensitivity. Each should be within the range [0, 1].
# - `min`: The minimal changing rate for each bar. Especially interesting for very small changes.
#          If the bars are "jittering" too much in your opinion then you can decrease this value otherwise increase the value.
# - `max`: The maximal changing rate for each bar. Especially interesting for big changes (jump a high distance down or up).
#          If you want the bars to jump "slower", you can decrease this value, otherwise increase the value.
[components.Bars.audio_conf.sensitivity]
min = 0.05
max = 0.2
```

#### Bars - Color

Give each bar a solid color:

```toml
[components.Bars.variant]
# each value must be within the range 0-255
Color = [0, 255, 255, 255] # [red, green, blue, alpha]
```

#### Bars - Presence gradient

If the bar is relatively small, it will use the given `low_presence` color.
The higher the bar is, the more it will use `high_presence` instead.

```toml
[components.Bars.variant.PresenceGradient]
# each value must be within the range 0-255
high_presence = [255, 0, 0, 255] # [red, green, blue, alpha]
low_presence = [0, 0, 255, 255]  # [red, green, blue, alpha]
```

#### Bars - FragmentCode

This is for people who would like to decorate the bars by writing the fragment shader on their own :D
You can write the fragment shader in `wgsl` or `glsl`.
There are some variables which you can access:

- `wgsl`: https://github.com/TornaxO7/vibe/blob/main/vibe-renderer/src/components/bars/shaders/fragment_code_preamble.wgsl
- `glsl`: https://github.com/TornaxO7/vibe/blob/main/vibe-renderer/src/components/bars/shaders/fragment_code_preamble.glsl

Here's an example in `wgsl`:

```toml
[components.Bars.variant.FragmentCode]
Wgsl = """
@fragment
fn main(@builtin(position) pos: vec4<f32>) -> @location(0) vec4<f32> {
    var color = sin(vec3<f32>(2., 4., 8.) * iTime * .25) * .2 + .6;

    // apply gamma correction
    const GAMMA: f32 = 2.2;
    color.r = pow(color.r, GAMMA);
    color.g = pow(color.g, GAMMA);
    color.b = pow(color.b, GAMMA);
    return vec4<f32>(color, 1. - pos.y / iResolution.y);
}
"""
```

And here's an example in `glsl`:

```toml
[components.Bars.variant.FragmentCode]
Glsl = """
void main() {
    vec3 col = sin(vec3(2., 4., 8.) * iTime * .25) * .2 + .6;

    const float GAMMA = 2.2;
    col.r = pow(col.r, GAMMA);
    col.g = pow(col.g, GAMMA);
    col.b = pow(col.b, GAMMA);
    fragColor = vec4(col, 1. - gl_FragCoord.y / iResolution.y);
}
"""
```

### Fragment canvas

Create a component to write [shadertoy]-_like_ shaders.
If you want to use the shadertoy-shaders, you generally need to do the following things:

1. Replace the `void mainImage(...)` function _signature_ with `void main()`.
2. Replace `fragCoord` with `gl_FragCoord` and it should work.
3. Optional: Apply the gamma correction for "correct" color display (see below in the example glsl code on how to do that).

The config looks as follows:

```toml
# Set the length of the `freqs` buffer (aka. the amount of bars)
[components.FragmentCanvas.audio_conf]
amount_bars = 60

# Set the frequency range (in Hz) which it should visualize.
[components.FragmentCanvas.audio_conf.freq_range]
start = 50
end = 10000

# Set the bar sensitivity.
# - `min`: The minimal changing rate for each bar. Especially interesting for very small changes.
#          If the bars are "jittering" too much in your opinion then you can decrease this value otherwise increase the value.
# - `max`: The maximal changing rate for each bar. Especially interesting for big changes (jump a high distance down or up).
#          If you want the bars to jump "slower", you can decrease this value, otherwise increase the value.
[components.FragmentCanvas.audio_conf.sensitivity]
min = 0.05000000074505806
max = 0.20000000298023224
```

#### Fragment code

You can write them in `wgsl` or `glsl`.
Here are the global variables which you can access in your fragment shader:

- `wgsl`: https://github.com/TornaxO7/vibe/blob/main/vibe-renderer/src/components/fragment_canvas/fragment_preamble.wgsl
- `glsl`: https://github.com/TornaxO7/vibe/blob/main/vibe-renderer/src/components/fragment_canvas/fragment_preamble.glsl

Here's an example with `wgsl`:

```toml
[components.FragmentCanvas.fragment_code]
Wgsl = """
@fragment
fn main(@builtin(position) pos: vec4<f32>) -> @location(0) vec4<f32> {
    // create a black screen
    var color = vec3(0.);

    // apply gamma correction
    const GAMMA: f32 = 2.2;
    color.r = pow(color.r, GAMMA);
    color.g = pow(color.g, GAMMA);
    color.b = pow(color.b, GAMMA);
    return vec4<f32>(color, 1.);
}
"""
```

And here's an example with `glsl`:

```toml
Glsl = """
void main() {
    // also create a black screen...
    vec3 col = vec3(0.);

    // gamma correction
    const float GAMMA = 2.2;
    col.r = pow(col.r, GAMMA);
    col.g = pow(col.g, GAMMA);
    col.b = pow(col.b, GAMMA);
    fragColor = vec4(col, 1.);
}
"""
```

# Extra information

If you want to have a live-renderer to tweak around easier, just compile [shady-toy] with the following command: `cargo run --release --no-default-features --features=audio,resolution,time`.
`vibe` uses the same library as [shady-toy] and hence it should produce compatible shaders for `vibe`.

[glava]: https://github.com/jarcode-foss/glava
[cava]: https://github.com/karlstav/cava
