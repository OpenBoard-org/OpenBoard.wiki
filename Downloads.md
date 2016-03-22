## Packages

The latest available version, 1.3.0 RC 2, can be obtained [here](https://github.com/DIP-SEM/OpenBoard/releases/tag/v1.3.0-rc2). Packages are provided for Windows (7+), OS X (10.9+), Ubuntu 14.04 and Ubuntu 16.04.

See here for [installation instructions](https://github.com/DIP-SEM/OpenBoard/wiki/Install).

**Note that this is a release candidate.** It is not expected to be fully stable, and should not be deployed widely. It is provided so that anyone interested may test it while we work out the final bugs before version 1.3.

Please check the list of known issues below, before reporting a bug.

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

## Compatibility with older versions
While no breaking changes have been made between versions 1.02 and 1.3, we cannot necessarily guarantee that documents saved with version 1.3 will display correctly when opened in version 1.2. This is due to the many bugs that were present in version 1.02 related to the saving of elements' positions, and PDF size relative to the document, among other issues.

That being said, documents created in version 1.02 should import correctly to version 1.3 (or at any rate, not any worse than they would be opened by v1.02).

Furthermore, an importer for Open-Sankoré documents up to v2.0 is provided (and has been since OpenBoard v1). Exporting documents from OpenBoard to Open-Sankoré, however, is not guaranteed to produce good results.


## Known issues in version 1.3.0 RC 2
- Google Maps widget broken
- Wikipedia widget positioning issues
- No sound in "interactivities" on Windows and Linux
- Several minor bugs with text boxes
- Transparency issues on white background with the highlighter
- Screencast image can be skewed when recording with multi-display mode activated, on OS X
- OpenBoard may crash on exiting with a blank document
- Media playback unavailable on Ubuntu 16.04. This is due to a bug in the Qt version provided in the Ubuntu repositories, and will not be fixed before Ubuntu 16.04 has been officially released (as they may fix the problem on their side)