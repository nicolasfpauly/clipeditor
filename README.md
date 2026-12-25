# Clip Editor

OP-1 original · Hundekraft 3.4 beta 25 · NFP 4.9.0 · 0.1.0

Open a clip under the tape head with **Lift + scissors**. Or press the scissors on a file in [Library](https://github.com/nicolasfpauly/library). Press PLAY to listen and STOP to stop.

<br>

<img src="images/edit.png" alt="Clip Editor with a blue playhead and blue and orange trim handles" width="640">

<br>

## Shape the selection

Turn green to slide the selection, white to change speed and orange to adjust level. Hold Shift to work on the edges. The two inner encoders set the fades.

<br>

<img src="images/shift.png" alt="Shift view with fade curves drawn over the waveform" width="640">

<br>

| With Shift | Control |
| --- | --- |
| Blue | Start |
| Green | Fade in |
| White | Fade out |
| Orange | End |

Press **Shift + green** to save a clip. The scissors return you to the browser when you started in Library. Tape + scissors still opens the original TapeEdit tools.

Both previews show the 0.1.5 waveform on the same example clip, rendered on the host. The download below is version 0.1.0.

## Install

[clipeditor.knl](dist/clipeditor.knl)

Requires NFP 4.9.0. For file browsing and recording, install Library alongside Clip Editor. Disable the original TapeEdit module if it is active and keep its file for rollback. To try this build on its own, start from Tape with Lift + scissors.

These are experimental builds for the original OP-1. Keep a copy of your previous plugin before replacing it. In [Qennel](https://github.com/nicolasfpauly/Qennel), apply the selected file or files, restart and check that each one is loaded. Compatibility with unmodified Hundekraft is unverified.

## Build

Use the matching SDK and Blackfin toolchain. The source in `src/` is an overlay. The script works on a temporary copy and writes the binaries to `dist/`.

```sh
export KENNEL=/path/to/ext/kennel
export TC=/path/to/blackfin-toolchain
export PYTHON=python3.14
./build.sh
shasum -a 256 -c SHA256SUMS
```

## Credits

Nicolas Franck Pauly · NFP. Based on Hundekraft and pcppcp’s op1r work. Independent project for the Teenage Engineering OP-1. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
