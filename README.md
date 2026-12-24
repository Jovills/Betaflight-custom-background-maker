<div align="center">

# Betaflight Background Maker

**Turn any picture into a custom Betaflight OSD boot logo, right in your browser.**

Preview it in your goggles, then download the PNG or write it straight to your drone over USB.

[**Open the tool**](https://jovills.github.io/Betaflight-custom-background-maker/) &nbsp;·&nbsp;
[Download as ZIP](https://github.com/Jovills/Betaflight-custom-background-maker/archive/refs/heads/main.zip) &nbsp;·&nbsp;
[Report a problem](https://github.com/Jovills/Betaflight-custom-background-maker/issues) &nbsp;·&nbsp;
[Instagram](https://www.instagram.com/jovillsfpv/)

[![License: GPL v3](https://img.shields.io/github/license/Jovills/Betaflight-custom-background-maker?color=2bd96b)](LICENSE)
![Single HTML file](https://img.shields.io/badge/single-HTML%20file-2bd96b)
![No upload](https://img.shields.io/badge/your%20picture-stays%20in%20your%20browser-2bd96b)

<br>

<img src="docs/screenshot.png" alt="Betaflight Background Maker: settings on the left, a goggle view and a frame view with the converted logo on the right" width="900">

</div>

<br>

## Why this exists

Betaflight only accepts a boot logo that is exactly **288 × 72 pixels** and uses exactly **three colors**: black, white and pure green, where green is shown as see-through. Making that by hand in MS Paint is slow, and anti-aliasing keeps sneaking extra colors in.

This tool does the conversion for you and shows what the result will look like in the goggles before anything touches the drone.

## Features

- **Any picture in:** drag and drop, click to browse, or paste from the clipboard.
- **Exactly three colors out:** black `0,0,0`, white `255,255,255` and green `0,255,0`. Nothing else ends up in the PNG.
- **Picture controls:** zoom, shift, brightness, contrast and smoothing, plus a fit mode (contain, cover or stretch).
- **Better results out of the box:** auto levels stretch the contrast before converting, so flat or dark pictures still come out well.
- **Dithering:** none (hard edges), Floyd–Steinberg or ordered (Bayer), for smooth gradients with only three colors.
- **Choose which color is see-through:** assign black, white or green to dark areas, the middle band and light areas, or invert them.
- **Goggle preview:** see the logo over a real FPV picture with green turned transparent. Load your own test picture, switch back and forth, or remove it.
- **Frame view:** the logo on the full 360 × 288 analog screen with a grid, center lines and pixel position, so you can place it precisely.
- **Preview size slider:** shrink both previews to judge the logo from a distance.
- **Every slider has a number field**, so you can type exact values.
- **Download PNG** at exactly the size you set (288 × 72 by default), or **write it to the drone** over USB.

## How to use

1. **Open the tool.** Use the [hosted version](https://jovills.github.io/Betaflight-custom-background-maker/), or download `index.html` and open it in your browser. It also works offline.
2. **Add your picture.** Drop it on the box at the top left.
3. **Tune it.** Adjust zoom and shift to frame it, then use the black and white thresholds, dithering and color settings until the preview looks right.
4. **Get it onto the drone.** Either way works:
   - **Download PNG**, then in Betaflight Configurator go to **OSD → Font Manager → Boot Logo**, pick the file and click **Upload Font**.
   - **Write to drone**, which skips Configurator completely (see below).

**Tips for good results**

- Simple pictures with strong contrast work best at this size. Fine detail disappears at 288 × 72.
- Keep **Auto levels** on unless a picture looks washed out or too dark.
- For photos and gradients try **Floyd–Steinberg**. For logos and text, leave dithering off.
- Green is see-through in the goggles, so use it for areas where you want the video to show through.

## Write straight to the drone <sup>beta</sup>

Instead of going through Betaflight Configurator, the tool can send the logo to the flight controller itself.

**You need**

- A Chromium-based desktop browser (Chrome, Edge or Opera). Other browsers have no USB serial support, but everything else in the tool still works.
- A flight controller running **Betaflight** with an **analog** OSD chip.
- A USB cable, with **Betaflight Configurator closed** so the port is free.

**Steps**

1. Plug the flight controller in with USB.
2. Click **Connect drone** and choose the flight controller's port.
3. The status line shows the Betaflight version when it is ready.
4. Click **Write to drone**. It takes a few seconds.
5. Power-cycle the drone to see the new logo on the boot screen.

**Good to know**

- Writing needs the size to be **288 × 72**. The button stays disabled for any other size.
- It replaces the 96 boot-logo characters (characters 160 to 255) in the OSD chip. The rest of the font is left alone. **Upload Font** in Betaflight Configurator restores the default logo at any time.
- HD systems (DJI, HDZero, Walksnail) keep their OSD font in the goggles, not on the flight controller, so this feature does not apply to them. The tool refuses to write if the flight controller is set to HD video. You can still download the PNG for any tool that takes a 288 × 72 logo.
- Some boards do not power the OSD chip from USB alone. If writing seems to work but nothing changes, power the quad from a battery **with the propellers removed** and try again.
- This feature talks to the flight controller over Betaflight's MSP protocol and has been tested against a simulated flight controller. If your board behaves differently, please [open an issue](https://github.com/Jovills/Betaflight-custom-background-maker/issues) with the board name and the Betaflight version.

## Output format

| Property | Value |
| --- | --- |
| Size | 288 × 72 px (24 × 4 characters of 12 × 18 px) |
| File | PNG, named `betaflight-background-288x72.png` |
| Black | `0, 0, 0` |
| White | `255, 255, 255` |
| Transparent | `0, 255, 0` (pure green) |

## Examples

Made with this tool from original artwork. The ready-to-use PNGs are in the [`examples`](examples) folder.

<div align="center">
<img src="docs/examples.png" alt="Three example logos: a callsign wordmark, a quadcopter and a mountain landscape" width="864">
</div>

| Example | Settings |
| --- | --- |
| Callsign wordmark | Dithering off |
| Quadcopter | Ordered (Bayer) dithering |
| Mountain landscape | Floyd–Steinberg dithering, auto levels off, black below 70, white above 205 |

Green areas in the pictures above are see-through in the goggles.

## FAQ

**Is my picture uploaded anywhere?**
No. Everything runs in your browser and the tool makes no network requests. You can save the page and use it offline.

**Why green?**
Betaflight treats pure green (`0, 255, 0`) as transparent in the boot logo, so the video shows through there.

**Why 288 × 72?**
The boot logo is stored as 96 OSD font characters laid out 24 across and 4 down. Each character is 12 × 18 pixels.

**It says the browser can not use USB.**
Open the page in Chrome, Edge or Opera on a computer. Firefox and Safari do not offer USB serial access.

## Instructions and updates

Walkthroughs and news about the tool are on Instagram: [@jovillsfpv](https://www.instagram.com/jovillsfpv/).

## Contributing

Bug reports and ideas are welcome in the [issue tracker](https://github.com/Jovills/Betaflight-custom-background-maker/issues). The whole tool is one self-contained file, `index.html`, so a change is easy to try: edit it and open it in a browser.

## License

Released under the [GNU General Public License v3.0](LICENSE).

This is an independent project and is not affiliated with or endorsed by the Betaflight project.
