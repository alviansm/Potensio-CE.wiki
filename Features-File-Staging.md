# Feature: File Staging

## Overview
File Staging allows you to prepare files before committing them. It’s similar to how Git stages files, but focused on productivity and organization. I've developed this since it's easy to miss-copy things in different directory prior paste or cut them in a new directory. Additionally, I've usually rename files or directories in bulk for a similar file context.

Some action (via Buttons in Ribbon):
- Copy-Paste staged files in a directory
- Cut staged files in a directory
- Bulk rename staged files (This allow you to rename staged files into a new one, and add numbering after it)
- Move staged files to recycle bin
- (Utilities) Clear staged file list

**Beware:** We've implemented check if the file is important and naturally OS should not allow important files or directories, but avoid staging OS-critical files.

**Note:** I usually copy-paste or cut files first prior staging them. Paste files will automatically update the staged file directory. We could cross-check this via context menu, by right click the staged files item, then open in explorer.

![Screenshot of File Staging UI](assets/snapshot-fileStaging-rightClick.png)

---

## How to Use

- Drag file from Explorer or similar, then drop those files into the Potensio's window area
- User could trigger Potensio Window by wiggling the cursor after dragging the files (don't drop yet)
- Right click an item in the list to:
    - Remove files from staging
    - Open file (using default app)
    - Show in Explorer

![Animated GIF of triggering Potensio via wiggle](assets/file-staging-wiggleTrigger.gif)

**Note:** User could toggle the wiggle trigger via `Settings` page that could be clicked in sidebar, then `General` -> `Triggers` -> Check or uncheck the `Cursor wiggle` since enabling this continously could trigger unwanted window show up. 

---

## Tips & Shortcuts
- Toggle wiggle cursor to call Potensio when we want to add files into staged files

---

## FAQ
**Q: What happens if I close the app before confirming?**  
A: Staged files are cleared since for now, it's non-presistent data. 

---

## Related Links
- [Features Overview](Features.md)  
- [Report an Issue](https://github.com/alviansm/Potensio-CE/issues)  
