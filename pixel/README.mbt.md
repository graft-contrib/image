# image/pixel

Graft helpers for typed pixel buffers (`TypedImage[Fmt]`), compile-time channel/dimension/radius checks, channel rows, and convolution/resampling pipelines over `graft-contrib/image`.

- Format markers (`Rgba8`, `Rgb8`, `Gray8`, `RgbaF32`, `PremulRgba8`) paired with `image/pixel/format` traits.
- Checked channel arity (`assert_channels`), image dimensions (`assert_dims`), and kernel radius (`convolve`).
- Typed operations (`filled`, `from_pixels`, `convert`, `map_pixels`, `blend_with`, `convolve`, `resample`) with ambient `BorderMode`, `ResampleFilter`, `DecodeBudget`, and `ColorSpace`.

## Usage

```gmbt
fn to_grayscale_blur() -> @pixel.TypedImage[@pixel.Gray8] raise @core.ImageError {
  given _border : @pixel.BorderMode = @pixel.BorderMode::Clamp
  let img = @pixel.filled[@pixel.Rgba8](
    8,
    8,
    #(r = b'\xC8', g = b'\x64', b = b'\x32', a = b'\xFF'),
  )
  let checked = @pixel.assert_channels[@pixel.Rgba8, 4](img)
  let blurred = @pixel.convolve[@pixel.Rgba8, 1](checked, @pixel.KernelKind::Gaussian)

  @pixel.map_pixels[@pixel.Rgba8, @pixel.Gray8](blurred, fn(px) {
    let l = (px.r.to_int() + px.g.to_int() + px.b.to_int()) / 3
    #(l = l.to_byte())
  })
}
```
