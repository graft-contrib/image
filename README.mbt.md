# image

English | [简体中文](README.zh-CN.md)

Raster image codecs (PNG, JPEG, QOI), resampling, quantization, and OKLCH color extraction across `native`, `wasm-gc`, and `js`. Core APIs work with pure MoonBit; optional Graft subpackages add typed pixel pipelines, budgeted codec traits, and compile-time unrolled convolution kernels.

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
| `graft-contrib/image` | Unified `decode`, `decode_local`, `encode`, `detect_format`, and `decode_dimensions` (`mbt_compat = "strict"`). |
| `graft-contrib/image/core` | `Image` buffer, `PixelFormat`, `ImageFormat`, `ImageError`, and pixel conversions. |
| `graft-contrib/image/png` | RFC 2083 PNG encoder, decoder, and header dimension reader. |
| `graft-contrib/image/jpeg` | Baseline (`SOF0`) and progressive (`SOF2`) JPEG decoder and dimension reader. |
| `graft-contrib/image/qoi` | QOI v1 encoder, decoder, and dimension reader. |
| `graft-contrib/image/ops` | Resampling filters, effects, median-cut quantization, dithering, and palette extraction. |
| `graft-contrib/image/pixel` | Typed `TypedImage[Fmt]`, checked channel/dimension/radius helpers, and ambient `BorderMode` / `DecodeBudget`. |
| `graft-contrib/image/pixel/format` | `PixelFormat` and `ImageCodec` traits for `Rgba8`, `Rgb8`, `Gray8`, `RgbaF32`, `PremulRgba8`, PNG, QOI, and PPM. |
| `graft-contrib/image/plugin` | Compile-time validated `#@image.kernel(...)` 2D convolution kernel macro. |

## Usage

### Convolution Kernels

Importing `graft-contrib/image` in `moon.pkg` automatically exports `#@image.kernel` via `export_macros = "./plugin"`. To bind only the macro plugin explicitly in `graft.pkg`:

```
uses {
  "graft-contrib/image/plugin" @image,
}
```

Declare a 2D kernel with `#@image.kernel(...)` to validate odd dimensions at compile time, prune zero-weight taps, and unroll the pass:

```gmbt
#@image.kernel(
  rows=[[1, 2, 1], [2, 4, 2], [1, 2, 1]],
  divisor=16,
  normalize=true
)
pub(all) struct Gaussian3x3 {}

fn blur_rgba(img : @core.Image) -> Bytes {
  // Gaussian3x3::weight_sum() == 16, Gaussian3x3::nonzero_taps() == 9
  Gaussian3x3::apply_rgba8(img.width, img.height, img.data)
}
```

### Typed Pixels

`image/pixel` tracks pixel layout in `TypedImage[Fmt]`, verifies channel arity and kernel radius at compile time, and threads `BorderMode` through `using`/`given`:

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

`image/pixel/format` provides typed codec options/headers and enforces an ambient `DecodeBudget` before decompressing:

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

`graft-contrib/image` and its core codec/ops subpackages enforce `mbt_compat = "strict"` and work directly in standard `.mbt` with zero Graft dependency:

```mbt nocheck
///|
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
