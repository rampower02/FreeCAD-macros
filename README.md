# FreeCAD macros for 3D printing projects

Three macros that take care of the repetitive parts of a 3D printing project in FreeCAD: creating the folders, exporting the parts to the slicer and taking pictures of them.

They are vibe coded: the code was written with AI, and tested by a human on real projects.

![Picture taken with the Image Wizard, with the model tree on the left](images/example.png)

## The macros

### Project Setup (`setupMacro.FCmacro`)

Creates the folders of a new project and saves the document in it. You choose which folders you want.

![Window of Project Setup](images/setupMacro.png)

### Export Wizard (`exportMacro.FCmacro`)

Exports many objects at once, each one to its own file.

- Choose between the selected objects, the visible ones or all of them, with or without those referenced from other documents.
- Tick the formats you need: STEP, STL, 3MF, OBJ, IGES, DXF, BREP and GLTF.
- Open the result in one or two slicers (3MF if possible).
- Your choices are remembered.

![Window of the Export Wizard](images/exportMacro.png)

### Image Wizard (`imageWizard.FCmacro`)

Takes clean pictures of the parts, up to 8K, from the angle you choose.

- Capture a single object, each visible object, or every object of the document, hidden ones too.
- Add one picture of all the visible objects together.
- Add the model tree or the name of the object to the picture, or make the background transparent.
- Spreadsheets can be captured too.
- After the capture, visibility, colors and transparency are put back as they were.

![Window of the Image Wizard](images/imageWizard.png)

## Installation

1. On this page click **Code**, then **Download ZIP**, and extract the file.
2. In FreeCAD open **Macro > Macros...** and look at the **User macros location**.
3. Copy the three `.FCmacro` files into that folder.
4. Open **Macro > Macros...** again, select a macro and click **Execute**.

To have a button for each macro, open **Tools > Customize > Macros**, create an action for it, and then add it to a toolbar from the **Toolbars** tab.

## Good to know

- Save the document before running the Export Wizard or the Image Wizard: they need to know where the project is.
- Files go in the folders created by Project Setup (`STEP files`, `STL file`, `3mf`, `Images`...), next to the `FreeCAD models` folder. Small differences in the folder names are recognised, and the window shows the destination before anything is saved.
- Existing files are never replaced without asking.
- The Export Wizard saves the document before exporting.
- Tested with FreeCAD 26.3 on Windows and Linux.

## Problems and ideas

Please open an [issue](https://github.com/rampower02/FreeCAD-macros/issues) and write your FreeCAD version, your operating system and what happened.

## License

[GPL 3](LICENSE)
