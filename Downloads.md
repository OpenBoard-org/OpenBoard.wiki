## Packages

The latest available version, 1.3.0 RC 2, can be obtained [here](https://github.com/DIP-SEM/OpenBoard/releases/tag/v1.3.0-rc2). Packages are provided for Windows (7+), OS X (10.9+), Ubuntu 14.04 and Ubuntu 16.04.

See here for installation instructions.

**Note that this is a release candidate.** It is not expected to be fully stable, and should not be deployed widely. It is provided so that anyone interested may test it while we work out the final bugs before version 1.3.

## What's new in version 1.3
Below is a list of changes since the last version (1.02.10)

#### Codebase
- Qt code migrated from version 4.8 to 5.5.
   - Multimedia elements (video and audio) based on Qt Multimedia instead of Phonon
- OS X: Carbon framework largely replaced by Cocoa
- OS X: Podcast module back-end migrated from QuickTime to AV Foundation

#### General
- Support for system's on-screen keyboard on Windows and OS X (as well as Onboard on Linux)
- 5th pen color added
- Added image search on data.abulEdu.org and Pixabay.com

#### Pages (display, saving and loading)
- Corrected many bugs related to the display and saving of elements' positions on the page *
- Corrected a scale issue with PDF documents when switching screen resolutions (scale was not preserved when opening the document on another computer)

#### Graphics items
- Added a preview circle around the eraser and highlighter
- Color picker can now be used with the compass
- Various enhancements for media items, including:
   - Progress bar appears on mouse hover above a video; then auto-hides
   - Media items can be moved by clicking the gray area beside the progress bar

- "Go to content source" option removed
- Compass size reduced

#### Documents pane
- Multiple selection is now possible (using Shift or Ctrl/Cmd)

#### Minor changes
- New icons for .ubz files on Windows and OS X
- New icons for "previous page"/"next page" buttons
- New default pen colors (inc. white on white and black on black)
- "Add to library" button removed for applications
- Google image search removed
- Better handling of configuration files and document metadata files, resulting in less disk I/O


*Details:
- Corrected saving and loading of elements' z-levels
- Corrected z-level display issues when switching pages or zooming in/out
- Corrected position (x, y and z) assignment when duplicating elements
- Corrected saving and loading of positions of grouped items and pen strokes
