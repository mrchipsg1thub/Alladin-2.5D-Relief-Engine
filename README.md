# Aladdin 2.5D Relief Engine Beta

**Turn a picture into a detailed 3D relief for your CNC, on your own PC.**
Free beta for Windows. This page is for downloads only. The source code is not published.

![A painting on the left and the relief made from it on the right](relief_example.png)

*The relief was made by the program. The wood view was rendered for this page.*

## Download

Get the newest **Setup .exe** from the **Releases** section of this page.

> This is beta software. Expect some errors, and check every file before you carve it.

## What it does

- Turns photos, paintings and pictures of carvings into 3D reliefs
- Suggests a type of carving: portrait, animal, scene, plaque, logo or lettering, or already a carving
- Makes a picture from your words if you don't have one
- Lets you set the width and carving depth, and choose a raised or recessed relief
- Shows the result in 3D before you save it
- Includes a touch-up brush and a tool to straighten pictures
- Saves an STL file to use in your own CAM software

It doesn't make toolpaths or run your machine. Your CAM software does that part.

## Why use it

- **Your pictures stay on your PC.** The AI runs on your computer, not in the cloud.
- **No credits.** Make as many reliefs as you like.
- **Works offline** once the AI is set up.

## What you need

| | |
|---|---|
| **System** | Windows 10 or 11 |
| **Memory** | 8 GB or more. 16 GB is better. |
| **Graphics card** | Recommended, with 4 GB of memory or more. Without one it still makes reliefs, but more slowly. |
| **Free disk space** | About 15 GB, or 30 GB for graphics cards with 8 GB of memory or more |
| **Internet** | For the first setup only |

## Install

1. Download the Setup .exe and run it.
2. Windows may show a blue "Windows protected your PC" message, because the beta isn't digitally signed yet. If you downloaded the file from this page, click **More info**, then **Run anyway**.
3. Open the program. The first start downloads about 300 MB and can take a few minutes. If it asks to install Python 3.12, say yes.
4. Click **SET UP AI**. This is a one-time download of about 6 GB. PCs with a stronger graphics card get a bigger drawing AI, about 16 GB in total.

**Updating:** run the new Setup .exe over the old version. Your AI downloads and settings are kept.

## Make your first relief

1. Click **UPLOAD PICTURE**.
2. Keep the suggested type of carving, or pick another.
3. Click **GENERATE**.
4. Turn the relief around and check it, then click **SAVE STL**.

**For the best results,** use a sharp picture with good light and one clear subject.

## Before you carve

- Check the size, depth and toolpaths in your CAM software. STL files are saved in millimeters.
- Make a test cut in inexpensive material first.
- Follow your machine maker's safety instructions.

## Help make it better

This is a community-driven project, and your ideas shape it. Click **REPORT A PROBLEM OR IDEA** at the top of the program window. Nothing is sent until you press Send, you can see the technical details first, and your pictures are never sent.

If you post in this page's Issues instead, please leave out personal details, because everyone can read them.

## Questions

**Do I need to pay for credits or an account?**
No. The beta uses neither.

**When does it use the internet?**
To download the program's parts and the AI, and when you send a report.

**Which AI does it use?**
Free AI models that run on your PC. They are listed under [Credits](#credits), and the Model Manager shows the license of each one before you install it.

**It says the AI engine stopped or crashed. What do I do?**
Install the newest version first. If it still happens, click **Report this problem** on the error message.

**Is it open source?**
No. The program is free to try during the beta, but the source code isn't published. Please don't repost, sell or modify the installer. Share the link to this page instead.

## Credits

This program uses open-source software and AI models made by other people, under their own licenses. Thank you to all of them.

- **Depth and picture AI:** Depth Anything V2 Small, U2-Net, Real-ESRGAN
- **Picture scanning AI:** Qwen3-VL and Qwen2.5-VL, run with llama.cpp
- **Drawing AI:** Stable Diffusion 1.5 and SDXL with ControlNet, FLUX.2 klein 4B, Z-Image Turbo, run with stable-diffusion.cpp
- **Program parts:** Python, PySide6 (Qt), pyqtgraph, PyOpenGL, NumPy, trimesh, Pillow, ONNX Runtime, NSIS

The full list, with authors, sources and licenses, is in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The program's own code was written with the help of AI coding tools.
