# IC-R8600 Live Spectrum

**A Windows live spectrum and waterfall display for the Icom IC-R8600 receiver.**

![IC-R8600 Live Spectrum Main Screen](IC-R8600-Live-Spectrum-Main-Screen.jpg)

IC-R8600 Live Spectrum is a Windows application that provides a real-time spectrum and waterfall display using data received directly from an Icom IC-R8600 over a LAN connection.

The application is designed to complement the receiver's built-in display, offering a flexible PC-based viewing experience with adjustable display proportions and a resizable interface.

## Features

- **Live spectrum display** — Real-time FFT spectrum visualization.
- **Waterfall display** — Continuous waterfall presentation of received signals.
- **Adjustable display balance** — Choose from several display configurations, including more waterfall, more spectrum, a balanced view, or either display independently.
- **Receiver status** — Displays receiver connection status, operating mode, center frequency, and span.
- **Mouse-wheel tuning** — Tune the receiver using the configured frequency step.
- **Full-screen mode** — Expand the display for a larger viewing area.
- **Settings window** — Configure and retain application settings.
- **Secure credentials** — Receiver login credentials are protected using Windows Data Protection API (DPAPI).
- **Reconnect support** — Disconnect and reconnect to the receiver when needed.

## Requirements

- Windows 10 or Windows 11.
- Icom IC-R8600 receiver.
- Network connection between the PC and receiver.
- Receiver LAN access configured and available.

The application is designed specifically for the IC-R8600.

## Installation

The application is distributed as a ready-to-run Windows executable.

1. Download the release ZIP file from the GitHub Releases section.
2. Extract the contents of the ZIP file to a folder on your PC.
3. Run the included application executable (`IC_R8600_Live_Spectrum.exe`).

No Python installation or manual build process is required.

## Operation

1. Connect the IC-R8600 to the local network.
2. Start IC-R8600 Live Spectrum.
3. Open Settings and configure the receiver connection.
4. Connect to the receiver.
5. Adjust the spectrum and waterfall display balance to your preference.

The application is intended for receive-only operation. It does not provide transmitter control, PTT functionality, or audio streaming.

## Project Status

The application has been developed and tested with the Icom IC-R8600. The initial public release will be identified as **v1.0.0**.

Future development may include refinements and additional features while preserving the application's primary purpose: providing a smooth, reliable PC-based spectrum and waterfall display.

## Credits

**Conceived by KC1UA • Built with ChatGPT**

## Acknowledgments

Dave, N9EWO (SK), whose IC-R8600 review and spectrum-scope recommendations helped inform the receiver display adjustments used during development and testing.

His work is available here:

[N9EWO – Icom IC-R8600 Review and Spectrum Scope Adjustments](https://www.qsl.net/n9ewo/icr8600.html)

We gratefully acknowledge his work and contribution to the radio listening community.

## Repository

[IC-R8600 Live Spectrum on GitHub](https://github.com/scancapecod/IC-R8600-Live-Spectrum)
