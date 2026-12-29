# draw2d

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的零依赖 2D 软件帧缓冲库，提供 `@NoGC` 光栅图元（`RGB565` / `RGBA8888` / `Mono1`）、矩形裁剪、内置 5x7 ASCII 位图字体渲染器以及宿主侧 `Canvas` 与 Netpbm PPM 导出工具。

## 功能特性

- **`@NoGC` 零分配表面视图**：
  - `Surface565`（`MutSlice[U16]`）：16 位 `RGB565` LCD / SPI / DMA 帧缓冲，支持可选自定义行步幅。
  - `SurfaceRgba`（`MutSlice[U32]`）：32 位 `RGBA8888`（`0xRRGGBBAA`）软件表面，支持直通 Alpha 的 Porter-Duff source-over 混合（`BlendPixel`、`BlendRect`、`BlitAlpha`）。
  - `SurfaceMono`（`MutSlice[U8]`）：1 位单色缓冲，同时支持 **SSD1306 / SH1106 垂直 8 像素页布局**（`MonoLayout.Ssd1306Page`）与 **电子纸 / PBM 水平 MSB 优先行布局**（`MonoLayout.RowMajor`），以及区域反色（`InvertPixel`、`InvertRect`）。
- **`@NoGC` 色彩与裁剪数学**：
  - `Rgb888To565`、`Rgb565ToR` / `Rgb565ToG` / `Rgb565ToB`、`Rgba`、`Rgb`、`RgbaToR/G/B/A`、`AlphaBlendRgba`、`LerpRgb565`、`AlphaBlend565`。
  - `ClipRect`（`x, y, w, h`），提供 `Contains`、`ContainsRect` 与 `Intersect`；所有绘制操作均严格裁剪至当前活动 `ClipRect` 与底层缓冲区容量范围内。
- **`@NoGC` 2D 光栅图元与内置 5x7 ASCII 字体**：
  - `Clear`、`ClearAll`、`SetPixel`、`GetPixel`、`HLine`、`VLine`、整数 Bresenham `DrawLine`、`DrawRect`、`FillRect`、`DrawRoundedRect`、`FillRoundedRect`、中点法 `DrawCircle` 与 `FillCircle`、`DrawTriangle` 与半空间法 `FillTriangle`、重叠安全 `Blit` / `BlitRegion` / `BlitKeyed`。
  - 完整可打印 ASCII（`0x20..=0x7E`）5x7 位图字体（`DrawChar`、`DrawText`、`DrawTextWrapped`、`TextWidth`、`TextHeight`），支持整数缩放（`1x`、`2x` 等）与 `\n` 换行。
- **`@NoGC` SDF 抗锯齿原语、灰度字形混合与像素屏缩放（`SurfaceRgba` & `CanvasRgba`）**：
  - `DrawLineAA`（紧致每行扫描区间胶囊 SDF）、`FillCircleAA`、`StrokeCircleAA`（圆环 SDF，彻底消除 45° 斜向缺像素）、`FillRoundedRectAA`、`StrokeRoundedRectAA`、`FillTriangleAA`（半空间有向边距离）。
  - `BlitRgbaBuffer`（支持自定义 stride 的 `Slice[U32]` 零拷贝 blit，支持 SIMD 不透明拷贝与零除法 SWAR 直通 Alpha 混合及自重叠安全）。
  - `BlitAlphaMask` 与 `BlitAlphaMaskStride`：8 位灰度覆盖率混合，采用精确零除法整数舍入 `(RgbaToA(color) * coverage + 127) / 255`，可直连 `lin-community/font` 4×4 超采样字形。
  - `BlitScaledNearest`（锐利整数倍像素屏缩放，内置 `2x` 快路径及 16.16 定点非整数缩放）与 `BlitScaledBilinear`（16.16 定点平滑双线性滤波，兼顾半透明 Alpha 无黑边）。
- **三档 SIMD 填充与拷贝**：
  - `U8x32`（x86_64 AVX2）+ `U8x16`（NEON / SSE4.2 / WASM32）+ 标量回退，采用栈数组 + `Load`（规避 ARM64 `U8x16.New` 问题），完整支持非对齐尾部。
- **宿主便捷画布与 PPM 快照导出**：
  - `CanvasRgba` 与 `Canvas565` 封装提供 `ToPpmP3()`（ASCII）与 `ToPpmP6()`（二进制）Netpbm 导出器，便于可视化调试与黄金快照测试。
  - `Pixels()` 返回画布像素缓冲的独立快照副本；修改返回列表不会影响画布，后续画布编辑也不会改动先前返回的快照。

## 安装

使用 Lin 包管理器添加依赖并拉取：

```bash
lin add lin-community/draw2d
lin fetch
```

## 使用示例

### 宿主应用（`CanvasRgba` + PPM 导出）

```lin
import draw2d

pub fun Main() -> I64 {
	var canvas = draw2d.CanvasRgba.NewFilled(120, 64, draw2d.Rgb(15, 23, 42))
	canvas.FillRoundedRect(6, 6, 108, 52, 6, draw2d.Rgb(30, 41, 59))
	canvas.DrawRoundedRect(6, 6, 108, 52, 6, draw2d.COLOR_CYAN)
	canvas.FillCircle(26, 32, 12, draw2d.COLOR_GREEN)
	canvas.DrawText(46, 22, "draw2d\nSSD1306", draw2d.COLOR_WHITE, 1)

	let ppm = canvas.ToPpmP3()
	Println("Rendered PPM length: " + I64ToString(ppm.Len()))
	0
}
```

### 裸机 `@NoGC` 固件（`Surface565` / `SurfaceMono`）

```lin
import draw2d

@NoGC
pub fun RenderOledFrame() -> U8 {
	// 128x64 SSD1306 OLED = 8 页 * 128 列 = 1024 字节（栈/静态存储）
	var vram: Array[U8, 1024] = Array.Zero()
	let buf = unsafe { draw2d.MutSlice[U8].FromRaw(vram.AsPtr(), vram.Len()) }
	var oled = draw2d.SurfaceMono.New(buf, 128, 64)

	oled.Clear(false)
	oled.DrawRoundedRect(0, 0, 128, 64, 4, true)
	oled.DrawText(8, 8, "LIN @NoGC\nSSD1306 READY", true, 1)
	vram.Get(0) ?? 0u8
}
```

完整 480×800 掌机 UI 示例见 [examples/pocket_ui.lin](examples/pocket_ui.lin)（涵盖 `*AA` 抗锯齿外壳/按钮/喇叭斜杠、`BlitAlphaMask` 与 2× 最近邻像素屏缩放）。

## 桌面端与 AI 最佳实践

- **桌面 UI 优先使用 `*AA` 原语**：请优先调用 `FillRoundedRectAA`、`StrokeRoundedRectAA`、`FillCircleAA`、`StrokeCircleAA`、`DrawLineAA`、`FillTriangleAA`，避免叠画两圈整数 `DrawCircle` 或 `DrawLine` 产生 45° 锯齿与缺口；所有 `*AA` 原语均为 `@NoGC`（`0 B/op`）。
- **搭配 `lin-community/font` 使用 `BlitAlphaMask`**：渲染中文或矢量抗锯齿文字时，使用 `lin-community/font` 生成 4×4 超采样灰度字形掩码，再通过 `BlitAlphaMask` / `BlitAlphaMaskStride` 合成至 `SurfaceRgba` 或 `CanvasRgba`；内置 5×7 点阵仅推荐用于裸机 OLED 或极简调试 HUD。
- **Windows / 桌面窗口开启 HiDPI / DPI-Aware**：在 Windows 桌面后端展示 `draw2d` 软件帧缓冲时，请务必开启 Windows DPI-Aware（如 SDL3 的 `SDL_WINDOW_HIGH_PIXEL_DENSITY`），防止系统位图拉伸导致文字和线条发糊。复古像素游戏画面使用 `BlitScaledNearest` 做整数倍锐利放大，头像或背景使用 `BlitScaledBilinear` 平滑缩放。

## 性能基线

基于 `lin bench . --samples 5 --time 200ms`（Lin `0.21.3`，`aarch64-macos`，全部基准均为 `0 B / 0 allocs/op`）实测。通过 `@file:When` 拆分为 `src/simd_fill_x64.lin` 与 `src/simd_fill_other.lin` 后，非 `X86_64` 平台直接执行与 `0.2.1` 完全一致的 `U8x16` `FillPat16Ptr` / `CopyBytesPtrSimd` 循环，零 `U8x32` 与 `BuildTarget.ARCH`/`cpu.Has` 分支开销。

> 负载说明：本次拆分后串行复测窗口内，未改动的对照组整体偏慢约 19%–46%（如 `BenchPpmP6ExportReuse` 8.1 µs → 12.2 µs、`BenchDrawLineAADiagonal800` 9.6 ms → 14.0 ms）；新增基准括号内同步保留此前空闲窗口实测值供参考。

| 基准测试 | `0.2.1` Before | `0.2.2` After（复测） | 吞吐（`0.2.2`） |
| :--- | ---: | ---: | ---: |
| `BenchFillRectRgba512` | 20.7 µs | 26.9 µs | 36.33 GB/s |
| `BenchClearRgba800x480` | 35.7 µs | 40.3 µs | 35.50 GB/s |
| `BenchBlitOpaque256` | 6.8 µs | 8.0 µs | 30.47 GB/s |
| `BenchPocketUiFrame480x800` | 1.1 ms | 1.3 ms | - |
| `BenchPathStrokeRgba` | 19.9 µs | 23.4 µs | - |
| `BenchPpmP6ExportReuse` | 10.7 µs | 12.2 µs *(此前 8.1 µs)* | 960.8 MB/s |
| `BenchDrawLineAADiagonal800` *(新增)* | - | 14.0 ms *(空闲 9.6 ms)* | - |
| `BenchBlendRectAlpha512` *(新增)* | - | 1.2 ms *(空闲 881.4 µs)* | 808.9 MB/s |
| `BenchBlitRgbaBufferAlpha256` *(新增)* | - | 828.0 µs *(空闲 621.4 µs)* | 302.0 MB/s |
| `BenchBlitScaledBilinear256to512` *(新增)* | - | 9.1 ms *(空闲 5.9 ms)* | 110.1 MB/s |

## 已知限制

- 在无原生 AVX2 的 ARM64 平台上，`U8x32` 自动走成对 128-bit NEON 向量路径。
- 暂不提供预乘 Alpha 模式、旋转/仿射 blit 或任意路径填充器。

## 许可证

Apache-2.0
