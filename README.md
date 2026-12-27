![ShapeJet — Relaxing 3D Modeling](Assets/banner-500x80.png)

# ShapeJet: Relaxing 3D Modeling

ShapeJet is a simple, fast 3D modeling app for Windows, Android, iPhone, and iPad.

Design practical parts, experiment with shapes, and prepare models for 3D printing. Start with parametric objects, adjust their dimensions, and combine them using Boolean operations.

Work offline, without an account, using mouse, keyboard, or touch controls.

## Download

Get ShapeJet from the official store for your device:

| Platform | Download |
| --- | --- |
| iPhone & iPad | [Download on the App Store](https://apps.apple.com/app/id6852762297) |
| Android | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.hippogames.shapejet) |
| Windows | [Get it from Microsoft Store](https://apps.microsoft.com/detail/9PJ58X244X13) |

ShapeJet was previously called ChillCAD and uses separate store listings. The new listings become available after publication. To bring your work across, export editable JSON projects from ChillCAD and import them into ShapeJet before uninstalling the old app.

## Documentation

Visit the [ShapeJet Wiki](https://github.com/hippogamesunity/ShapeJet/wiki) for documentation, [getting started](https://github.com/hippogamesunity/ShapeJet/wiki/Getting-started), and [controls and keyboard shortcuts](https://github.com/hippogamesunity/ShapeJet/wiki/Controls-and-keyboard-shortcuts).

This page and the wiki describe the current development build. Store releases may not include every feature yet.

## Key features

- **Parametric shapes and parts.** Create basic solids, gears, internal and external threads, springs, tires, propellers, grids, text, and more. Adjust each shape through its own parameters.
- **Boolean modeling.** Combine solids, subtract holes, and intersect volumes using masks. Combined objects preserve their source shapes, allowing you to separate them for further editing.
- **Sketch and extrude.** Draw a closed 2D outline, edit its vertices and coordinates, and give it thickness to create a custom part.
- **Precise transforms.** Set dimensions, position, rotation, and scale numerically. Use grid snapping, mirror objects, and place parts on the workplane.
- **Smart duplication.** Repeat movement, rotation, and scaling to create patterns of objects.
- **Linked objects.** Reuse a part in multiple places and update its linked instances together.
- **Experimental deformations.** Preview and apply twists or vary the scale between an object's base and top. The original geometry is preserved for resetting the deformation.
- **Organized projects.** Work with multiple tabs, arrange projects in folders, and manage objects through a hierarchy with grouping, visibility, and locking.
- **Autosave and undo/redo.** Keep your work saved and revisit earlier modeling steps.
- **Offline workflow.** Modeling, local saving, and file export work without an account or an internet connection.

## Import and export

Import **STL, FBX, and 3MF** models into your project, or turn **SVG** artwork into extruded geometry.

Export an entire project or selected parts as **STL, 3MF, or FBX**. On Windows and macOS, [send models directly to a compatible slicer](https://github.com/hippogamesunity/ShapeJet/wiki/Send-to-a-slicer), including **Bambu Studio** and **OrcaSlicer**, and resend your latest changes. You can also open an exported STL or 3MF in your preferred slicer.

Save editable projects in ShapeJet's native **JSON** format to retain their structure and parameters.

## AI agents and MCP

The desktop app includes a local MCP server for inspecting and editing models,
controlling the interface, capturing screenshots, and saving projects.

### Connect

1. Open **Settings → Additional settings → Connect AI agent (MCP)**.
2. Enable **MCP server**.
3. Connect using **Streamable HTTP** and the URL shown in ShapeJet.

Default URL: `http://127.0.0.1:8231/mcp`

No token or Authorization header is required. If the default port is busy,
use the actual URL displayed in the main menu.

The MCP client must run on the same computer as ShapeJet.

### Instructions for agents

First call `csg_get_state` and read `csg://guide`.
Inspect `csg_list_shapes` and `csg_get_shape` before modeling.

Preserve the current project. Poll `csg_job` until long operations finish,
verify results with `csg_screenshot`, and save using
`csg_project` with `action=save`.

Coordinates are XYZ with Z up. Lengths are in millimeters.

Use `csg_ui` to inspect and operate the interface.
Use `csg_screenshot` with `view=interface` to capture the complete UI.

### Local access

While enabled, local programs can read and modify projects through MCP.
The server listens only on loopback and validates Host and browser Origin.
Disable the server in settings to stop access.

For details, see [AI and MCP](https://github.com/hippogamesunity/ShapeJet/wiki/AI-and-MCP).

## Feedback

Report bugs and suggest features in [GitHub Issues](https://github.com/hippogamesunity/ShapeJet/issues). Read the [Privacy Policy](https://github.com/hippogamesunity/ShapeJet/wiki/Privacy-Policy) for information about data handling.

Created by **Hippo Games**.
