This page outlines the main goals for future releases. While the internal roadmap for the OpenBoard developers is largely pre-determined, any external contribution is very welcome, whether it addresses items below or anything else.

The list below includes some items we are actively working on or have planned to address, but also several that we may not be able to work on ourselves -- so if you'd like to contribute some improvements to OpenBoard, feel free to give any of these a go!

## 1.3.x

Our main focus is on fixing bugs, which are not listed here but some of which are listed in the [changelog](https://github.com/OpenBoard-org/OpenBoard/wiki/Changelog) under "known issues", with more in the issues.

## 1.4 (22.3.2018)
- Podcast module on Linux
- Resizable background grid, and ruled background
- Improvements to stroke drawing
- Better page preview pane, in board mode (allow dragging pages around)

## 1.4.1 (6.7.2018)
- Podcast module corrected for macOS and using the FFMPEG library
- Updated Calculator widget, new widget (QR code)
- Modification of the installation package for Ubuntu 16.04
- New translation into Galician and correction for Spanish
- Duplicate Button for the Mask 
- New item in the preferences to be able to reverse the order if 2 projected screens

## 1.5 (29.11.2018)
- A whole new Document mode
- Import/Export a folder
- Mac Certification
- New Translations
- ...

## 1.5.1 (13.12.2018)
- The choice of the background was not maintained between the pages of the documents or when leaving the software.
- Copying a page from one document to another located in a different folder also moved the document.
- The dmg file for macOS did not open on some versions of macOS.


## 1.5.2 (22.01.2019)
- Resizing of documents mode area is persisted
- Bug fixing (see the changelog for more details)

## 1.5.3 (10.04.2019)
- Support of OpenSSL 1.1
- Bug fixing (see the changelog for more details)

## 1.5.4
- Ubuntu 18.04 support

## Future, loosely ordered by priority
- Building of 64 bit version on Windows, and easy switching between 32/64bit builds; support of msvc2015
- More modular package structure for Linux, e.g to allow "clean" .deb package. Currently relies too much on hard-coded paths for files
- Remove all references to Qt Webkit, which was removed as of Qt 5.6. Should be replaced by WebEngine.
- Better handling of PDFs