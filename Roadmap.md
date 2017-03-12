This page outlines the main goals for future releases. While the internal roadmap for the OpenBoard developers is largely pre-determined, any external contribution is very welcome, whether it addresses items below or anything else.

The list below includes some items we are actively working on or have planned to address, but also several that we may not be able to work on ourselves -- so if you'd like to contribute some improvements to OpenBoard, feel free to give any of these a go!

## 1.3.x

Our main focus is on fixing bugs, which are not listed here but some of which are listed in the [changelog](https://github.com/OpenBoard-org/OpenBoard/wiki/Changelog) under "known issues", with more in the issues.

## 1.4

- Podcast module on Linux [Done]
- Resizable background grid, and ruled background [Done]
- Improvements to stroke drawing [In progress]
- Better UI for documents mode (allow sorting of documents by name, etc.)
- Better page preview pane, in board mode (live preview of pages + allow dragging pages around)

## Future, loosely ordered by priority

- Building of 64 bit version on Windows, and easy switching between 32/64bit builds; support of msvc2015
- More modular package structure for Linux, e.g to allow "clean" .deb package. Currently relies too much on hard-coded paths for files
- Remove all references to Qt Webkit, which was removed as of Qt 5.6. Should be replaced by WebEngine.