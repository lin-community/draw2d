# draw2d

Zero-dependency 2D software framebuffer, `@NoGC` raster primitives (`RGB565` / `RGBA8888` / `Mono1`), rectangle clipping, built-in 5x7 ASCII bitmap font renderer, and hosted `Canvas` + Netpbm PPM exporters for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **`@NoGC` Zero-Allocation Surface Views**:
  - `Surface565` (`MutSlice[U16]`): 16-bit `RGB565` LCD / SPI / DMA framebuffers with optional custom row stride.
  - `SurfaceRgba` (`MutSlice[U32]`): 32-bit `RGBA8888` (`0xRRGGBBAA`) software surfaces with straight-alpha Porter-Duff source-over compositing (`BlendPixel`, `BlendRect`, `BlitAlpha`).
  - `SurfaceMono` (`MutSlice[U8]`): 1-bit monochrome buffers supporting both **SSD1306 / SH1106 vertical 8-pixel page layout** (`MonoLayout.Ssd1306Page`) and **e-Paper / PBM horizontal MSB-first row layout** (`MonoLayout.RowMajor`), plus region inversion (`InvertPixel`, `InvertRect`).
- **`@NoGC` Color & Clipping Math**:
  - `Rgb888To565`, `Rgb565ToR` / `Rgb565ToG` / `Rgb565ToB`, `Rgba`, `Rgb`, `RgbaToR/G/B/A`, `AlphaBlendRgba`, `LerpRgb565`, `AlphaBlend565`.
  - `ClipRect` (`x, y, w, h`) with `Contains`, `ContainsRect`, and `Intersect`; all drawing operations strictly clip against both active `ClipRect` and underlying buffer capacity.
- **`@NoGC` 2D Raster Primitives & Built-in 5x7 ASCII Font**:
  - `Clear`, `ClearAll`, `SetPixel`, `GetPixel`, `HLine`, `VLine`, integer Bresenham `DrawLine`, `DrawRect`, `FillRect`, `DrawRoundedRect`, `FillRoundedRect`, midpoint `DrawCircle` & `FillCircle`, `DrawTriangle` & half-space `FillTriangle`, overlap-safe `Blit` / `BlitRegion` / `BlitKeyed`.
  - Full printable ASCII (`0x20..=0x7E`) 5x7 bitmap font (`DrawChar`, `DrawText`, `DrawTextWrapped`, `TextWidth`, `TextHeight`) with integer scaling (`1x`, `2x`, ...) and `\n` line wrapping.
- **`@NoGC` SDF Anti-Aliased Primitives, Glyph Mask Blending & Scaling (`SurfaceRgba` & `CanvasRgba`)**:
  - `DrawLineAA` (capsule SDF), `FillCircleAA`, `StrokeCircleAA` (ring SDF with gap-free 45° diagonals), `FillRoundedRectAA`, `StrokeRoundedRectAA`, `FillTriangleAA` (half-space signed edge distance).
  - `BlitAlphaMask` & `BlitAlphaMaskStride`: 8-bit grayscale coverage blending with exact integer rounding `(RgbaToA(color) * coverage + 127) / 255` for direct integration with `lin-community/font` 4x4 supersampled glyphs.
  - `BlitScaledNearest` (crisp integer-ratio pixel art scaling with a fast `2x` path) & `BlitScaledBilinear` (smooth premultiplied-alpha-safe filtering).
- **Hosted Convenience Canvases & PPM Snapshots**:
  - `CanvasRgba` and `Canvas565` wrappers with `ToPpmP3()` (ASCII) and `ToPpmP6()` (binary) Netpbm exporters for visual debugging and golden snapshot tests.
  - `Pixels()` returns an independent snapshot copy of the canvas pixel buffer; mutating the returned list never affects the canvas, and later canvas edits never alter previously returned snapshots.

## Installation

```toml
[dependencies]
"lin-community/draw2d" = "0.2.1"
```

```bash
lin fetch
```

## Usage

### Hosted App (`CanvasRgba` + PPM Export)

```lin
import draw2d

pub fun Main() -> I64 {
	var canvas = draw2d.CanvasRgba.NewFilled(120, 64, draw2d.Rgb(15, 23, 42))
	canvas.FillRoundedRect(6, 6, 108, 52, 6, draw2d.Rgb(30, 41, 59))
	canvas.DrawRoundedRect(6, 6, 108, 52, 6, draw2d.COLOR_CYAN)
	canvas.FillCircle(26, 32, 12, draw2d.COLOR_GREEN)
	canvas.DrawText(46, 22, "draw2d\nv0.1.0", draw2d.COLOR_WHITE, 1)

	let ppm = canvas.ToPpmP3()
	Println("Rendered PPM length: " + I64ToString(ppm.Len()))
	0
}
```

### Bare-Metal `@NoGC` Firmware (`Surface565` / `SurfaceMono`)

```lin
import draw2d

@NoGC
pub fun RenderOledFrame() -> U8 {
	// 128x64 SSD1306 OLED = 8 pages * 128 columns = 1024 bytes on stack/static storage
	var vram: Array[U8, 1024] = Array.Zero()
	let buf = unsafe { draw2d.MutSlice[U8].FromRaw(vram.AsPtr(), vram.Len()) }
	var oled = draw2d.SurfaceMono.New(buf, 128, 64)

	oled.Clear(false)
	oled.DrawRoundedRect(0, 0, 128, 64, 4, true)
	oled.DrawText(8, 8, "LIN @NoGC\nSSD1306 READY", true, 1)
	vram.Get(0) ?? 0u8
}
```

See [examples/pocket_ui.lin](examples/pocket_ui.lin) for a full 480×800 handheld UI frame combining `*AA` primitives, `BlitAlphaMask`, and 2× nearest-neighbor pixel screen scaling.

## Desktop & AI Best Practices

- **Prefer `*AA` primitives for desktop UI**: Use `FillRoundedRectAA`, `StrokeRoundedRectAA`, `FillCircleAA`, `StrokeCircleAA`, `DrawLineAA`, and `FillTriangleAA` instead of stacking integer `DrawCircle` / `DrawLine` outlines. They eliminate stair-stepping and 45° diagonal gaps while remaining `@NoGC` (`0 B/op`).
- **Use `BlitAlphaMask` with `lin-community/font`**: For crisp CJK and vector typography, rasterize 4×4 supersampled grayscale glyph masks with `lin-community/font` and blend them onto `SurfaceRgba` / `CanvasRgba` via `BlitAlphaMask` or `BlitAlphaMaskStride`. Reserve the built-in 5×7 font for bare-metal OLEDs and tiny debug HUDs.
- **Enable HiDPI / DPI-Aware windows on Windows & macOS**: When presenting a `draw2d` software framebuffer through SDL3/desktop backends, enable Windows DPI-Awareness and pass `SDL_WINDOW_HIGH_PIXEL_DENSITY` so Windows does not bitmap-blur the rendered UI. Scale sharp retro pixel screens with `BlitScaledNearest` and smooth artwork/avatars with `BlitScaledBilinear`.

## License

Apache-2.0
