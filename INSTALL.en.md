# GunSwan for Windows — Installation and quick start

**English** · [日本語](INSTALL.md) · [Back to the GunSwan README](README.md)

This guide covers the Windows x64 release and shows how to start the included **GunPuzzle** demo.

## What you need

- **Windows on an x64 PC.** GunSwan has been tested on Windows 11. The minimum supported Windows version has not been established.
- **Microsoft Visual C++ v14 Redistributable (x64).** If it is missing, download and install the x64 package from [Microsoft's official Visual C++ Redistributable page](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170). GunSwan does not install it for you.
- **GunSwan v1.2.0 Windows x64 ZIP.** GunPuzzle comes in the ZIP. You can try it without supplying a commercial game ROM, a console boot ROM, or FFmpeg. FFmpeg is only needed for movie export.

## Install and open GunSwan

1. [Download the Windows x64 ZIP](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.2.0/GunSwan-1.2.0-license-r1-windows-x64.zip). On the [release page](https://github.com/yosisato-boop/GunSwan-Releases/releases/tag/v1.2.0), use the named Windows package under **Assets**. The automatically generated source archives contain the release documentation.
2. To verify the download, open PowerShell in the download folder and run the command below. Compare the result with the [published SHA-256 checksum](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.2.0/GunSwan-1.2.0-license-r1-windows-x64.zip.sha256).

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\GunSwan-1.2.0-license-r1-windows-x64.zip'
   ```

3. In File Explorer, right-click the ZIP and select **Extract All…**. Extract into a new folder and keep the extracted files and subfolders together.
4. Open the folder you extracted the ZIP into and double-click `gunswan-launcher.exe`.

## Start the included GunPuzzle demo

The button names below include the Japanese labels shown by the Windows v1.2.0 Launcher.

1. In **Library** (`ライブラリ`), choose **Add game…** (`ゲームを追加…`).
2. Open the `samples` folder next to `gunswan-launcher.exe` and select `GunPuzzle for WSC - GunSwan Demo -.wsc`.
3. Select **GunPuzzle** in the library and choose **Start from the beginning…** (`最初から開始…`).
4. Under **Model** (`機種`), choose **WSC (WonderSwan Color)**. Leave the WonderWitch option unchecked, then choose **Start** (`開始する`).
5. At the game's title screen, use **Y2/Y4** to select **DEMO** and **X3** to start it. **X4** returns to the title screen. These are WonderSwan button names. You can check or change the keyboard and gamepad assignments in GunSwan's **Input** menu.

To play another game, register your own `.ws` or `.wsc` file the same way. **Auto** selects the model from the ROM.

## If the Launcher does not open

Confirm that you extracted the whole ZIP and installed the **x64** Visual C++ Redistributable. If you report a problem, include your GunSwan version, Windows version, and the full error message. [GitHub Issues](https://github.com/yosisato-boop/GunSwan-Releases/issues)
