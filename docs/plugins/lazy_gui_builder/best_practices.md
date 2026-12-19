# Best Practices

Recommended approaches for clean Studio exports, mobile responsiveness, smooth animations, and high FPS live-game performance.

---

## 1. Mount Hidden First and Defer `Unmount` Until Exit Finishes

Think of `Mount()` and `Unmount()` like plugging a monitor into power, and `Visible()` like pressing its soft sleep button. Powering on or pulling the plug happens instantaneously—only toggling visibility plays your entrance and exit choreography.

### The Problem

```luau
-- Trying to play an entrance animation with Mount(true), then unmounting mid-exit
ShopGUI.Mount(true)
ShopGUI.Visible(false)
ShopGUI.Unmount()
```

**Why this is wrong:** `Mount(true)` skips `VisibilityIn` so initial HUDs appear without stuttering on join, and `Unmount()` destroys the UI on that exact frame—cutting off your `VisibilityOut` animation before a single animation step renders.

### The Solution

```luau
-- Reveal after mounting hidden to trigger entrance, and unmount inside OnVisibilityOut End
ShopGUI.Mount(false)
ShopGUI.Visible(true)

ShopGUI.RootFrame.CloseBtn.Signal.OnClick:Once("Activated", function(): ()
	ShopGUI.RootFrame.Signal.OnVisibilityOut:Once("End", function(): ()
		ShopGUI.Unmount()
	end)

	ShopGUI.Visible(false)
end)
```

**Why this works:** The UI is mounted in an initial hidden state without flashing, smoothly runs the entrance transition when `Visible(true)` fires, and waits until the final exit frame concludes before cleaning up the UI.

---

## 2. Avoid Frequent `Mount()` / `Unmount()` Calls on High-Frequency Events

Never tear down and rebuild an exported `_GUI` on rapid interactions—like hovering across inventory slots, toggling menus, or updating live HUD readouts. Mount the UI once, then reuse it with `.Visible()` / `:Visible()` and `.Property.<PropertyName>:Set()`.

### The Problem

```luau
-- Mounting and unmounting a tooltip UI every time the player hovers over a slot
SlotBtn.Signal.OnHover:Connect("Begin", function(): ()
	TooltipGUI.Mount(true)
	TooltipGUI.RootFrame.Title.Property.Text:Set("Iron Sword")
end)

SlotBtn.Signal.OnHover:Connect("End", function(): ()
	TooltipGUI.Unmount()
end)
```

**Why this is wrong:** Moving the cursor rapidly across multiple slots tears down and rebuilds the entire UI repeatedly—causing frame spikes, cutting off animations, dropping hover states, and discarding signal listeners.

### The Solution

```luau
-- Mount once hidden, then update text and toggle visibility on hover
TooltipGUI.Mount(false)

SlotBtn.Signal.OnHover:Connect("Begin", function(): ()
	TooltipGUI.RootFrame.Title.Property.Text:Set("Iron Sword")
	TooltipGUI.Visible(true)
end)

SlotBtn.Signal.OnHover:Connect("End", function(): ()
	TooltipGUI.Visible(false)
end)
```

**Why this works:** Mounting the UI once and reusing it via `.Property.<PropertyName>:Set()` and `.Visible()` avoids costly teardowns and rebuilds while keeping entrance/exit animations, hover states, and signal listeners intact.

---

## 3. Keep Mobile Layouts Proportional and Within Shadow Budgets

Desktop monitors (`1920 × 1080`), 4K displays, and compact phones handle pixel offsets and layered blurs very differently. Fixed pixel padding that looks subtle on a monitor can swallow half a phone screen, and excessive real-time shadows can strain mobile GPUs.

### The Problem

Designing an entire shop menu with large pixel-based `Size`, `Position`, and `UIStroke.Thickness` (`FixedSize`) values, or placing dozens of stacked `Dual` `UIShadow` cards inside long scrolling item lists.

**Why this is wrong:** Fixed pixel margins clip on smaller viewports and lose crisp edge spacing, while spamming simultaneously visible `UIShadow` instances degrades frame rate on lower-end mobile devices.

### The Solution

- Run the **Scale ↔ Offset** converters inside the **Macros** category for `Size`, `Position`, `CanvasSize`, `TileSize`, `UIPadding`, `UICorner`, `UIListLayout.Padding`, `UIGridLayout`, `UIShadow`, `UIStroke`, and `VisualEffects` Stroke—each macro automatically converts values to proportional `Scale` (and switches `UIStroke` / VisualEffect Outline `StrokeSizingMode` to `ScaledSize` for you).
- Budget layered `UIShadow` cards intentionally instead of spamming them across every item in large scrolling lists.

**Why this works:** Exported Active GUIs automatically pad around mobile camera notches without per-frame polling, proportional units adapt cleanly across DPI ratios, and lean shadow counts keep gameplay at a steady high FPS.

---

## 4. Pass `PreserveCanvasLayout = false` Inside Layout & Scrolling Containers

By default, `:Render(Component)` translates a Passive widget's coordinates as if it were positioned on a full screen—ideal for floating overlays, not items slotted into an automatic list or grid.

### The Problem

```luau
-- Rendering a list card into a UIListLayout with default full-screen layout mapping
local Card = HUD.RootFrame.ShopList:Render(ShopItemCard, true)
```

**Why this is wrong:** The widget continues recalculating relative canvas offsets against the slot dimensions instead of letting `UIListLayout` or `UIGridLayout` position and size cards cleanly in sequence.

### The Solution

```luau
-- Opt out of canvas remapping so list/grid/scrolling layouts own placement
local Card = HUD.RootFrame.ShopList:Render(ShopItemCard, true, false)
```

**Why this works:** The container's native layout rules take immediate ownership of alignment, cell padding, and scrolling order without competing transform updates.

!!! warning "Hidden CPU Overhead"
    Even though `UIListLayout` or `UIGridLayout` overrides the widget's placement visually on screen, leaving `PreserveCanvasLayout = true` still spends CPU work recalculating canvas-to-slot transforms behind the scenes only for the layout modifier to immediately override them.

---

## 5. Leave `Lazy_GUI_Builder_Dependencies` in Place and Untouched

`StarterPlayerScripts/Lazy_GUI_Builder_Dependencies` acts as a shared runtime toolbox managed automatically by the plugin—every export regenerates and updates its contents in place.

### The Problem

Moving `Lazy_GUI_Builder_Dependencies` to another service/folder (and updating `require()` paths), or manually editing files inside it such as `AnimationRuntime` or `ValueBoundary`.

**Why this is wrong:** The plugin regenerates `StarterPlayerScripts/Lazy_GUI_Builder_Dependencies` on every export. Moving it forces extra manual tracking and mental load to remember to move the newly regenerated dependencies after every export—forgetting even once causes a silent desync between your exported UIs and stale runtime files, while any manual edits inside the folder are overwritten on the next export.

### The Solution

- Keep `StarterPlayerScripts/Lazy_GUI_Builder_Dependencies` in its default location and leave its files untouched.
- Move only your exported `_GUI` / `_Component` modules (from `ServerStorage/Lazy_GUI_Builder_Outputs`) to your preferred client location, and always re-import and re-export through the plugin when updating styles, animations, or bounds.

**Why this works:** Every export refreshes `Lazy_GUI_Builder_Dependencies` automatically in the exact location your exported modules expect, eliminating manual file-tracking overhead and keeping your runtime dependencies permanently in sync.

---

## 6. Avoid Mounting Too Many Standalone Active UIs Simultaneously

Each standalone Active `_GUI` owns its own top-level display container, UI framework root, safe-area listeners, and runtime registries. Keeping a small set of Active hosts (such as separating fast-updating HUDs from menus to preserve Roblox's UI render caching) is ideal—mounting dozens of separate Active UIs at once is not.

### The Problem

```luau
-- Mounting a separate standalone Active _GUI for every popup, toast, badge, and dialog
MainHUD_GUI.Mount(true)
ShopModal_GUI.Mount(false)
QuestPopup_GUI.Mount(false)
ToastBanner_GUI.Mount(false)
ConfirmDialog_GUI.Mount(false)
```

**Why this is wrong:** Every mounted standalone Active UI allocates its own UI framework root, viewport/safe-area observers, and instance tree in memory. Mounting too many simultaneously fragments rendering layers, duplicates listener/reconciliation overhead, and keeps unused UIs resident in memory even while hidden.

### The Solution

```luau
-- Keep a few core Active hosts mounted, and render conditional parts as Passive widgets
MainHUD_GUI.Mount(true)

-- Mount conditional popups, toasts, or sub-panels on demand and clear them when done
local Toast = MainHUD_GUI.RootFrame.ToastSpot:Render(ToastBanner_Component, true)

-- Later:
Toast:Clear()
```

**Why this works:** Conditional UIs share the host's existing UI framework root and safe-area container via `.Render()` / `:Render()`, and calling `.Clear()` / `:Clear()` unmounts their instances and runtime resources completely when no longer needed.

---

## 7. Cache Element Handle Paths on Repeated Calls or Inside Loops

Every dot step (`HUD.RootFrame.Sidebar.StatsPanel.GoldLabel`) performs a table lookup. When updating the same element multiple times—or inside a loop or frequent callback—cache the handle once in a `local` variable.

### The Problem

```luau
-- Repeating the full handle path on every property write or loop iteration
for Step = 1, 10 do
	HUD.RootFrame.Sidebar.StatsPanel.TimerLabel.Property.Text:Set(tostring(10 - Step))
	HUD.RootFrame.Sidebar.StatsPanel.TimerLabel.Property.TextColor3:Set(Color3.fromRGB(255, 220, 100))
	task.wait(1)
end
```

**Why this is wrong:** Repeating the deep dot chain re-evaluates every intermediate table lookup (`RootFrame` → `Sidebar` → `StatsPanel` → `TimerLabel` → `Property`) on every iteration and makes scripts harder to read.

### The Solution

```luau
-- Cache the element handle (or .Property accessor) once outside the loop
local TimerProps = HUD.RootFrame.Sidebar.StatsPanel.TimerLabel.Property

for Step = 1, 10 do
	TimerProps.Text:Set(tostring(10 - Step))
	TimerProps.TextColor3:Set(Color3.fromRGB(255, 220, 100))
	task.wait(1)
end
```

**Why this works:** Caching the handle (or `.Property` / `.Modifier` bag) bypasses repeated path traversal, keeps hot loops lean, and makes your script cleaner to maintain.

---

## 8. Unmount Rarely Used or Phase-Exclusive UIs Instead of Keeping Them Hidden

While a hidden UI (`Visible(false)`) pauses idle loops and uses minimal CPU, its instance tree, UI framework root, and runtime tables still occupy memory. In genres with distinct game phases—such as **MOBAs** (Hero Draft vs. In-Match HUD vs. Post-Match Screen) or **MMORPGs** (Character Creation / Lobby vs. Open-World Combat HUD)—reserve `Visible(false)` for frequently toggled menus and **`Unmount()`** UIs the player rarely returns to.

### The Problem

```luau
-- Keeping one-time or phase-exclusive UIs mounted and hidden for the entire session
CharacterCreator_GUI.Mount(false)
HeroDraft_GUI.Mount(false)
MatchSummary_GUI.Mount(false)
CombatHUD_GUI.Mount(true)
```

**Why this is wrong:** Keeping `CharacterCreator_GUI` or `HeroDraft_GUI` hidden in memory throughout a 20-minute MOBA match or hours of MMORPG exploration wastes client memory on UIs that aren't even part of the active phase.

### The Solution

```luau
-- Mount phase-exclusive UIs only when entering that phase, then Unmount() when leaving
HeroDraft_GUI.Mount(false)
HeroDraft_GUI.Visible(true)

-- When the match begins, animate out and release all memory with Unmount()
MatchStarted.OnClientEvent:Once(function(): ()
	HeroDraft_GUI.RootFrame.Signal.OnVisibilityOut:Once("End", function(): ()
		HeroDraft_GUI.Unmount()
		CombatHUD_GUI.Mount(true)
	end)

	HeroDraft_GUI.Visible(false)
end)
```

**Why this works:** Frequently opened panels (Inventory, Quest Log, Settings) stay responsive with `.Visible()`, while heavy phase-exclusive UIs (Draft, Character Creation, Raid Lobby) free 100% of their instances and runtime memory via `.Unmount()` as soon as the player moves on.

---

## 9. Match `ViewportFrame` & `CameraMode`<sup>Pro</sup> Weight to Your Slot Count

A static sword icon and a live-animated character portrait look like the same ViewportFrame on the surface, but they carry very different per-frame budgets—especially across `20–50+` inventory slots or party grids.

### The Problem

Leaving `UseWorldModel = true`, `LiveSync = true`, or `CameraMode = "FollowHead"` active on dozens of static shop/inventory tiles—or putting a static pedestal in Slot `#1` while expecting `FollowHead` to work without checking slot priority.

**Why this is wrong:** Enabling `UseWorldModel` allocates a separate spatial/joint simulation container per viewport, and `LiveSync` paired with `FollowRoot` / `FollowHead` updates every paired part, bone, and camera transform on every visible frame. Meanwhile, static items (`UseWorldModel = false`) never move and need zero per-frame work.

### The Solution

- **Use the Lightest Setup That Fits:** Keep `UseWorldModel = false` (**Lightest** when static, **Light** with `Cam*` / `Obj*` turntables — zero `WorldModel` simulation cost) for static item thumbnails, rotating weapons, and shop grids—adjust `CameraAngles`, `CameraOffset`, and slot `Rotation` statically or with `ObjLoop` turntables instead.
- **Pick the Right `CameraMode`<sup>Pro</sup> Tier (`UseWorldModel = true`):**
  - Use **`LockFacing`** *(Heavy — same cost as `Default`)* for party portraits and paperdolls so rotated `SpawnLocation`s or world turns never show the character's back while keeping lighting and multi-slot backgrounds steady.
  - Use **`FollowRoot`** / **`FollowHead`** *(Heaviest when paired with `LiveSync` or `RigAnim`)* selectively for primary HUD avatars, dialogue reactions, or vlogger-style helmet cams.
- **Respect First-Slot Priority:** Put your `LiveSync` hero in Slot `#1` (or rely on `FollowRoot`/`FollowHead` automatically preferring the first active `LiveSync` slot over static props), and hide inactive menus with `.Visible(false)` so continuous viewport loops pause automatically.

**Why this works:** Heavy per-frame tracking runs strictly on the few focal portraits that actually move or spawn dynamically, while high-count grids stay essentially free.

---

## 10. Use Per-Child Presets or `CanvasGroup` for Non-Visibility Opacity Animations<sup>Pro</sup>

Only `VisibilityIn` and `VisibilityOut` cascade automatically down to `"None"` descendants. `ButtonClick`, `MouseHover`, `StaticLoop`, and `VisualEffects` execute **strictly per-element** (targeting only that element and its direct `UIStroke` / `UIShadow` modifiers).

### The Problem

Applying an opacity or color preset such as `StaticLoop = "FadeBreath"` or `MouseHover = "Glow"` onto a regular `Frame` card that contains child `TextLabel`s and `ImageLabel`s, expecting the whole card's text and icons to fade or glow together.

**Why this doesn't cascade:** Roblox does not inherit `BackgroundTransparency` or `BackgroundColor3` into child elements, and non-visibility animations intentionally isolate styles per element so hovering or looping a parent button/panel doesn't unexpectedly hijack nested children.

### The Solution

- **Fade an Entire Group Together:** Place `StaticLoop` opacity presets (`FadeBreath`, `Blink`, `ShimmerBreath`, `CandleFlicker`) on a `CanvasGroup` parent so Roblox's `GroupTransparency` channel fades the container and all of its children as one surface.
- **Animate Individual Children:** On a regular `Frame` or button container, assign `MouseHover`, `ButtonClick`, or `StaticLoop` directly on each child `TextLabel` / `ImageLabel` that should react independently, or reserve subtree cascading for `VisibilityIn` and `VisibilityOut`.

**Why this works:** You get predictable per-element control for hover/click/ambient loops without unintended cascade collisions, while still getting whole-subtree fading whenever you choose `CanvasGroup` or visibility transitions.

---

## 11. Wrap `ScrollingFrame` in a `CanvasGroup` When Driving `Rotation`<sup>Pro</sup>

Animation presets that animate `Rotation` (such as `Pendulum+`/`Pendulum-`, `Wobble+`/`Wobble-`, `Spin+`/`Spin-`, `Tilt+`/`Tilt-`, `Swirl+`/`Swirl-`, and `Roll*` compounds) work cleanly on standard UI containers, except when an ancestor container rotates a descendant `ScrollingFrame`.

### The Problem

Applying a rotation-driving animation (for example `StaticLoop = "Pendulum+"` or `VisibilityIn = "Wobble+"`) to a card or window that contains a `ScrollingFrame`. While rotated, list items inside the `ScrollingFrame` spill past the scroll frame's bottom or side edges instead of staying clipped.

**Why this happens (Roblox Engine Limitation):** Standard [`GuiObject.ClipsDescendants`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#ClipsDescendants) (including `ScrollingFrame`'s built-in scroll clipping) relies on screen-space axis-aligned clipping bounds. Even with Roblox's `ClipsDescendantsSupportsRotation` support for rotated *child* elements inside an unrotated container, **`ClipsDescendants` fails whenever the clipping container (`ScrollingFrame`) itself has a non-zero rotation in screen space**. Rotating an outer panel tilts every descendant `ScrollingFrame` along with it, disabling axis-aligned scroll clipping until rotation returns to `0`.

### The Solution

- **Wrap the `ScrollingFrame` in a `CanvasGroup`:** Place a [`CanvasGroup`](https://create.roblox.com/docs/reference/engine/classes/CanvasGroup) matching the scroll region's exact `Position` and `Size` around the `ScrollingFrame` (with `ScrollingFrame.Size = UDim2.fromScale(1, 1)` inside it), or convert the outer rotating panel into a `CanvasGroup`. A `CanvasGroup` renders descendants to an offscreen texture layer and clips them tightly to its rotated boundary.
- **Mind `CanvasGroup` Trade-offs:** Ensure the ancestor `ScreenGui` keeps `ZIndexBehavior = Enum.ZIndexBehavior.Sibling` (enforced by exported builds). Because `CanvasGroup` allocates an offscreen texture, use it selectively—it carries extra memory cost, can downscale slightly on low-memory devices, and [`ViewportFrame`](https://create.roblox.com/docs/reference/engine/classes/ViewportFrame) children nested inside a `CanvasGroup` may show rendering quirks.
- **Alternative — Keep `ScrollingFrame` Ancestors Unrotated (`0°`):** Leave containers holding a `ScrollingFrame` at `Rotation = 0` (using non-rotating presets like `Breathe+`/`Breathe-`, `BobUp`, `FloatLissajous`, `Slide*`, or `Fade` instead) and apply `Pendulum` / `Wobble` / `Spin` only to leaf icons, badges, or non-scrolling cards.

**Why this works:** Offscreen `CanvasGroup` rasterization decouples inner layout clipping from outer screen rotation, while keeping non-`CanvasGroup` panels free of rotation preserves hardware scissor clipping at zero texture memory cost.

---

!!! success "Pro Tip"
    Want an **un-animated** Active `_GUI` host to automatically wait for a rendered Passive widget's `VisibilityOut` animation when calling `_GUI.Visible(false)`—without writing manual timing scripts? Give an element in the host (such as the root element) a lightweight `MouseHover` or minimum-duration (`0.05s`) `VisibilityIn` animation. This ensures `_GUI.Visible(false)` properly plays the exit animation on the rendered widget and waits until it finishes before hiding the host.
