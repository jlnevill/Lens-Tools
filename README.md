# Lens Tools

A few lens tools and lensfun files for photographers.

**Live site:** https://jlnevill.github.io/Lens-Tools/

Each tool is a single, self-contained HTML file. Download it and open it in a browser: there's nothing to install or build, and everything runs locally on your machine.

## Tools

| Tool | File | What it does |
| --- | --- | --- |
| **Depth of Field Calculator** | [`DOF Calculator.html`](DOF%20Calculator.html) | A visual DOF calculator, with help built into the controls. |
| **Blur Comparison** | [`Blur_Comparison.html`](Blur_Comparison.html) | Compares blur discs and depth of field across several lenses. It plots sensor-normalised blur against subject distance for any combination of focal length, aperture and sensor format. |
| **LCP Lens Correction Converter** | [`LCP Lens Correction Converter.html`](LCP%20Lens%20Correction%20Converter.html) | Converts Adobe LCP lens profiles into distortion and vignetting XML snippets that can go in lensfun files for use in Darktable. See the [manual (PDF)](LCP_Converter_Manual.pdf). |

### A note on the LCP converter

I spent some time developing this with Claude, and man, did it take some time to coerce the AI... Anyhow, I've tested it with quite a few LCP files, and it has worked for a number of lenses and sensor formats, such as Hasselblad, full frame and APS-C.

## Lensfun profiles

| File | Lenses |
| --- | --- |
| [`mil-hasselblad.xml`](mil-hasselblad.xml) | The newer Hasselblad XCD lenses: 25V, 28P, 38V, 45P, 55V, 75P and 90V. |
| [`mil-sigma.xml`](mil-sigma.xml) | The Sigma 17-40mm f/1.8 DC Art on Fujifilm X. This one isn't strictly needed, because Darktable reads the lens's embedded correction data. |

### Using them in Darktable

1. Copy the XML file into your user lensfun folder. On Linux this is usually `~/.local/share/lensfun/updates/version_1/`. On macOS and Windows the folder depends on how Darktable was installed.
2. Restart Darktable.
3. Your lens should now appear in the lens correction module.

## Licence

GPL-3.0. See [LICENSE.txt](LICENSE.txt).

Everything here is offered "as-is". I hope you find it useful!
