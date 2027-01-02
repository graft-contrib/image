# image/plugin

Compile-time `graft/vm` macro plugin providing `#@image.kernel(...)` to validate odd-dimension 2D convolution kernels, eliminate zero-weight taps, and generate unrolled `apply_rgba8`, `apply_luma8`, and `sample_rgba8` passes.

## Usage

Importing `graft-contrib/image` in `moon.pkg` automatically exports `#@image.kernel` via `export_macros = "./plugin"`. To bind only the macro plugin explicitly in `graft.pkg`:

```
uses {
  "graft-contrib/image/plugin" @image,
}
```

Declare kernels with matrix rows, semicolon-delimited strings, or explicit `(width, height, weights)`:

```gmbt
#@image.kernel(
  rows=[[1, 2, 1], [2, 4, 2], [1, 2, 1]],
  divisor=16,
  normalize=true
)
pub(all) struct Gaussian3x3 {}

#@image.kernel(rows="-1 0 1; -2 0 2; -1 0 1", divisor=1, normalize=false)
pub(all) struct SobelX3x3 {}

fn run_filters(w : Int32, h : Int32, rgba : Bytes) -> (Bytes, (Int32, Int32, Int32, Int32)) {
  let blurred = Gaussian3x3::apply_rgba8(w, h, rgba)
  let edge = SobelX3x3::sample_rgba8(w, h, rgba, w / 2, h / 2)
  (blurred, edge)
}
```
