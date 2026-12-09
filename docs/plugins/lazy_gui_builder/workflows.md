# User Workflows

Step-by-step operational guide for authoring, organizing, inspecting, animating<sup>Pro</sup>, exporting, and importing interfaces inside Roblox Studio.

---

## Opening the Plugin Workspace

**Where to find it:** Roblox Studio **Plugins** tab → **Lazy GUI Builder** toolbar  
**Required Selection:** _None._

1. Click **Elements Provider** *(Tooltip: "Toggle Elements Provider")* to open the floating element creation palette (`132 px` tall; drag its right handle between `130 px` and `1210 px` wide).
2. Click **UI Tree** *(Tooltip: "Toggle UI Tree")* to open the floating hierarchy outliner (`400 px` tall; drag its title bar to reposition or right handle to widen from `250 px` minimum).
3. Click **Properties Editor** *(Tooltip: "Toggle Properties Editor")* to open the native [DockWidgetPluginGui](https://create.roblox.com/docs/reference/engine/classes/DockWidgetPluginGui) inspector (docked Right by default, `300 × 400 px` initial floating size, `250 × 200 px` minimum; drag the middle column divider to resize label vs. input widths).

!!! warning "Edit Mode Only"
    **Lazy GUI Builder** runs exclusively in Roblox Studio **Edit Mode** and does not load during an active **Play Test** or **Run** session. Stop any running test session before opening the workspace panels, editing designs, or exporting builds.

---

## Adding Elements to the Canvas

**Where to find it:** **Elements Provider** palette  
**Required Selection:** _None._

1. Press and hold `MouseButton1` on any of the `10` supported [GuiObject](https://create.roblox.com/docs/reference/engine/classes/GuiObject) cards (`Frame`, `TextLabel`, `TextButton`, `TextBox`, `ImageLabel`, `ImageButton`, `ScrollingFrame`, `CanvasGroup`, `VideoFrame`, `ViewportFrame`).
2. Drag across the stage—a translucent green `100 × 100 px` preview tracks your cursor.
3. Release `MouseButton1` to place the element:
    - Every element dragged from **Elements Provider** spawns at the stage root as a top-level container by default, regardless of any active selection. *(To nest elements inside another container, drag rows onto a target row inside the **UI Tree**.)*
    - On notched mobile previews, placement automatically accounts for active safe-area side padding so the element lands exactly under the ghost preview.

### Live Canvas Feedback

- **Selection Flash:** Selecting a visible element pulses a highlight `10` times at `0.2s` intervals (`~2.0s`). Inside layout containers (`UIListLayout`, `UIGridLayout`, `UIPageLayout`), the highlight displays as an overlay so sibling order is unaffected.
- **AnchorPoint Marker:** Focusing/editing `AnchorPoint` (or scrubbing `AnchorPoint` dials<sup>Pro</sup> and running AnchorPoint macros<sup>Pro</sup>) shows a `6 × 6 px` dark circle (`1.5 px` white ring, `2 × 2 px` red dot) at the live anchor coordinates, auto-hiding after `3s`.
- **Toast Notifications:** Validation errors and confirmation alerts slide in at the top (`330 × 40 px`), pause for `1.5s`, and fade cleanly.

---

## Alignment Guides, Grid Overlay<sup>Pro</sup> & Snapping<sup>Pro</sup>

**Where to find it:** **Properties Editor** → **Transform** → **Position** / **Size** / **Rotation** (`⚙` gear icons)  
**Required Selection:** Any visible element in the workspace.

1. Drag the **Position** or **Size** 2D trackpad (or scrub its X/Y dials) to activate live canvas guides against stationary visible elements (hidden elements and descendants of the dragged element are ignored):
    - **Edge, Center & Anchor Guides:** Dual-tone Neon Red-Orange lines illuminate whenever `Min`, `Center`, `Max`, or `AnchorPoint` aligns within `1 px`.
    - **Equal-Padding & Distance Pills:** Positive opposing parent margins matching within `1 px` automatically render gap stems (`15 px` clearance) and pixel pills (for gaps `>= 30 px`). Enable **Always Show Alignment** in the Position or Size `⚙` modal to view all non-negative parent edge distances continuously.
2. Scrub **Rotation** to project `4` full-canvas angled guidelines extending from all four edge midpoints along `Rotation` and `Rotation + 90°`.
3. Configure snapping<sup>Pro</sup> inside the **Position** or **Size** `⚙` modal:
    - Enable **Grid Snapping**<sup>Pro</sup> (`Grid Size` `2 – 128 px`, default `10 px`) to render parent-aligned snap gridlines.
    - Enable **Element-Aware Snapping**<sup>Pro</sup> (Position `⚙`, default threshold `4 px`) to snap edges, centers, and anchors in priority order: **Tier 1** immediate siblings → **Tier 2** same top-level root component → **Tier 3** any other visible element → **Fallback** nearest grid line within **Snapping Threshold**.

---

## Managing the UI Tree & History

**Where to find it:** **UI Tree** toolbar & hierarchy rows  
**Required Selection:** Optional depending on action.

### Toolbar Actions

- **Deselect (`□`):** Clears active element selection.
- **Undo (`↩`) / Redo (`↪`):** Steps backward or forward through workspace edit history.
- **Trash Drop-Zone (`🗑️`):** Drop a dragged node here to delete it and all descendants (glows red on hover).
- **Duplicate Drop-Zone (`🗄️`):** Drop a dragged node here to deep-duplicate it and all descendants (glows green on hover; remaps internal Custom VisualEffect Producer/Consumer links<sup>Pro</sup> automatically).
- **Export Build (`📤`):** Opens the **Export Build** dialog.
- **Import Build (`📥`):** Opens the **Import Build** dialog.
- **Toggle All Visibility (`◉` / `○`):** Toggles visibility of the live stage preview globally.

### Row Gestures & Reparenting

1. Click any row to select it and edit on the **Properties Editor**, or click its expand arrow to reveal nested children (containers with multiple children display a subtle `1 px` guide border around their expanded group).
2. Press and hold `MouseButton1` on a row for `1.0s` to lift it as a drag ghost.
3. Release `MouseButton1` over your intended destination:
    - **Another Row (hold hover `0.5s`):** Reparents the dragged element inside that container while preserving its visual screen position and size *(if the destination has a layout modifier such as `UIListLayout` or `UIGridLayout`, the layout takes ownership of child placement)*.
    - **Itself, Empty Space, or Outside UI Tree:** Releasing back over the dragged row itself, over blank areas with no target row hovered, or outside the **UI Tree** window promotes/detaches it to become a **root container**.
    - **Trash (`🗑️`) / Duplicate (`🗄️`):** Deletes the subtree or deep-duplicates it to the root level.

!!! warning "Validation Rule"
    Dropping a parent container inside one of its own descendants would create an invalid circular hierarchy, so it is blocked automatically—the drag cancels with no changes made and shows the error toast `"Node Reparenting Failed. Invalid Target Node."`.

!!! info "Undo / Redo"
    Edit history retains up to `1000` deep snapshots. Continuous dial/trackpad scrubs group into a single snapshot upon release, and branching redo timelines are restored automatically if you undo back past a branch point.

---

## Editing Properties, Color/Gradient Modals & Macros<sup>Pro</sup>

**Where to find it:** **Properties Editor**  
**Required Selection:** Any element in the **UI Tree**.

### Inspector Inputs & Sub-Editors

- **Text & Tuple Fields:** Edit `string`, `number`, [UDim2](https://create.roblox.com/docs/reference/engine/datatypes/UDim2), [UDim](https://create.roblox.com/docs/reference/engine/datatypes/UDim), [Vector2](https://create.roblox.com/docs/reference/engine/datatypes/Vector2), and [Vector3](https://create.roblox.com/docs/reference/engine/datatypes/Vector3) values and press ++enter++ (or click away) to commit. Out-of-range numbers clamp cleanly; malformed syntax shows a top error toast without altering your UI.
- **Precision Dials & Trackpads:** Scrub smoothly at 60 FPS, or click the adjacent/centered `⚙` button to tune sensitivity (persisted per place; Free includes `Position`, `Size`, and `Rotation` controls, while non-Transform property/modifier dials are Pro-only).
- **Color Picker (`360 × 224 px`):** Click any [Color3](https://create.roblox.com/docs/reference/engine/datatypes/Color3) swatch to pick Hue, Saturation/Value, RGB, or Hex. Use the **Screen Eyedropper** by dragging onto any Studio UI element for `BackgroundColor3`, or hold ++shift++ + Drag for `TextColor3` / `ImageColor3`.
- **Gradient Editor (`360 × 308 px`):** Click any [ColorSequence](https://create.roblox.com/docs/reference/engine/datatypes/ColorSequence) swatch to manage `2 – 20` color stops (endpoint stops `0` and `1` stay pinned; integrated Color Picker + `Drag`/`Shift+Drag` Eyedropper included).
- **Transparency Editor (`300 × 182 px`):** Click any [NumberSequence](https://create.roblox.com/docs/reference/engine/datatypes/NumberSequence) swatch to place `2 – 20` opacity keypoints (interior stop times clamp within `[Prev.Time + 0.01, Next.Time - 0.01]`).

### One-Click Layout & Typography Macros<sup>Pro</sup>

Expand **Macros**<sup>Pro</sup> in the inspector to apply lossless visual conversions (each pushes an Undo snapshot):

- **Scale ↔ Offset Unit Converters:** Convert `Position`, `Size`, `CanvasSize`, `TileSize`, `UIPadding`, `UICorner`, `UIListLayout.Padding`, `UIGridLayout` (`CellPadding`, `CellSize`), `UIStroke` (`Thickness` ↔ `ScaledSize`/`FixedSize`, `BorderOffset`), active VisualEffect Outline strokes, and `UIShadow` (`BlurRadius`, `Offset`, `Spread`) without changing rendered pixel dimensions.
- **AnchorPoint Macros:** Click **Auto-Detect AnchorPoint** to snap to the nearest corner/edge/center (`0`, `0.5`, `1`) with zero visual jump, or **Center AnchorPoint** for `(0.5, 0.5)`.
- **Auto-Center X / Auto-Center Y:** Centers the element inside its parent while respecting `Rotation` and preserving Scale/Offset modes.
- **Lock Aspect Ratio / AutoBounds / Text AutoScale:** Toggle proportional aspect locking, clamp responsive growth/shrink bounds (`0 – 100%`, floored `>= 1 px`), or enable `TextScaled` with `MinTextSize` (`1 – 50 pt`) and inner padding (`0 – 50 px`).
- **Quick ZIndex & Quick LayoutOrder:** Step siblings forward/backward or normalize sibling indices cleanly to `1, 2, 3...`.

### Adding & Removing Modifiers

Expand **Modifiers** at the bottom of the inspector and pick from `+ Add Modifier` (click `X` on a card to remove it):

- Only `UIStroke` and `UIShadow` support multiple instances per element (up to `5` each; an active VisualEffect Outline<sup>Pro</sup> consumes `1` slot of the `UIStroke` budget). Per Roblox's `UIStroke` rules, at most **one** `Contextual` (or `"Dual"`) stroke may exist per element across all `UIStroke` cards and any outline `VisualEffect`<sup>Pro</sup>—additional strokes automatically default to `Border` mode (use distinct `ZIndex` values `1–5` when stacking `Border` layers).
- Layout modifiers (`UIListLayout`, `UIGridLayout`, `UIPageLayout`, `UITableLayout`) are mutually exclusive (`1` per element), and `UIFlexItem` pairs strictly with `UIListLayout`.
- `UITextSizeConstraint` is restricted to text elements (`TextLabel`, `TextButton`, `TextBox`); `UICorner` and `UIPageLayout` cannot be added to `ScrollingFrame`; `UIGradient` cannot be added to `ScrollingFrame` or `TextBox`.

---

## Sharing Custom Visual Effects (Producer / Consumer)<sup>Pro</sup>

**Where to find it:** **Properties Editor** → **Animation**<sup>Pro</sup> → `VisualEffectBodyGradient` / `VisualEffectOutlineStrokeGradient`  
**Required Selection:** Producer element first, then Consumer element(s).

1. Select your source element and set `VisualEffectBodyGradient` or `VisualEffectOutlineStrokeGradient` to [`"Custom"`](reference.md#producer-consumer-custom-gradients). This promotes it to a **Producer** and unlocks its `ColorSequence` gradient editor.
2. Select another element and open the same channel dropdown—select `"Custom_<ProducerName>"` to link it as a **Consumer**.
3. Edit the Producer's `ColorSequence` (or rename the Producer); every linked Consumer reflects the color curve in real time while retaining its own independent `Duration`, `Cooldown`, `Rotation`, rendering mode, triggers, and stroke geometry.
4. To switch back, pick another style on the Consumer—or delete/change the Producer off `"Custom"` to automatically revert linked Consumers to their previous backed-up states.

!!! note "Same-Component vs. Cross-Component Links"
    Consumers can link to a Producer either inside the same root tree or in a separate component (linking across components logs an advisory warning). During export, same-component Consumers stay live-synced to their Producer's gradient, while cross-component Consumers automatically become standalone `"Custom"` elements carrying a copy of the Producer's gradient so the exported file has no external cross-tree dependencies.

---

## Exporting Your Build (`Export Build`)

**Where to find it:** **UI Tree** toolbar → `Export Build (📤)`  
**Required Selection:** Select the root element in the **UI Tree** (defaults **Component Name** to the sanitized element name, or `"MyUI"`).

1. Enter a valid **Component Name** (alphanumeric + underscores, cannot start with a digit).
2. Choose a target format *(Free exports only to `React-Luau`)*:
    - **`Skeleton`**<sup>Pro</sup> *(Default in Pro)*: Outputs resting Roblox UI instances directly under a [ScreenGui](https://create.roblox.com/docs/reference/engine/classes/ScreenGui) (`IgnoreGuiInset = true`, `ScreenInsets = Enum.ScreenInsets.DeviceSafeInsets`) with zero scripts or framework dependencies—ready for `StarterGui`. Preserves active animation and `VisualEffect` metadata<sup>Pro</sup> as Roblox Instance Attributes (plus `NodeId` on `Custom` VisualEffect Producers) for round-trip re-import.
    - **`React-Luau`**: Outputs both an embeddable **Passive** component (`<ComponentName>_Component`) and a standalone **Active** GUI host (`<ComponentName>_GUI`), plus shared client dependencies. Leave **Export with Framework** checked (default) unless you already have your framework of choice deployed.
3. Click **Export**.

### Generated Studio Explorer Layout

```text
ServerStorage/
└── Lazy_GUI_Builder_Outputs/
    ├── Settings                              (StringValue: persisted project preferences)
    ├── Skeleton/                             (Pro Only)
    │   └── <ComponentName>                   (ScreenGui: static instances + preserved attributes)
    └── React_Luau/
        ├── Passive_Components/
        │   └── <ComponentName>_Component     (ModuleScript: embeddable React component)
        └── Active_Standalone_GUIs/
            └── <ComponentName>_GUI           (ModuleScript: standalone GUI host & runtime API)

StarterPlayer/
└── StarterPlayerScripts/
    └── Lazy_GUI_Builder_Dependencies/        (Auto-deployed client dependencies)
        ├── Framework/
        │   └── React_Luau                    (Deployed when Export with Framework is checked)
        ├── Runtime/                          (Pro Only)
        │   └── AnimationRuntime              (Deployed/tree-shakin when animated exports exist)
        └── PropertyValues/
            └── ValueBoundary                 (Deployed on UI framework export for runtime clamping)
```

!!! danger "Overwrites Existing Output"
    Exporting under an existing **Component Name** and target replaces the previous generated module or `ScreenGui`<sup>Pro</sup> in `ServerStorage` and reconciles shared animation presets<sup>Pro</sup> in `StarterPlayerScripts`. Always assign distinct **Component Name**s to distinct animated<sup>Pro</sup> GUIs.

!!! warning "Validation Rule"
    Both `Skeleton`<sup>Pro</sup> and `React-Luau` enforce identifier (`^[%a_][%w_]*$`), unique-per-parent sibling naming, and reserved handle-name rules. Invalid elements abort export with an `"Export Failed. [Reason]"` notification banner.

!!! warning "Plugin Permission Required"
    Script generation and dependency deployment require Roblox Studio **Script Injection** permission.

!!! note "Auto-Deployed Dependencies"
    `ServerStorage` does not replicate to players at runtime. Move or copy generated `<ComponentName>_GUI` and `<ComponentName>_Component` modules into `ReplicatedStorage` (or `StarterPlayerScripts`), keep `StarterPlayerScripts/Lazy_GUI_Builder_Dependencies` in place, and `require()` them from a `LocalScript`. *(For `Skeleton`<sup>Pro</sup>, copy the `ScreenGui` directly into `StarterGui`.)*

---

## Importing Designs (`Import Build`)

**Where to find it:** **UI Tree** toolbar → `Import Build (📥)`  
**Required Selection:** Select a compatible script or UI instance in Studio's **Explorer** window while the modal is open.

1. Check the live status badge inside the dialog:
    - **From Script (Blue Badge):** Any exported `<ComponentName>_Component` or `<ComponentName>_GUI` `ModuleScript`. Performs a 100% lossless restore including properties, Modern Fonts<sup>Pro</sup>, all 15 modifiers, animations<sup>Pro</sup>, VisualEffects<sup>Pro</sup>, and `Custom` links<sup>Pro</sup>.
    - **From Studio Instance (Green Badge):** Any native `GuiObject`, `ScreenGui`, or `Folder` containing supported UI elements (including `Skeleton` exports<sup>Pro</sup>). Restores all `10` element classes, `15` modifiers (including nested shadow gradients), active animation and `VisualEffect*` Attributes<sup>Pro</sup>, and Producer `NodeId` links<sup>Pro</sup> while skipping unsupported children, disambiguating duplicate sibling names (`_2`, `_3`), and normalizing deprecated enums.
    - **Invalid Selection (Orange / Red Badge):** Empty or unsupported selection; **Import** stays disabled.
2. Pick an **Import Mode**:
    - **`Append`** *(Default)*: Adds the imported tree as a new root node/element alongside your existing canvas, regenerating IDs on collision.
    - **`Replace Selected`**: Replaces the currently selected UI Tree node(s)/element(s) and its subtree in-place (requires an element selected in the **UI Tree**).
    - **`Replace All`**: Clears the entire workspace canvas and loads the imported tree with its original IDs preserved.
3. Click **Import**.

!!! danger "Overwrites Existing Output"
    **`Replace Selected`** destroys the selected subtree on the canvas and detaches external consumers if a replaced Custom VisualEffect Producer<sup>Pro</sup> is removed or switched off `"Custom"`. **`Replace All`** wipes the entire current canvas workspace (both record an Undo snapshot).
