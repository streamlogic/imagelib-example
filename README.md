# FPGA Image Pipeline Example

An example of an FPGA image processing pipeline built with [imagelib](https://github.com/streamlogic/imagelib), the image processing library for JackRabbit. Use it as a template for your own pipeline.

The pipeline takes the parallel signals of a camera with a Bayer sensor and shows only the blue parts of the image:

1. `MipiCamera` turns the camera signals into a stream of pixels.
2. `DemosaicBilinear` converts the Bayer pixels to RGB.
3. `ForkImg` splits the stream in two.
4. `HueFilter` makes a mask of the blue pixels from one copy, while `PixelBuf` buffers the other.
5. `ApplyMask` replaces the pixels outside the mask by black.
6. `MipiOut` turns the result into parallel video signals.

| Input | Output |
|---|---|
| <img src="images/input.png" width="320" alt="Colored balls and a blue mug on a table"> | <img src="images/output.png" width="320" alt="Only the blue balls and the mug, on black"> |

The pipeline is in `src/pipeline.tslx`. `Demo` is the pipeline for any resolution, and `top` is the top-level module, for 1920x1080.

## Setup

You need Windows on x64, the only platform of the JackRabbit beta, and [Node.js](https://nodejs.org). Then:

```powershell
git clone https://github.com/streamlogic/imagelib-example.git
cd imagelib-example
npm install
```

This installs the JackRabbit compiler and tools (`@streamlogic/jackrabbit`) and imagelib (`@streamlogic/imagelib`) from npm.

## Simulation

`tests/pipeline_test.tslx` sends two frames of 32x16 pixels through `Demo` and compares every pixel of the output with a model of the pipeline in plain JavaScript. To simulate the pipeline in Node.js:

```powershell
npm test
```

To simulate the SystemVerilog instead, with the same test:

```powershell
npm run test:cosim
```

This synthesizes the pipeline and runs it as a [Verilator](https://www.veripool.org/verilator/) model. It needs the [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build), and [MSYS2](https://www.msys2.org) with `make`, `perl` and the MinGW-w64 GCC, all on the `PATH`. For example, if they are in `C:\tools\oss-cad-suite` and `C:\msys64`:

```powershell
$env:PATH = "C:\msys64\mingw64\bin;C:\tools\oss-cad-suite\bin;C:\tools\oss-cad-suite\lib;$env:PATH;C:\msys64\usr\bin"
```

Both print `PASS` or `FAIL`. The files they generate are in `build/`, with the logs of the tools in `build/logs`.

### Running an image

`tests/image_test.tslx` runs `images/input.png` through the pipeline and saves the result as `images/output.png`, the images at the top of this page. It turns the RGB input into the Bayer pixels that a camera would send. To run it in Node.js, or with the SystemVerilog:

```powershell
npm run image
```

```powershell
npm run image:cosim
```

To use your own image, replace `images/input.png`, and set `WIDTH` and `HEIGHT` in the test to its size.

## Synthesis

```powershell
npm run synth
```

Writes the SystemVerilog of the project to `rtl/` with `jrb-synth`:

| File | Contents |
|---|---|
| `pipeline.sv` | The modules of `src/pipeline.tslx`, including the top-level module |
| `jackrabbit.sv` | The HLS modules |
| `jackrabbit_ip.sv` | The operators that the HLS modules use |
| The other `.sv` files | The modules of imagelib, in one file for each of its source files |
| `compile.do` | A ModelSim script that compiles all the `.sv` files |
| `logs/` | The output of the tools |

A simulation or FPGA project needs all the `.sv` files, with `jackrabbit_ip.sv` first, since it defines macros.

Module names start with the name of the project's folder, so the top-level module is `imagelib_example_top`. If you rename the folder, the names change.

## Making your own pipeline

Change `src/pipeline.tslx`, or add other `.tslx` files to `src/`. The test has its own model of the pipeline, so change it too. The [imagelib README](https://github.com/streamlogic/imagelib#modules) lists the modules you can use. Import each from the file that defines it:

```ts
import { ToGray } from "@streamlogic/imagelib/conversions";
```
