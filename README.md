# Image processing in C#, basic version

![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white) ![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D6)

A small Windows Forms app with basic color operations, written by hand, pixel by pixel.

> **Looking for the filters?** Edge detection, smoothing, morphology and geometry are in [`image_processing_v.05`](https://github.com/ArmanSoylu/image_processing_v.05), the more complete version despite its lower number.

## Operations

| Button | Result |
|---|---|
| `gri` | Grayscale |
| `kırmızı`, `yeşil`, `mavi` | Only the red, green or blue channel |
| `negatif` | Negative |
| `Parlaklik+` | Brighter, by the entered value or with the slider |
| `parlaklik-` | Darker (unfinished, see below) |

## Evaluation

- **Works well:** a compact first example of how images are made of pixels and channels.
- **`parlaklik-` is unfinished:** it adds the value instead of subtracting it, and the result is never displayed.
- **Slow on large images,** because `GetPixel` and `SetPixel` are called for every pixel.

## Run it

Requires Windows and the .NET 5 SDK or newer.

1. Save a test image as `D:\Lenna.png` (the path is fixed in `image processing/Form1.cs`)
2. Open `image processing.sln` in Visual Studio and press `F5`
