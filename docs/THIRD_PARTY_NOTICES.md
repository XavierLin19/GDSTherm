# GDSTherm 3.0: third-party software and source information

GDSTherm is distributed subject to the accompanying GDSTherm-LICENSE.txt.
That license applies to GDSTherm's own code. It does not supersede the
licenses or rights that apply to third-party libraries. Full license texts
supplied by the runtime distributions and the Python runtime are in the
third_party directory. The exact platform dependency versions are recorded
there alongside the license files.

## Qt, Qt for Python and Chromium

This program uses dynamically loaded Qt and Qt for Python (PySide6 and
Shiboken) components, copyright The Qt Company Ltd. and contributors.
Qt WebEngine also contains Chromium and other separately licensed code.
Use of the applicable LGPL components permits recipients to modify or
replace those libraries with compatible builds and to reverse engineer
the application as needed to debug those modifications. Nothing in the
GDSTherm license limits those LGPL rights. The DLLs/shared libraries and
Python extensions are separate files below the bundled _internal directory;
use an ABI-compatible build and keep the related components in sync.

Exact corresponding upstream source, including its license/build materials:

- [Qt 6.12.1](https://download.qt.io/official_releases/qt/6.12/6.12.1/single/qt-everywhere-src-6.12.1.tar.xz)
- [Qt for Python / PySide6 and Shiboken 6.12.1](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/)
- [Qt WebEngine 6.140.0, including the bundled Chromium sources](https://download.qt.io/official_releases/qtwebengine/6.140/6.140.0/src/qtwebengine-everywhere-src-6.140.0.tar.xz)
- [Qt WebEngine licensing and third-party notices](https://doc-snapshots.qt.io/qtwebengine/qtwebengine-licensing.html#third-party-licenses)
- [Chromium patch versions used by Qt WebEngine](https://wiki.qt.io/QtWebEngine/ChromiumVersions)

The copied GNU license texts in third_party include LGPL 2.1 and 3.0 and GPL 3.0.
The Qt Project's third-party source files and licensing index identify the
individual Chromium/PDFium/FFmpeg components and their terms.

## Geometry and numerical libraries

- [KLayout 0.30.14](https://github.com/KLayout/klayout/releases/tag/v0.30.14):
  separately licensed under the bundled terms; GDSTherm uses its Python
  module. See [KLayout's Python-module license explanation](https://www.klayout.de/license.html).
- [Gmsh 4.15.2](https://gmsh.info/): used for finite-element meshes and
  selected geometry exports; Gmsh and its dependencies have their own
  distribution terms and notices.
- Manifold3D, NumPy, SciPy, Shapely/GEOS, trimesh, meshio, PyInstaller,
  and other included packages retain their own copyright and license terms.
  Refer to the installed-platform license copies and version inventory.
