# image

[English](README.md) | 简体中文

光栅图像编解码（PNG、JPEG、QOI）、重采样、色彩量化与 OKLCH 主色提取库，兼容 `native`、`wasm-gc` 和 `js`。核心包可直接用于纯 MoonBit；可选 Graft 子包提供类型化像素管线、带解码预算的 codec trait 以及编译期展开的二维卷积核宏。

## Contents

- [Install](#install)
- [Packages](#packages)
- [Usage](#usage)
  - [Convolution Kernels](#convolution-kernels)
  - [Typed Pixels](#typed-pixels)
  - [Budgeted Codecs](#budgeted-codecs)
- [Pure MoonBit](#pure-moonbit)
- [License](#license)

## Install

```bash
moon add graft-contrib/image
```

## Packages

| Package | Role |
|---|---|
| `graft-contrib/image` | 统一的 `decode`、`decode_local`、`encode`、`detect_format` 与 `decode_dimensions` 入口（`mbt_compat = "strict"`）。 |
| `graft-contrib/image/core` | `Image` 缓冲区、`PixelFormat`、`ImageFormat`、`ImageError` 与像素格式转换。 |
| `graft-contrib/image/png` | RFC 2083 PNG 编解码器与头部尺寸读取。 |
| `graft-contrib/image/jpeg` | Baseline（`SOF0`）与 Progressive（`SOF2`）JPEG 解码器及尺寸读取。 |
| `graft-contrib/image/qoi` | QOI v1 编解码器与尺寸读取。 |
| `graft-contrib/image/ops` | 重采样滤波、图像滤镜、中位切分量化、抖动与调色板提取。 |
| `graft-contrib/image/pixel` | 类型化 `TypedImage[Fmt]`、编译期通道/尺寸/半径校验以及隐式 `BorderMode` / `DecodeBudget`。 |
| `graft-contrib/image/pixel/format` | 面向 `Rgba8`、`Rgb8`、`Gray8`、`RgbaF32`、`PremulRgba8` 及 PNG/QOI/PPM 的 `PixelFormat` 与 `ImageCodec` trait。 |
| `graft-contrib/image/plugin` | 编译期校验的 `#@image.kernel(...)` 二维卷积核宏。 |

## Usage

### Convolution Kernels

在 `moon.pkg` 中导入 `graft-contrib/image` 即通过 `export_macros = "./plugin"` 自动导出 `#@image.kernel`。如需在 `graft.pkg` 中显式仅绑定宏插件：

```
uses {
  "graft-contrib/image/plugin" @image,
}
```

用 `#@image.kernel(...)` 声明二维卷积核，在编译期校验奇数尺寸、剔除零权重采样点并静态展开循环：

```gmbt
#@image.kernel(
  rows=[[1, 2, 1], [2, 4, 2], [1, 2, 1]],
  divisor=16,
  normalize=true
)
pub(all) struct Gaussian3x3 {}

fn blur_rgba(img : @core.Image) -> Bytes {
  // Gaussian3x3::weight_sum() == 16，Gaussian3x3::nonzero_taps() == 9
  Gaussian3x3::apply_rgba8(img.width, img.height, img.data)
}
```

### Typed Pixels

`image/pixel` 通过 `TypedImage[Fmt]` 在类型层面追踪像素格式，在编译期校验通道数与卷积半径，并通过 `using`/`given` 隐式传递 `BorderMode`：

```gmbt
fn process_pixels() -> @pixel.TypedImage[@pixel.Gray8] raise @core.ImageError {
  given _border : @pixel.BorderMode = @pixel.BorderMode::Clamp
  let rgba = @pixel.filled[@pixel.Rgba8](
    16,
    16,
    #(r = b'\xC8', g = b'\x64', b = b'\x32', a = b'\xFF'),
  )
  let checked = @pixel.assert_channels[@pixel.Rgba8, 4](rgba)
  let blurred = @pixel.convolve[@pixel.Rgba8, 1](checked, @pixel.KernelKind::Gaussian)
  @pixel.convert[@pixel.Rgba8, @pixel.Gray8](blurred)
}
```

### Budgeted Codecs

`image/pixel/format` 提供类型化的编解码选项与头部结构，并在解压前检查隐式 `DecodeBudget`：

```gmbt
fn roundtrip_png(img : @core.Image) -> @core.Image raise @core.ImageError {
  let codec = @format.PngCodec::{}
  let opts : @format.CodecOptions[@format.PngCodec] = {
    compress: true,
    worker_local: true,
  }
  let bytes = @format.codec_encode(codec, img, opts)
  let _hdr : @format.CodecHeader[@format.PngCodec] = @format.codec_inspect(
    codec,
    bytes,
  )
  given _budget : @pixel.DecodeBudget = @pixel.DecodeBudget::limited(
    1024,
    1024,
    4_194_304L,
  )
  @format.codec_decode_budgeted(codec, bytes, opts)
}
```

## Pure MoonBit

`graft-contrib/image` 及其核心编解码与处理子包均启用了 `mbt_compat = "strict"`，可直接在标准 `.mbt` 中使用，零 Graft 依赖：

```mbt
fn encode_and_resize() -> (@core.Image, (Int32, Int32)?) raise @core.ImageError {
  let pixels = Bytes::make(4 * 4 * 4, b'\xFF')
  let img = @core.Image::new(4, 4, Rgba8, pixels)
  let png = @image.encode(img, Png)
  let dims = @image.decode_dimensions(png) // Some((4, 4))
  let decoded = @image.decode(png)
  let small = @ops.resize(decoded, 2, 2, filter=Bilinear)
  (small, dims)
}
```

## License

Apache-2.0. See [LICENSE](LICENSE).
