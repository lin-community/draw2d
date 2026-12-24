# draw2d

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

## 许可证

Apache-2.0
