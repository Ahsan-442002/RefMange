# RefManage

A reference manager for Windows. Keep your references, PDFs and notes in one library on
your own computer, cite them in Microsoft Word, and save articles straight from Chrome.

**[Download the latest version](https://github.com/Ahsan-442002/RefMange/releases/latest)**
(`RefManage-Setup-x.y.z.exe`)

## What it does

- **Library**: references in groups, smart groups and tags; ratings, read/unread, quick
  and advanced search, undo and redo.
- **Add references**: by DOI, PubMed ID, ISBN or arXiv ID; import RIS, BibTeX, EndNote XML
  and PubMed files, or a whole folder of PDFs.
- **PDFs**: a built-in viewer with highlights, notes and drawings saved into the PDF; finds
  free full-text PDFs; names attached files tidily.
- **Duplicates and updates**: finds duplicate references and checks for corrections and
  retractions.
- **Citations**: thousands of citation styles (APA, IEEE, Vancouver, Nature and more).
- **Microsoft Word**: a RefManage tab in Word for inserting citations and a bibliography as
  you write (Word 2010 or later for Windows).
- **Chrome and Edge**: the RefManage Connector extension saves the article you are reading,
  with its PDF, into your library.

## Requirements

- Windows 10 or 11, 64-bit
- About 350 MB of disk space
- For the Word tab: Microsoft Word 2010 or later for Windows, with macros allowed
- For the browser extension: Chrome or Edge 110 or later

## Install

1. Download `RefManage-Setup-x.y.z.exe` from the
   [latest release](https://github.com/Ahsan-442002/RefMange/releases/latest).
2. Run it. Windows may show **"Windows protected your PC"** because the installer is not
   signed yet: click **More info → Run anyway**.
3. Choose where to install and finish. RefManage starts with an empty library in
   `Documents\RefManage`.

### Moving from EndNote or Zotero

Export your library as RIS (or EndNote XML) with the PDFs, then in RefManage use
**Import → Files…**. Linked PDFs next to the export file come along.

### Word tab

In RefManage choose **More → Word add-in… → Install**, then restart Word. A **RefManage**
tab appears in Word's ribbon.

### Chrome extension

1. In RefManage choose **More → Chrome extension… → Show extension folder**.
2. In Chrome open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked**
   and choose that folder.
3. Click the RefManage button in Chrome's toolbar and type the pairing code from
   **More → Chrome extension… → Pair a browser**.

## Updates

RefManage checks this page for new versions when it starts and every few hours. A new version
downloads in the background; you choose when to install it (**Restart and update**). You can
turn the automatic check off, or check yourself, in **More → About RefManage…**.

Only the version check and the download go over the internet. Nothing about your library
leaves your computer.

## Your data

Your library is a single `.rmlib` file, with attached PDFs in a folder beside it. Copy both
to back them up or to move to another computer. Uninstalling RefManage does not delete them.
