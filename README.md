# FreeCAD-macros
Automations (macros) vibe coded for FreeCAD. they are of help mainly for 3D printing.

## Macros

- **setupMacro.FCmacro**: creates the folder structure of a new project and saves the document in it.
- **exportMacro.FCmacro**: exports to STEP, STL and 3MF (more formats can be enabled at the top of the file) and opens the 3MF files in one or two slicers. It always shows the list of what can be exported: the selected objects, the visible ones or all of them, with or without those referenced from other documents. Your choices are remembered.
- **imageWizard.FCmacro**: takes screenshots of a single object, of everything that is currently visible, or of every part, assembly and spreadsheet of the document, each one isolated.

Exported files and images go in subfolders of the project folder. The document has to be saved first.
