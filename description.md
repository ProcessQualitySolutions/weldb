---
name: weldb
version: 0.1.0
license: MIT
requires: [fpdf2]
---
Create, edit, render and export boiler-repair weld maps. A .weldb file is YAML
that is both the 2D weld-map drawing of a boiler panel and its weld record:
panel properties, revision history, and grid views that lay out tubes,
membranes and welds. Takes a panel description or an existing .weldb file.
Produces the .weldb file, an engineering-drawing PDF, and weld CSVs that
include each weld's position on the drawing. The Python library is bundled;
only PDF output needs fpdf2.

When to use: the user works with .weldb files or boiler panel weld maps:
starting a panel, laying out tubes, membranes, ports, clips or dutchman
repairs, producing the PDF drawing, exporting weld lists, or building an
interactive editor for a weld map.
