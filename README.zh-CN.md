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
  - `BlitScaledNearest`（锐利整数倍像素屏缩放，内置 `2x` 快路径及 16.16 定点非整数缩放）与 `BlitScaledBilinear`（16.16 定点可分离滑动列平滑双线性滤波，兼顾半透明 Alpha 无黑边）。
  - `BoxBlur` 与 `BoxBlurRect`（`@NoGC` O(1)/像素可分离水平+垂直滑动窗口盒式模糊，`SurfaceRgba` 零分配复用调用方 `MutSlice[U32]` 缓冲，`CanvasRgba` 提供便捷宿主封装）。
- **三档 SIMD 填充/拷贝与比特精确 `F32x4` Porter-Duff `SrcOver`**：
  - `U8x32`（x86_64 AVX2）+ 64 字节展开 `U8x16`（NEON / SSE4.2 / WASM32）+ 标量回退。
  - 4 像素硬件 `F32x4.Fma` 直通 Alpha `SrcOver`（覆盖 `BlendRect`、`BlitAlpha`、`BlitRgbaBuffer`、`BlitAlphaMask` 与半透明 `*AA` 图元）——在全部 16,777,216 组 `(s, d, a)` 组合上与 `Div255Fast` 零误差比特一致。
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

## 性能基准（Apple M6，`Lin 0.22.0-rc.1 --opt speed`）

于 Apple M6（`aarch64-macos`，`Lin 0.22.0-rc.1 --opt speed`，100% `@NoGC`，输出与标量零误差比特一致）同机前后对比实测：

| 测试项 | `v0.2.4`（优化前） | `v0.3.0`（优化后） | 吞吐（`v0.3.0`） | 加速比 |
| :--- | ---: | ---: | ---: | ---: |
| `BlitAlpha 256×256`（逐像素变 Alpha） | `1080.7 µs` | `86.9 µs` | `3.02 GB/s` | **12.4×** |
| `BlitAlphaMask 256×256`（8 位字形掩码） | `1342.4 µs` | `123.6 µs` | `2.12 GB/s` | **10.9×** |
| `FillCircleAA r=120`（alpha=160） | `671.4 µs` | `94.8 µs` | - | **7.1×** |
| `BlitRgbaBuffer Alpha 256×256`（变 Alpha） | `383.5 µs` | `87.5 µs` | `3.00 GB/s` | **4.4×** |
| `BlendRect 512×512`（常量 SrcOver） | `757.2 µs` | `241.2 µs` | `4.35 GB/s` | **3.14×** |
| `FillRect 512×512`（64B 展开 `U8x16`） | `28.58 µs` | `14.34 µs` | `73.1 GB/s` | **2.0×** |
| `BlitScaledBilinear 256→512` | `3887.3 µs` | `2114.9 µs` | `0.50 GB/s` | **1.84×** |
| `DrawLineAA 64× 对角线 800×600` | `10093.6 µs` | `9381.9 µs` | - | **1.08×** |

## 已知限制

- 在无原生 AVX2 的 ARM64 平台上，`U8x32` 自动走成对 128-bit NEON 向量路径。
- 暂不提供预乘 Alpha 模式、旋转/仿射 blit 或任意路径填充器。

## 许可证

Apache-2.0
