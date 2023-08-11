
# yt-dlp Firefox Helper for Windows Wiki

## Table of Contents

1. [Introduction](#introduction)
2. [Inner Workings of the Extension](#inner-workings-of-the-extension)
3. [Porting the Extension Between Linux and Windows](#porting-the-extension-between-linux-and-windows)
4. [Installation Guide](#installation-guide)
5. [Troubleshooting](#troubleshooting)
6. [Additional Resources](#additional-resources)

## Introduction

The yt-dlp Firefox Helper is an essential component that enables seamless communication between the yt-dlp downloader and the Firefox web browser. This wiki provides a detailed guide to understanding the inner workings of the extension, porting it between Linux and Windows, and installing the helper.

## Inner Workings of the Extension

The yt-dlp Firefox Helper is a native messaging host that facilitates communication between the Firefox browser and the yt-dlp downloader. Here's an overview of how the different components interact:

1. **Background.js:** This script in the web extension triggers communication with the native messaging host.

2. **yt_dlp_firefox.json:** The JSON manifest file specifies the path to the helper script and defines browser-specific settings.

3. **yt_dlp_firefox.bat:** This batch file acts as a wrapper to execute the Python script on Windows.

4. **yt_dlp_firefox.py:** The Python script decodes and encodes messages to/from Firefox using the native messaging protocol.

5. **yt-dlp.exe:** The yt-dlp downloader executable that performs media downloads.

## Porting the Extension Between Linux and Windows

Porting the extension between Linux and Windows involves adjusting paths, file extensions, and registry entries. Follow these steps:

1. Update file paths in `yt_dlp_firefox.json`, `yt_dlp_firefox.bat`, and `yt_dlp_firefox.py`.

2. Modify the registry entry path for the native messaging host in Windows (`HKLM\SOFTWARE\Mozilla\NativeMessagingHosts`).

3. Adjust any shell-specific commands used in the helper script (`xdg-open` for Linux, `Popen` for Windows).

## Installation Guide

To install the yt-dlp Firefox Helper, follow these steps:

1. Download the extension files from the project repository.

2. Run the `SETUP.bat` script to install, uninstall, or reinstall the helper.

3. Provide the installation directory (default or custom).

4. The script will download `yt-dlp.exe`, copy files, update registry, and modify the PATH environment variable.

5. Check the installation results and troubleshoot if needed.

## Troubleshooting

If you encounter issues during installation or operation, consult the [Troubleshooting section](https://github.com/iron4umx/yt_dlp_firefox/blob/master/windows_helper_installer/README.md) in the README file.

## Additional Resources

For more information and support, refer to the project's [GitHub repository](https://github.com/iron4umx/yt_dlp_firefox).

Feel free to contribute to the project and help improve the extension and the setup utility for a seamless experience across different platforms.

