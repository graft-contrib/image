# image/pixel/format

Associated-type `PixelFormat` and `ImageCodec` traits for `Rgba8`, `Rgb8`, `Gray8`, `RgbaF32`, `PremulRgba8`, `PngCodec`, `QoiCodec`, and `PpmCodec`, including budgeted decoding via `using (budget : @pixel.DecodeBudget)`.

## Usage

```gmbt
fn inspect_format_and_encode(
  img : @core.Image,
) -> (Int32, Int32, @format.PngHeader, @core.Image) raise @core.ImageError {
  let ch = @format.format_channels(@pixel.Rgba8::{}) // 4
  let bpp = @format.format_bpp(@pixel.RgbaF32::{}) // 16

  let png = @format.PngCodec::{}
  let opts : @format.CodecOptions[@format.PngCodec] = {
    compress: true,
    worker_local: true,
  }
  let encoded = @format.codec_encode(png, img, opts)
  let header = @format.codec_inspect(png, encoded)

  given _budget : @pixel.DecodeBudget = @pixel.DecodeBudget::limited(
    512,
    512,
    1_048_576L,
  )
  let decoded = @format.codec_decode_budgeted(png, encoded, opts)
  (ch, bpp, header, decoded)
}
```
