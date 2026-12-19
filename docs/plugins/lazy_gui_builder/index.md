# Lazy GUI Builder

**Type:** Studio Plugin + Runtime Output

_Design, animate, and export responsive Roblox Studio interfaces visually—either as clean static instances or as typed runtime modules with zero boilerplate._

!!! note "Free vs. Pro Edition Scope"
    Sections, features, and properties marked with <sup>Pro</sup> across this documentation are exclusive to **Lazy GUI Builder Pro**. Unmarked features are available in both **Free** and **Pro**.

---

## Overview

Lazy GUI Builder combines a visual Roblox Studio layout workspace with a modular code generator and a lightweight client animation runtime<sup>Pro</sup>. Instead of toggling back and forth between manual property panels, pixel math, and hand-written `TweenService` boilerplate, you arrange elements visually on a live canvas, audition hover/click/entrance/exit reactions immediately in Edit Mode<sup>Pro</sup>, and export production-ready assets straight into your project.

The plugin works entirely inside Roblox Studio's **Plugins** toolbar during authoring and leaves zero editor UI behind in published games. Depending on your edition and project architecture, designs can be exported along two tracks:

- **Skeleton Export**<sup>Pro</sup> — behaves like a clean architectural blueprint. It outputs plain, static Roblox UI instances (`ScreenGui` and child elements) with native device-safe insets, ready to drop straight into `StarterGui` for custom hand scripting, while keeping your animation and visual-effect settings<sup>Pro</sup> attached as metadata attributes so the design can be imported back into the plugin cleanly at any time.
- **React-Luau Export** — behaves like a prefabricated widget factory. It generates both standalone **Active GUIs** (self-contained hosts you mount, show, hide, update, and listen to from a `LocalScript`) and reusable **Passive Components** (lightweight building blocks that plug into larger interfaces or custom hosts), backed by a shared runtime for animations<sup>Pro</sup>, visual effects<sup>Pro</sup>, safe areas, and value validation.

!!! info "Supported Devices"
    Exported interfaces and responsive layouts currently target **PC, laptops, and compact/small portable screen devices** (such as smartphones and similar handheld touchscreens). **Consoles, VR, and other devices outside this scope are not yet supported.**

---

## Installation & Studio Permissions

1. Install **Lazy GUI Builder** exclusively from the Creator Store. No other sources supported.
2. Open any place in Roblox Studio and switch to the **Plugins** ribbon tab to find the **Lazy GUI Builder** toolbar.
3. Grant **Script Injection** permission when prompted on your first export.

!!! note "Studio Only"
    All canvas tools, palettes, alignment guides, inspectors, previews, and import/export dialogs operate strictly inside Roblox Studio Edit Mode. Players never download or execute the plugin itself.

!!! warning "Plugin Permission Required"
    Exporting generated modules, deploying shared client dependencies, and saving per-place dial preferences create and update `Folder`, `StringValue`, and `ModuleScript` instances inside `ServerStorage` and `StarterPlayerScripts`. Enable **Script Injection** for the plugin when Roblox Studio requests permission.

!!! warning "Desktop Display Requirement"
    All plugin windows, modals, and precision dials use fixed pixel proportions so hitboxes and trackpads stay accurate on high-resolution displays. Authoring requires a monitor resolution of at least **1920 × 1080 (1080p)**—use Roblox Studio's Device Emulator exclusively to test your canvas design, not to shrink the plugin windows.

---

## External Dependencies

- **For `Skeleton` Exports**<sup>Pro</sup>: _None._ Exported `ScreenGui` trees are pure native Roblox instances with zero script or framework dependencies.
- **For `React-Luau` Exports:** Automatically deployed and managed inside `StarterPlayer > StarterPlayerScripts > Lazy_GUI_Builder_Dependencies`:
    - **React-Luau Framework** (`Framework/React_Luau`): Included when **Export with Framework** is enabled in the export dialog so generated modules mount and compose without manual package setup.
    - **Shared Animation Runtime** (`Runtime/AnimationRuntime`)<sup>Pro</sup>: Created and pruned automatically whenever at least one exported component in `ServerStorage` uses animations or VisualEffects.
    - **Shared Viewport Runtime** (`Runtime/ViewportRuntime`): Created and pruned automatically whenever at least one exported component in `ServerStorage` contains a [`ViewportFrame`](https://create.roblox.com/docs/reference/engine/classes/ViewportFrame) *(plus a sparse [`ReplicatedStorage`](https://create.roblox.com/docs/reference/engine/classes/ReplicatedStorage) `> <ComponentName>_ViewportAssets` folder when [staged 3D subjects](reference.md#viewportframe-3d-staging-worldmodel-cameramode) use `AssetID` or migrated Studio models)*.
    - **Runtime Value Validator** (`PropertyValues/ValueBoundary`): Deployed alongside exported modules to validate input types and clamp out-of-range property writes cleanly at runtime.

!!! warning "Only Move Exported Outputs — Leave Shared Dependencies Untouched"
    Only your exported UI assets inside `ServerStorage > Lazy_GUI_Builder_Outputs` (`Skeleton`<sup>Pro</sup> `ScreenGui` trees and `React_Luau` `_GUI` / `_Component` modules) are safe to move wherever your project needs them (such as `StarterGui`, `ReplicatedStorage`, or client script folders). Leave `StarterPlayer > StarterPlayerScripts > Lazy_GUI_Builder_Dependencies` (`Framework`, `Runtime`, and `PropertyValues`) untouched in its default location—unless you know what you are doing—because exported modules require those exact client paths and future exports manage and overwrite that folder automatically. Similarly, keep any generated `ReplicatedStorage > <ComponentName>_ViewportAssets` folder inside [`ReplicatedStorage`](https://create.roblox.com/docs/reference/engine/classes/ReplicatedStorage) so clients can replicate `AssetID`/migrated [`ViewportFrame`](reference.md#viewportframe-3d-staging-worldmodel-cameramode) models cleanly.

---

## Key Features

### Clean UI Preview

Unlike traditional UI editors that crowd your workspace with floating tool cards, resize gizmos, and persistent drag handles sitting directly over your artwork, Lazy GUI Builder prioritizes an unobstructed, true-to-game preview. Because `Position`, `Size`, and `Rotation` are driven remotely via [trackpads and precision dials](reference.md#macros-and-dials) in the **Properties Editor**, zero drag handles or permanent adornments clutter the stage—[alignment guides, equal-padding measurements, and snap gridlines](workflows.md#alignment-guides-grid-overlaypro-snappingpro)<sup>Pro</sup> appear only while actively dragging *(and selection flashes / anchor markers fade away automatically)*, letting you inspect exactly what will render in the live game.

### Exact Gameplay Screen Alignment

Place and compose UI elements directly across the live Roblox Studio viewport window at their real screen coordinates—with automatic safe-area awareness on notched mobile previews—instead of inside a disconnected wireframe box. Because the canvas shares the actual gameplay screen behind it, you can immediately judge which screen regions a HUD, menu, or dialog covers and ensure critical player sightlines stay clear before ever hitting Play.

### Dual-Track Export (Static Blueprints<sup>Pro</sup> & Typed Modules)

Choose between clean [`Skeleton`](workflows.md#exporting-your-build-export-build)<sup>Pro</sup> instance trees ready for `StarterGui` or full [`React-Luau`](workflows.md#exporting-your-build-export-build) modules (`Active` standalone GUIs and embeddable `Passive` components). Think of `Skeleton`<sup>Pro</sup> as handing you finished raw parts for manual wiring, while `React-Luau` delivers pre-wired panels with built-in animations<sup>Pro</sup>, safe-area margins, and dot-navigated Luau APIs.

### Live Canvas & Intelligent Alignment

Design with real-time [`MouseHover`](reference.md#mousehover-47-total-46-active-none) reactions<sup>Pro</sup>, [Modern Fonts with OpenType features](reference.md#modern-typography-opentype-features-pro-only)<sup>Pro</sup> *(Free uses the `52`-entry legacy font set with live hover preview)*, and layered [shadows](reference.md#uishadow-shadowgradient)/[strokes](reference.md#supported-modifiers-15-classes-95-properties) right inside Edit Mode. While dragging `Position`, `Size`, or `Rotation` controls, the canvas projects high-contrast alignment guides, optional equal-padding distance pills, configurable snap grids<sup>Pro</sup>, and [3-tier snapping](workflows.md#alignment-guides-grid-overlaypro-snappingpro)<sup>Pro</sup> prioritizing nearby siblings before wider ancestors.

### Layered Animation & VisualEffects Studio<sup>Pro</sup>

Every element supports four coordinated animation tiers (**[Visibility](reference.md#visibilityin-visibilityout-187-each-186-active-none)**, **[ButtonClick](reference.md#buttonclick-44-total-43-active-none)**, **[MouseHover](reference.md#mousehover-47-total-46-active-none)**, and **[StaticLoop](reference.md#staticloop-247-total-246-active-none)**) plus dual-channel **[VisualEffects](reference.md#element-visualeffect-presets-catalog)** (**Body Gradient** and **Outline Stroke Gradient**) with [five motion modes](reference.md#visualeffect-properties-triggers) and custom [Producer/Consumer sharing](reference.md#producer-consumer-custom-gradients). Like a stage director, a [strict priority order](reference.md#priority-pyramid-container-exit-rules) ensures urgent transitions—such as clicks or exits—cleanly override idle loops without drifting off your authored resting layout.

### Imperative Gameplay Control Without Re-Render Overhead

Once exported as an Active GUI, the initial tree mounts cleanly and then steps aside: reading or updating [properties](reference.md#property), toggling visibility, running animations<sup>Pro</sup>, and listening to button/input [events](reference.md#signal) happen directly on the live UI elements—like tuning dials on a dashboard directly instead of rebuilding the entire room whenever one gauge moves.

### Lossless Round-Trip Import & Automatic Offset Scaling

[Bring designs back into the plugin](workflows.md#importing-designs-import-build) at any time either from exported scripts (restoring the entire build with 100% fidelity) or from existing native Studio UI instances—including `Skeleton` exports<sup>Pro</sup> whose animation and VisualEffect attributes<sup>Pro</sup> remain intact. Built-in [macros](reference.md#macros-and-dials)<sup>Pro</sup> and automatic [`16 px` offset scaling](reference.md#coordinate-polarity-16-px-responsive-offset-rule)<sup>Pro</sup> adapt layouts cleanly between desktop monitors and notched mobile screens.

---

## Studio vs. Published Game Scope

| Surface | Location in Studio | Included in Published Client? | Role |
| :--- | :--- | :--- | :--- |
| Plugin Toolbar & Editor Panels | Studio Plugins Ribbon & Widgets | No | Interactive layout, snapping<sup>Pro</sup>, inspector, animation previews<sup>Pro</sup>, export/import |
| Per-Place Dial & Macro<sup>Pro</sup> Preferences | `ServerStorage > Lazy_GUI_Builder_Outputs > Settings` | No (`StringValue`, server-only) | Remembers your [gear-menu sensitivities](reference.md#per-place-gear-settings-58-modals-96-fields-in-pro-3-modals-9-fields-in-free) (`58` modals in Pro / `3` in Free) and snapping<sup>Pro</sup> settings per place |
| Exported Designs | `ServerStorage > Lazy_GUI_Builder_Outputs` | Only after moving/copying to `StarterGui`, `ReplicatedStorage`, or `StarterPlayerScripts` | Source output folder for `Skeleton`<sup>Pro</sup> and `React_Luau` builds |
| Shared Client Runtime | `StarterPlayerScripts > Lazy_GUI_Builder_Dependencies` | Yes | Shared framework, consolidated animation<sup>Pro</sup> & [viewport](reference.md#viewportframe-3d-staging-worldmodel-cameramode) engines, and runtime safety guards |

---

## Next Steps

- Walk through [opening the workspace](workflows.md#opening-the-plugin-workspace), [adding elements](workflows.md#adding-elements-to-the-canvas), [alignment & snapping](workflows.md#alignment-guides-grid-overlaypro-snappingpro)<sup>Pro</sup>, [managing the UI Tree & history](workflows.md#managing-the-ui-tree-history), [editing properties, modals & modifiers](workflows.md#editing-properties-colorgradient-modals-macrospro), [sharing custom VisualEffects](workflows.md#sharing-custom-visual-effects-producer-consumerpro)<sup>Pro</sup>, [configuring `ViewportFrame`s](workflows.md#configuring-viewportframes), [exporting](workflows.md#exporting-your-build-export-build), and [importing](workflows.md#importing-designs-import-build) step by step in **[User Workflows](workflows.md)**.
- Look up supported [elements & modifiers](reference.md#supported-ui-elements-modifiers), [plugin-specific concepts](reference.md#plugin-specific-concept), [properties](reference.md#element-properties-reference), [animation](reference.md#element-animation-presets-catalog)<sup>Pro</sup> & [visual effect](reference.md#element-visualeffect-presets-catalog)<sup>Pro</sup> catalogs, [persisted preferences](reference.md#per-place-gear-settings-58-modals-96-fields-in-pro-3-modals-9-fields-in-free), and [runtime mutability](reference.md#runtime-property-mutability-catalog) in **[Reference](reference.md)**.
- Integrate exported `_GUI` and `_Component` scripts into your game with **[API Reference](apis.md)** and **[Examples](examples.md)**.
