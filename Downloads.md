## Packages

The latest available version, 1.3.4, can be obtained [here](https://github.com/DIP-SEM/OpenBoard/releases/tag/v1.3.4). Packages are provided for Windows 7+, OS X 10.9+, Ubuntu 14.04 and Ubuntu 16.04.

See here for [installation instructions](https://github.com/DIP-SEM/OpenBoard/wiki/Install).

Please check the [list of known issues](#known-issues-in-version-130) below, before reporting a bug.
## What's new in version 1.3.4

This release fixes various bugs, some which appeared in v1.3.3, and some of which have been around for a while. 
- OS X: fixed desktop shadow bug.
- Windows: fixed installer so that the library installation would be silent.
- Linux: fixed detection of "cloned" multi-monitor setups to avoid multi-screen mode being activated in this configuration. [Note: some problems remain with multi-monitor setups on some Linux versions; see Known Issues].
- Text items: text can no longer be selected or edited if the text item is marked as non-editable.
- Text items: on page load, text items no longer take keyboard focus.
- Library pane: fixed moving of items.
- Library pane: fixed nested folder issue in breadcrumbs trail.
- Document view: fixed folder names not being saved after renaming them.
- Fixed audio item saving (v1.3.3 bug): documents containing an audio item were saved incorrectly.
- Desktop mode: eraser and marker preview circles now disappear when the cursor hovers over the left or right-hand toolbars, as in board mode

### Known issues in version 1.3.4

On Ubuntu 14.04, some desktop environments cause problems in extended desktop mode. Specifically, on MATE, multi-screen mode is currently broken, with both OpenBoard windows (control and display views) appearing on the same display. On KDE, swapping the control and display views via the preferences menu can cause both windows to appear on the same display, but this can be solved by turning multi-screen mode off and on again, or by restarting OpenBoard.

## What's new in version 1.3.3

Bug fixes related mostly to import and export of documents (in .ubz or .pdf) with a pdf item.

A bug was also fixed which affected on-screen keyboard. 

## What's new in version 1.3.1

A few bug fixes, mainly related to desktop interaction and multi-screen mode on Linux, as well as a reborn Google Maps widget.

## What's new in version 1.3.0
Below is a list of the main changes since the last version (1.02.10)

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
- Corrected many bugs related to the display and saving of elements' positions on the page (*)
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
- Linux: 
    - OpenBoard is now installed in `/opt/openboard` instead of `/usr/local/OpenBoard-$VERSION`
    - OpenBoard can be started from the terminal, with the `openboard` command
    - .ubz files are opened with OpenBoard by default

- New icons for .ubz files on Windows and OS X
- New icons for "previous page"/"next page" buttons
- New default pen colors (inc. white on white and black on black)
- Google image search removed
- Better handling of configuration files and document metadata files, resulting in less disk I/O
- OS X: system print dialog offers the option of printing to PDF to OpenBoard
- Various other bug fixes and tweaks

(*) Details:
- Corrected saving and loading of elements' z-levels
- Corrected z-level display issues when switching pages or zooming in/out
- Corrected position (x, y and z) assignment when duplicating elements
- Corrected saving and loading of positions of grouped items and pen strokes

## Compatibility with older versions
While no breaking changes have been made between versions 1.02 and 1.3, we cannot necessarily guarantee that documents saved with version 1.3 will display correctly when opened in version 1.2. This is due to the many bugs that were present in version 1.02 related to the saving of elements' positions, and PDF size relative to the document, among other issues.

That being said, documents created in version 1.02 should import correctly to version 1.3.

Furthermore, an importer for Open-Sankoré documents up to v2.0 is provided (and has been since OpenBoard v1). Exporting documents from OpenBoard to Open-Sankoré, however, is not guaranteed to produce good results.


## Known issues in version 1.3.0
- Google Maps widget is broken
- A few minor bugs with text boxes (positioning & selection)
- OpenBoard may crash on exiting with a blank document
- On OS X, switching from desktop mode to board mode and back causes shadows to be drawn around pen strokes, and these shadows persist if the strokes are erased. A quick fix for this is to switch again to board mode and back.
- Exporting a document containing both a background PDF item and a marker stroke on the same page, to PDF, results in scale issues. A quick fix is to restart OpenBoard and re-open the document. It should then export correctly.
- OS X: in desktop mode, the dock and menu bar stay hidden. 
- ... other issues [here](https://github.com/DIP-SEM/OpenBoard/issues?q=is%3Aopen+is%3Aissue+label%3Abug)