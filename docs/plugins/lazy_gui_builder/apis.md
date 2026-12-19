# Exported Module API Reference

Public Luau API reference for exported UI modules (`<ComponentName>_GUI` Active Standalone hosts and `<ComponentName>_Component` Passive widgets).

!!! note "Client Replication Setup"
    Generated modules land initially inside [ServerStorage](https://create.roblox.com/docs/reference/engine/classes/ServerStorage), which does not replicate to clients. Move [`<ComponentName>_GUI`](reference.md#active-vs-passive-exports) and [`<ComponentName>_Component`](reference.md#active-vs-passive-exports) into [`ReplicatedStorage`](https://create.roblox.com/docs/reference/engine/classes/ReplicatedStorage) (or [`StarterPlayerScripts`](https://create.roblox.com/docs/reference/engine/classes/StarterPlayerScripts)), keep [`StarterPlayerScripts/Lazy_GUI_Builder_Dependencies`](index.md#external-dependencies) and any generated [`<ComponentName>_ViewportAssets`](workflows.md#generated-studio-explorer-layout) folder in `ReplicatedStorage` intact, and require the generated UI module from a [LocalScript](https://create.roblox.com/docs/reference/engine/classes/LocalScript).

---

## Types

### `<ComponentName>_Connection`

```luau
export type <ModuleName>_Connection = {
	Disconnect: (self: <ModuleName>_Connection) -> (),
}
```

Handle returned by `.Signal.<Event>:Connect(...)` and `.Signal.<Event>:Once(...)`.

### `<ComponentName>_Elements` / `<ComponentName>_GUI`

```luau
export type <ComponentName>_Elements = {
	Visible: ((self: <ComponentName>_Elements) -> boolean?) & ((self: <ComponentName>_Elements, IsVisible: boolean) -> ()),
	Clear: (self: <ComponentName>_Elements) -> (),
	<RootElement>: <RootHandleType>,
}
```

Typed handle tree exported by both Active (`<ComponentName>_GUI`, with `Mount`, `Unmount`, `Visible`, `Render`, `Clear`, and `<RootElement>`) and Passive (`<ComponentName>_Component`, as `<ComponentName>_Elements`, inferred automatically when passed into `_GUI.Render(...)` or `Handle:Render(...)`).

!!! info "Generated Handle, PropertySet, ModifierSet & Signal Types"
    `<RootHandleType>` (and every nested child handle) expands to an exported `<ElementName>_Element` type containing `GetElement`, `Visible`, `Render`, `Clear`, `Signal`, `Property`, optional `Modifier`, and nested child handles:

    - **`.Property`** → `<ElementName>_Element_PropertySet` (`Get` / `Set` accessors for writable properties, `Get`-only for read-only properties).
    - **`.Modifier`** *(emitted only when the element has modifiers or VisualEffects)* → `<ElementName>_Element_ModifierSet` (maps each modifier or VisualEffect channel to `{ Property: <ElementName>_Element_<ModifierKey>_PropertySet }`).
    - **`.Signal`** → `<ModuleName>_BaseSignals`, `<ModuleName>_ButtonSignals`, or `<ModuleName>_TextBoxSignals` depending on the element class.

    *(Duplicate element names within the same exported module receive a numeric suffix such as `_2` to keep type names unique.)*

!!! warning "Framework-Specific Typing Notes"
    - **`React_Luau` (Weakly Typed Return `any`):** Element trees returned by functional components evaluate to `any`. While you can embed them directly via `React.createElement(...)` using `<ComponentName>Props`, you will not receive typed element handles; prefer passing the component into `_GUI.Render(...)` or `Handle:Render(...)` so your child handles, signals, and properties stay strictly typed.

!!! note "Framework-Specific Exported Types"
    - **`React_Luau` (`<ComponentName>Props`):** Props table exported by `<ComponentName>_Component` when rendering it directly inside a `React_Luau` UI tree via `React.createElement(...)` (internal runtime wiring fields omitted):

        ```luau
        export type <ComponentName>Props = {
        	Visible: boolean?,
        }
        ```

---

## API Summary

**Root Lifecycle Family** — manage the top-level UI lifecycle, root visibility, and root-level widget rendering via dot syntax on `<_GUI>`.

| Name | Returns | Description |
| :--- | :--- | :--- |
| **[Mount](#mount)** | `void` | Builds the generated UI and displays it on the screen. |
| **[Unmount](#unmount)** | `void` | Removes the UI from the screen and cleans up its active runtime resources immediately. |
| **[Visible](#visible)** | `boolean?` \| `void` | Reads or sets the logical visibility of the entire GUI and all of its descendants without unmounting. |
| **[Render](#render)** | `E` | Dynamically mounts a [Passive component](reference.md#active-vs-passive-exports) inside the [root element](reference.md#root-vs-child-element) and returns its typed handle. |
| **[Clear](#clear)** | `void` | Unmounts all matching instances of a [Passive component](reference.md#active-vs-passive-exports) (or all widgets if omitted) inside the [root element](reference.md#root-vs-child-element) and cascades cleanup to [nested child slots](reference.md#root-vs-child-element). |

**Element Handle Family** — inspect and control any root or child element (`<_GUI>.<RootElement>` or `<_GUI>.<RootElement>.<ChildElement>`) directly via colon syntax.

| Name | Returns | Description |
| :--- | :--- | :--- |
| **[:GetElement](#getelement)** | `Instance?` | Retrieves the underlying live Roblox [Instance](https://create.roblox.com/docs/reference/engine/classes/Instance) for an element. |
| **[:Visible](#handlevisible)** | `boolean?` \| `void` | Reads or sets the logical visibility of an element and all of its descendants without disturbing unrelated siblings. |
| **[:Render](#handlerender)** | `E` | Dynamically mounts a Passive component inside an [element](https://create.roblox.com/docs/reference/engine/classes/GuiObject) and returns its typed handle. |
| **[:Clear](#handleclear)** | `void` | Unmounts all matching instances of a Passive component (or all widgets if omitted) inside an element and cascades cleanup to nested child slots. |
| **[:SetLiveSyncTarget](#setlivesynctarget)**<sup>Pro</sup> | `void` | Switches (or reverts) a [`ViewportFrame`](https://create.roblox.com/docs/reference/engine/classes/ViewportFrame) slot's live-synced 3D model target at runtime *(emitted on `ViewportFrame` handles only)*. |

**Imperative Accessor Family** — read and write element and modifier properties directly on live instances (or Frame-0 buffers) without triggering UI framework re-render overhead.

| Name | Returns | Description |
| :--- | :--- | :--- |
| **[.Property.<(PropertyName)>:Get](#propertyget)** | `T` | Reads a property's value on an element in constant time. |
| **[.Property.<(PropertyName)>:Set](#propertyset)** | `void` | Writes a new value directly to a [writable element property](reference.md#runtime-property-mutability-catalog). |
| **[.Modifier.<(ModifierName)>.Property.<(PropertyName)>:Get](#modifierget)** | `T` | Reads a property on an attached modifier or active VisualEffect channel. |
| **[.Modifier.<(ModifierName)>.Property.<(PropertyName)>:Set](#modifierset)** | `void` | Writes a [runtime-mutable property](reference.md#runtime-property-mutability-catalog) on an attached modifier or active VisualEffect channel. |

**Event Signal Family** — subscribe to isolated callback listeners directly on `<Element>.Signal.<Event>`.

| Name | Returns | Description |
| :--- | :--- | :--- |
| **[.Signal.<(Event)>:Connect](#signalconnect)** | `Connection` | Connects a persistent listener to an element UI event. |
| **[.Signal.<(Event)>:Once](#signalonce)** | `Connection` | Connects a one-shot listener that disconnects automatically before firing once. |

---

## Root Lifecycle API (`_GUI.<API>`)

#### .Mount

```luau
<_GUI>.Mount(Visible: boolean?): ()
```

Builds the generated UI and displays it on the screen. If `Visible` is `false`, the UI mounts hidden and pauses idle loops until `Visible(true)` is called.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `Visible` | `boolean?` | Optional. Defaults to `true`. Controls initial visibility without triggering [`VisibilityIn`](reference.md#animations-visualeffects-catalog-pro-only) animations. |

**Returns:** `void`

!!! info "No Entrance Animation on Mount"
    `Mount` never triggers [`VisibilityIn`](reference.md#animations-visualeffects-catalog-pro-only) transitions or [`OnVisibilityIn`](reference.md#signal) signals. Call `Mount(false)` followed by `Visible(true)` when you want an entrance animation on spawn.

!!! note "Repeated Mount Calls"
    Repeated calls to `Mount()` while the UI is already mounted safely do nothing.

---

#### .Unmount

```luau
<_GUI>.Unmount(): ()
```

Removes the UI from the screen and cleans up its active runtime resources immediately.

**Parameters:** `void`

**Returns:** `void`

!!! warning "Side Effect"
    Tears down immediately without waiting for `VisibilityOut` animations to finish. To animate out before destroying, call `Unmount()` inside `.Signal.OnVisibilityOut:Once("End", ...)`.

!!! info "Teardown & Cleanup"
    Fires `.Signal.OnUnmount` while element instances are still valid, clears dynamically rendered Passive widgets, and cleans up animations scoped strictly to this GUI.

---

#### .Visible

```luau
<_GUI>.Visible(IsVisible: boolean?): boolean?
```

Reads or sets the logical visibility of the entire GUI and all of its descendants without unmounting.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `IsVisible` | `boolean?` | Optional. Omit to read visibility, or pass `true` / `false` to show or hide the GUI. |

**Returns:**

| Type | Description |
| :--- | :--- |
| `boolean?` | Current visibility when reading (`nil` if unmounted), or `void` when setting. |

!!! info "Read vs. Write Modes"
    - **No arguments (`.Visible()`):** Returns the current logical visibility (`nil` when unmounted, the queued Frame-0 target before commit, or `false` immediately while exiting).
    - **Boolean argument (`.Visible(IsVisible)`):** Cascades visibility across the full descendant hierarchy, playing configured [`VisibilityIn`](reference.md#animations-visualeffects-catalog-pro-only) / [`VisibilityOut`](reference.md#animations-visualeffects-catalog-pro-only) transitions and firing descendant visibility hooks.

!!! note "Calling While Unmounted"
    If the UI is not mounted (or is currently tearing down), `Visible()` safely does nothing without throwing: calling it with no arguments returns `nil`, and passing a boolean is a harmless no-op.

!!! info "Non-Destructive Visibility Preservation"
    Showing the root UI with `.Visible(true)` **does not override** descendants that were individually hidden with `:Visible(false)`. Any child or nested element explicitly hidden on its own stays hidden until you reveal it directly via `:Visible(true)`.

---

#### .Render

```luau
<_GUI>.Render<E>(Component: PassiveComponent<E>, Visible: boolean?, AllowDuplicate: boolean?): E
```

Dynamically mounts a [Passive component](reference.md#active-vs-passive-exports) inside the [root element](reference.md#root-vs-child-element) and returns its typed handle.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `Component` | `PassiveComponent<E>` | The `require()`d [`<ComponentName>_Component`](reference.md#active-vs-passive-exports) module function to render. |
| `Visible` | `boolean?` | Optional. Defaults to `true`. Initial visibility of the rendered widget without entrance animation. |
| `AllowDuplicate` | `boolean?` | Optional. Defaults to `false`. Pass `true` to mount multiple independent copies of the same Passive component in the root element instead of replacing the previous instance. |

**Returns:**

| Type | Description |
| :--- | :--- |
| `E` | Strictly typed handle exposing child elements, `:Visible()`, `:Clear()`, `.Signal.*`, `.Property.*`, and `.Modifier.*`. |

!!! warning "Replacing Identical Components (Default `AllowDuplicate = false`)"
    With `AllowDuplicate` omitted or `false`, rendering the exact same Passive module function a second time in the same spot replaces the first instance and logs a warning in Studio. Pass `true` when spawning repeated items such as inventory cards or list rows.

!!! info "Multi-Widget & Unmounted Behavior"
    - Multiple distinct [Passive components](reference.md#active-vs-passive-exports) (or duplicate copies when `AllowDuplicate == true`) can occupy the same [root element](reference.md#root-vs-child-element) simultaneously.
    - Calling `Render()` while the GUI is unmounted safely does nothing and returns an inert handle.

---

#### .Clear

```luau
<_GUI>.Clear(Component: PassiveComponent<any>?): ()
```

Unmounts all matching instances (or all dynamically rendered [Passive widgets](reference.md#active-vs-passive-exports) if omitted) inside the [root element](reference.md#root-vs-child-element) and cascades cleanup to [nested child slots](reference.md#root-vs-child-element).

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `Component` | `PassiveComponent<any>?` | Optional. Pass a specific component function to remove all instances of that widget, or omit to clear all widgets in the [root element](reference.md#root-vs-child-element). |

**Returns:** `void`

!!! info "No Payload vs. Specific Component"
    - **No payload (`<_GUI>.Clear()`):** Unmounts **all** dynamically rendered [Passive widgets](reference.md#active-vs-passive-exports) inside the [root element](reference.md#root-vs-child-element), cascades cleanup to their nested [child widgets](reference.md#root-vs-child-element), [signals](reference.md#signal), and [animations](reference.md#animations-visualeffects-catalog-pro-only), and batches the update into a single re-render.
    - **Specific component (`<_GUI>.Clear(Widget)`):** Unmounts **all** matching instances of that [Passive component](reference.md#active-vs-passive-exports) (and their [nested children](reference.md#root-vs-child-element)/resources), leaving all other widgets rendered in the [root element](reference.md#root-vs-child-element) untouched. To remove only one duplicate instance, call `WidgetHandle:Clear()` on the handle returned by `.Render(...)`. If the component is not currently mounted there (or the UI is unmounted), it safely does nothing.

---

## Element Handle API ([`<_GUI>.<RootElement>`](reference.md#root-vs-child-element) & [`<_GUI>.<RootElement>.<ChildElement>`](reference.md#root-vs-child-element))

#### :GetElement {#getelement}

```luau
<_GUI>.<RootElement>:GetElement(Timeout: number?): <RobloxClass>?
<_GUI>.<RootElement>.<ChildElement>:GetElement(Timeout: number?): <RobloxClass>?
```

Retrieves the underlying live Roblox [Instance](https://create.roblox.com/docs/reference/engine/classes/Instance) for an element handle.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `Timeout` | `number?` | Optional. Defaults to `5` seconds; pass `0` for an instant non-yielding check. |

**Returns:**

| Type | Description |
| :--- | :--- |
| `<RobloxClass>?` | The live typed Roblox UI instance ([`Frame`](https://create.roblox.com/docs/reference/engine/classes/Frame), [`TextButton`](https://create.roblox.com/docs/reference/engine/classes/TextButton), etc.), or `nil` if unmounted, cleared, or timed out. |

!!! info "Polling vs. Synchronous Check"
    Passing `0` (or a negative number) checks synchronously without waiting; omitting `Timeout` polls per frame for up to `5` seconds until the UI commits.

!!! warning "Yields"
    Yields the calling [thread](https://create.roblox.com/docs/reference/engine/libraries/coroutine) frame-by-frame when called before the first UI Framework commit unless `Timeout <= 0` is passed.

---

#### :Visible {#handlevisible}

```luau
<_GUI>.<RootElement>:Visible(IsVisible: boolean?): boolean?
<_GUI>.<RootElement>.<ChildElement>:Visible(IsVisible: boolean?): boolean?
```

Reads or sets the logical visibility of an [element](https://create.roblox.com/docs/reference/engine/classes/GuiObject) and all of its descendants without disturbing unrelated siblings.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `IsVisible` | `boolean?` | Optional. Omit to query this element's visibility, or pass `true` / `false` to show or hide it. |

**Returns:**

| Type | Description |
| :--- | :--- |
| `boolean?` | Logical visibility of this [element](https://create.roblox.com/docs/reference/engine/classes/GuiObject) when queried (`nil` if unmounted/cleared); `void` when setting. |

!!! info "Read vs. Write Modes"
    - **No arguments (`:Visible()`):** Returns the element's logical visibility (`nil` if unmounted or cleared, `false` immediately while exiting, or `true` if hidden only due to an ancestor exit transition).
    - **Boolean argument (`:Visible(IsVisible)`):** Cascades visibility across the element and its descendants, playing configured [`VisibilityIn`](reference.md#animations-visualeffects-catalog-pro-only) / [`VisibilityOut`](reference.md#animations-visualeffects-catalog-pro-only) transitions and firing descendant visibility hooks.

!!! info "Non-Destructive Visibility Preservation"
    Revealing a parent element with `:Visible(true)` **does not override** descendants that were individually hidden with `:Visible(false)`. Any nested descendant explicitly hidden on its own stays hidden (and is skipped by [`VisibilityIn`](reference.md#animations-visualeffects-catalog-pro-only) transitions) until you reveal it directly via `:Visible(true)`.

---

#### :Render {#handlerender}

```luau
<_GUI>.<RootElement>:Render<E>(Component: PassiveComponent<E>, Visible: boolean?, PreserveCanvasLayout: boolean?, AllowDuplicate: boolean?): E
<_GUI>.<RootElement>.<ChildElement>:Render<E>(Component: PassiveComponent<E>, Visible: boolean?, PreserveCanvasLayout: boolean?, AllowDuplicate: boolean?): E
```

Dynamically mounts a [Passive component](reference.md#active-vs-passive-exports) inside an [element](https://create.roblox.com/docs/reference/engine/classes/GuiObject) and returns its typed handle.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `Component` | `PassiveComponent<E>` | The `require()`d [`<ComponentName>_Component`](reference.md#active-vs-passive-exports) module function to render. |
| `Visible` | `boolean?` | Optional. Defaults to `true`. Initial visibility of the rendered widget. |
| `PreserveCanvasLayout` | `boolean?` | Optional. Defaults to `true`. Automatically maps full-screen canvas coordinates into the slot's local bounds. |
| `AllowDuplicate` | `boolean?` | Optional. Defaults to `false`. Pass `true` to mount multiple independent copies of the same Passive component in this element instead of replacing the previous instance. |

**Returns:**

| Type | Description |
| :--- | :--- |
| `E` | Strictly typed handle for the rendered Passive widget. |

!!! info "How `PreserveCanvasLayout` Works"
    - **`true` (default):** Snapshots the Passive component's authored root [`Position`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#Position) and [`Size`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#Size) from the full-screen canvas and automatically remaps them into the parent element's local coordinate space, staying in sync if the viewport or parent slot moves or resizes. Calling `.Property.Position` / `.Property.Size` continues to read and write in authored canvas coordinates.
    - **`false`:** Disables coordinate remapping and uses the widget's raw [`Position`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#Position) and [`Size`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#Size) directly inside the parent element. Pass `false` when mounting into containers managed by a [`UIListLayout`](https://create.roblox.com/docs/reference/engine/classes/UIListLayout) or [`UIGridLayout`](https://create.roblox.com/docs/reference/engine/classes/UIGridLayout), or when the widget was authored in local slot coordinates.

!!! info "Scope, Multi-Widget Slots & Unmounted Behavior"
    - Available on all `10` element types and supports nested [Passive-in-Passive rendering](reference.md#active-vs-passive-exports).
    - Multiple distinct [Passive components](reference.md#active-vs-passive-exports) (or duplicate copies when `AllowDuplicate == true`) can occupy the same element slot simultaneously; with `AllowDuplicate` omitted or `false`, rendering the exact same Passive module function a second time in the same spot replaces the first instance and logs a warning in Studio.
    - When spawning multiple duplicate cards inside a [`UIListLayout`](https://create.roblox.com/docs/reference/engine/classes/UIListLayout) or [`UIGridLayout`](https://create.roblox.com/docs/reference/engine/classes/UIGridLayout) container, pass `PreserveCanvasLayout = false` and set `Card.<Root>.Property.LayoutOrder:Set(Index)` (with [`SortOrder`](https://create.roblox.com/docs/reference/engine/classes/UILayout#SortOrder) set to `LayoutOrder`) so cards sort deterministically.
    - Calling `:Render()` while unmounted safely does nothing and returns an inert handle.

---

#### :Clear {#handleclear}

```luau
<_GUI>.<RootElement>:Clear(Component: PassiveComponent<any>?): ()
<_GUI>.<RootElement>.<ChildElement>:Clear(Component: PassiveComponent<any>?): ()
```

Unmounts all matching instances (or all dynamically rendered [Passive widgets](reference.md#active-vs-passive-exports) if omitted) inside an [element](https://create.roblox.com/docs/reference/engine/classes/GuiObject) and cascades cleanup to [nested child slots](reference.md#root-vs-child-element).

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `Component` | `PassiveComponent<any>?` | Optional. Specific widget function to remove all matching instances of from this slot, or omit to clear all widgets in the slot. |

**Returns:** `void`

!!! info "No Payload vs. Specific Component"
    - **No payload ([`<Element>`](reference.md#root-vs-child-element)`:Clear()`):** Unmounts **all** dynamically rendered [Passive widgets](reference.md#active-vs-passive-exports) inside that element slot, cascades cleanup to their nested [child widgets](reference.md#root-vs-child-element), [signals](reference.md#signal), and [animations](reference.md#animations-visualeffects-catalog-pro-only), and batches the update into a single re-render.
    - **Specific component ([`<Element>`](reference.md#root-vs-child-element)`:Clear(Widget)`):** Unmounts **all** matching instances of that [Passive component](reference.md#active-vs-passive-exports) (and their [nested children](reference.md#root-vs-child-element)/resources), leaving all other widgets rendered in that element slot untouched. If the component is not currently mounted in that slot (or the UI is unmounted), it safely does nothing.

!!! tip "Clearing Directly from a Rendered Widget Handle"
    Calling `Widget:Clear()` on the handle returned by `:Render(...)` clears only that specific widget instance cleanly without removing sibling duplicate copies.

---

#### :SetLiveSyncTarget<sup>Pro</sup> {#setlivesynctarget}

```luau
<_GUI>.<ViewportElement>:SetLiveSyncTarget(TargetModel: Model?, BoxIndex: number?): ()
```

Dynamically replaces or clears a [`ViewportFrame`](https://create.roblox.com/docs/reference/engine/classes/ViewportFrame) slot's live-synced [Model](https://create.roblox.com/docs/reference/engine/classes/Model) at runtime *(emitted strictly on `ViewportFrame` handles)*.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `TargetModel` | `Model?` | Live replicated [Model](https://create.roblox.com/docs/reference/engine/classes/Model) in the game world whose pose and accessories should be mirrored, or `nil` to revert the slot back to its Studio-authored `ModelSource` entry. |
| `BoxIndex` | `number?` | Optional. 1-based slot index inside **Source Container** to target. Defaults to `1` when omitted. |

**Returns:** `void`

!!! info "Target Switching, Reverting & `CameraMode` Priority"
    - Passing a live [Model](https://create.roblox.com/docs/reference/engine/classes/Model) detaches any previous target on that slot, clones the new hierarchy with your slot's framing/scale/rotation rules, and begins mirroring every visible frame ([`:Visible(false)`](#handlevisible) pauses updates automatically).
    - Passing `nil` reverts that slot cleanly back to its original Studio-authored [`ModelSource`](reference.md#viewportframe-3d-staging-worldmodel-cameramode) behavior (whether a static link, `LocalPlayer` follower, or original `LinkedRig`).
    - When [`CameraMode`](reference.md#cameramode-pro-options-and-priority) is `FollowRoot` or `FollowHead`, switching targets preserves **[First-Slot Priority](reference.md#cameramode-pro-options-and-priority)** automatically across active `LiveSync` slots.

!!! note "Viewport-Only & Unmounted Behavior"
    - Excluded from non-[`ViewportFrame`](https://create.roblox.com/docs/reference/engine/classes/ViewportFrame) element types (calling it dynamically on other elements prints a Studio warning and does nothing).
    - Calling `:SetLiveSyncTarget()` before [`Mount()`](#mount) (or after [`Unmount()`](#unmount) / [`:Clear()`](#handleclear)) logs a warning in Studio and safely does nothing in published games.

---

## Imperative Property & Modifier Accessors

#### .Property.<(PropertyName)>:Get {#propertyget}

```luau
<_GUI>.<RootElement>.Property.<PropName>:Get(): <PropType>
<_GUI>.<RootElement>.<ChildElement>.Property.<PropName>:Get(): <PropType>
```

Reads a property's value on an [element](https://create.roblox.com/docs/reference/engine/classes/GuiObject) in constant time without interacting with the UI Framework's state.

**Parameters:** `void`

**Returns:**

| Type | Description |
| :--- | :--- |
| `<PropType>` | Typed value matching that property (or `nil` if unmounted, cleared, or excluded). |

!!! info "`:Get()` Resolution Tiers"
    1. **Pending Frame-0 Write:** Returns any buffered `:Set()` value queued before the first UI commit.
    2. **Resting Baseline / Authored Value:** Returns the resting animation baseline (ignoring active [animations](reference.md#animations-visualeffects-catalog-pro-only)), live animation override, or authored canvas [`Position`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#Position) / [`Size`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#Size) when [`PreserveCanvasLayout`](#handlerender) is enabled.
    3. **Live Instance:** Reads the property directly from the mounted Roblox [`Instance`](https://create.roblox.com/docs/reference/engine/classes/Instance).
    4. **Initial Value / Schema Default:** Falls back to the exported initial property value or the class default if the [instance](https://create.roblox.com/docs/reference/engine/classes/Instance) has not committed yet.

---

#### .Property.<(PropertyName)>:Set {#propertyset}

```luau
<_GUI>.<RootElement>.Property.<PropName>:Set(Value: <PropType>): ()
<_GUI>.<RootElement>.<ChildElement>.Property.<PropName>:Set(Value: <PropType>): ()
```

Writes a new value directly to a writable [element](https://create.roblox.com/docs/reference/engine/classes/GuiObject) property.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `Value` | `<PropType>` | New typed value. Finite numbers and vectors out of schema bounds clamp automatically. |

**Returns:** `void`

!!! info "Frame-0 Buffering & Animation Safety"
    - **Frame-0 Buffering:** Writes made immediately after `Mount()` (before the first commit) are buffered atomically and applied on the initial frame.
    - **Animation Overrides & Baselines:** Supports live overrides for [`Hover*`](reference.md#animations-visualeffects-catalog-pro-only), [`Click*`](reference.md#animations-visualeffects-catalog-pro-only), [`VisibilityIn*`](reference.md#animations-visualeffects-catalog-pro-only), [`VisibilityOut*`](reference.md#animations-visualeffects-catalog-pro-only), and [`StaticLoop*`](reference.md#animations-visualeffects-catalog-pro-only) parameters without disturbing resting layout baselines during active animations.
    - **[`ViewportFrame`](https://create.roblox.com/docs/reference/engine/classes/ViewportFrame) Camera Guard & `Cam*` Live Pickup:** Orbit settings ([`AutoFrameCamera`](reference.md#viewportframe-3d-staging-worldmodel-cameramode), [`CameraFieldOfView`](reference.md#viewportframe-3d-staging-worldmodel-cameramode), [`CameraAngles`](reference.md#viewportframe-3d-staging-worldmodel-cameramode), [`CameraOffset`](reference.md#viewportframe-3d-staging-worldmodel-cameramode)) update immediately and buffer cleanly on Frame 0, while calling `.Property.CameraDistance:Set(...)` when `AutoFrameCamera == true` logs a Studio warning and aborts (call `:Set(false)` on `AutoFrameCamera` first). For [3D camera animations](reference.md#viewport-3d-animations-pro-only)<sup>Pro</sup>, `CamStaticLoop*` retunes running loops immediately while `CamHover*` queues cleanly during an active hover and applies on leave; `CamHoverDistance` and `CamStaticLoopDistance` automatically enforce `DollyZoom+` (`< 1.0`) / `DollyZoom-` (`> 1.0`) zoom polarity.

!!! note "Calling While Unmounted"
    Calling `:Set()` before `Mount()` (or after `Unmount()` / `:Clear()`) does **not** buffer or error—it logs a warning in Roblox Studio and silently does nothing in published games.

!!! danger "Throws"
    In Roblox Studio, passing the wrong data type, wrong `EnumType`, `NaN`, or `±inf` throws an `error` at the call site. In published live games, malformed values fail silently without crashing gameplay.

!!! note "Excluded & Read-Only Element Properties"
    [`Visible`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#Visible) (always use `:Visible()`) and editor-only fields (such as master animation style selectors and modern font builders) are excluded from [`.Property`](reference.md#property), while read-only properties (such as [`Name`](https://create.roblox.com/docs/reference/engine/classes/Instance#Name) and [`AnchorPoint`](https://create.roblox.com/docs/reference/engine/classes/GuiObject#AnchorPoint)) expose `:Get()` only. See the **[Runtime Property & Modifier Mutability Catalog](reference.md#runtime-property-mutability-catalog)** for the full breakdown.

---

#### .Modifier.<(ModifierName)>.Property.<(PropertyName)>:Get {#modifierget}

```luau
<_GUI>.<RootElement>.Modifier.<ModifierKey>.Property.<PropName>:Get(): <PropType>
<_GUI>.<RootElement>.<ChildElement>.Modifier.<ModifierKey>.Property.<PropName>:Get(): <PropType>
```

Reads a property on an attached [modifier](reference.md#modifier) or active [VisualEffect](reference.md#animations-visualeffects-catalog-pro-only) channel.

**Parameters:** `void`

**Returns:**

| Type | Description |
| :--- | :--- |
| `<PropType>` | Typed modifier or VisualEffect property value. |

!!! info "Modifier Keying & VisualEffect Channels"
    - **Multi-Instance Keys:** Multi-instance modifiers use 1-based indexed keys (`UIStroke_1`..`UIStroke_5`, `UIShadow_1`..`UIShadow_5`, `UIShadowGradient_1`..`UIShadowGradient_5`). See **[`.Modifier`](reference.md#modifier)** for details.
    - **VisualEffect Channels:** Active [VisualEffects](reference.md#animations-visualeffects-catalog-pro-only) appear under `VisualEffectBodyGradient` and `VisualEffectStrokeOutline`.

---

#### .Modifier.<(ModifierName)>.Property.<(PropertyName)>:Set {#modifierset}

```luau
<_GUI>.<RootElement>.Modifier.<ModifierKey>.Property.<PropName>:Set(Value: <PropType>): ()
<_GUI>.<RootElement>.<ChildElement>.Modifier.<ModifierKey>.Property.<PropName>:Set(Value: <PropType>): ()
```

Writes a runtime-mutable property on an attached [modifier](reference.md#modifier) or active [VisualEffect](reference.md#animations-visualeffects-catalog-pro-only) channel.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `Value` | `<PropType>` | New typed value for the writable modifier or VisualEffect field. |

**Returns:** `void`

!!! info "`"Dual"` Behavior & Loop Restarts"
    - **[`"Dual"`](reference.md#dual-mode) Synchronization:** Inside the editor, `"Dual"` is a single modifier card; on export, it expands into two native instances (`_Border` + `_Contextual` for [`UIStroke`](https://create.roblox.com/docs/reference/engine/classes/UIStroke), or `_Shape` + `_Text` for [`UIShadow`](https://create.roblox.com/docs/reference/engine/classes/UIShadow)). Through `.Modifier.<ModifierName>`, both split instances stay grouped and update together on `:Set()` (with `:Get()` reading the primary `_Border` / `_Shape` instance). Always use `.Modifier.<ModifierName>.Property.<PropertyName>:Get()` / `:Set()` for property reads and writes rather than mutating instances directly.
    - **Immediate Loop Restarts:** Updating [`StaticLoop`](reference.md#animations-visualeffects-catalog-pro-only) or [`VisualEffect`](reference.md#animations-visualeffects-catalog-pro-only) settings restarts that loop immediately.

!!! note "Calling While Unmounted"
    Calling `:Set()` before `Mount()` (or after `Unmount()` / `:Clear()`) does **not** buffer or error—it logs a warning in Roblox Studio and silently does nothing in published games.

!!! danger "Throws"
    Invalid types, mismatched enums, `NaN`, or `±inf` error in Studio and silently no-op in published games. Out-of-bounds finite values clamp automatically (preserving `Min <= Max` on constraints).

!!! note "Read-Only Modifier Fields"
    Structural layout properties ([`UICorner.CornerRadius`](https://create.roblox.com/docs/reference/engine/classes/UICorner#CornerRadius), [`UIPadding`](https://create.roblox.com/docs/reference/engine/classes/UIPadding), [`UIListLayout.Padding`](https://create.roblox.com/docs/reference/engine/classes/UIListLayout#Padding), [`UIGridLayout.CellSize`](https://create.roblox.com/docs/reference/engine/classes/UIGridLayout#CellSize), [`UIAspectRatioConstraint`](https://create.roblox.com/docs/reference/engine/classes/UIAspectRatioConstraint), [`UIStroke`](https://create.roblox.com/docs/reference/engine/classes/UIStroke).[`Thickness`](https://create.roblox.com/docs/reference/engine/classes/UIStroke#Thickness)/[`StrokeSizingMode`](https://create.roblox.com/docs/reference/engine/classes/UIStroke#StrokeSizingMode)/[`BorderOffset`](https://create.roblox.com/docs/reference/engine/classes/UIStroke#BorderOffset), [`UIShadow`](https://create.roblox.com/docs/reference/engine/classes/UIShadow).[`BlurRadius`](https://create.roblox.com/docs/reference/engine/classes/UIShadow#BlurRadius)/[`Offset`](https://create.roblox.com/docs/reference/engine/classes/UIShadow#Offset)/[`Spread`](https://create.roblox.com/docs/reference/engine/classes/UIShadow#Spread)/[`ShadowGradient`](reference.md#shadowgradient-proxy)), fixed VisualEffect outline [thickness](https://create.roblox.com/docs/reference/engine/classes/UIStroke#Thickness)/[sizing mode](https://create.roblox.com/docs/reference/engine/classes/UIStroke#StrokeSizingMode), and [same-component Consumer custom gradients](reference.md#producer-consumer-custom-gradients) are read-only (`:Get()` only). See the **[Runtime Property & Modifier Mutability Catalog](reference.md#runtime-property-mutability-catalog)** (and **[Producer / Consumer Custom Gradients](reference.md#producer-consumer-custom-gradients)**) for full details.

---

## Event Signal API (`<_GUI>.<RootElement>.Signal.<Event>` & `<_GUI>.<RootElement>.<ChildElement>.Signal.<Event>`)

Available signals per element:

| Signal | Applies To | Signature |
| :--- | :--- | :--- |
| [`OnHover`](reference.md#signal) | All [`Elements`](https://create.roblox.com/docs/reference/engine/classes/GuiObject) | `("Begin" | "End", (Element: GuiObject) -> ())` |
| [`OnVisibilityIn`](reference.md#signal) | All [`Elements`](https://create.roblox.com/docs/reference/engine/classes/GuiObject) | `("Begin" | "End", (Element: GuiObject) -> ())` |
| [`OnVisibilityOut`](reference.md#signal) | All [`Elements`](https://create.roblox.com/docs/reference/engine/classes/GuiObject) | `("Begin" | "End", (Element: GuiObject) -> ())` |
| [`OnClick`](reference.md#signal) | [`TextButton`](https://create.roblox.com/docs/reference/engine/classes/TextButton), [`ImageButton`](https://create.roblox.com/docs/reference/engine/classes/ImageButton) | `("Begin" | "Activated" | "End", (Element: GuiButton) -> ())` |
| [`OnMount`](reference.md#signal) | All [`Elements`](https://create.roblox.com/docs/reference/engine/classes/GuiObject) | `(Element: Instance) -> ()` |
| [`OnUnmount`](reference.md#signal) | All [`Elements`](https://create.roblox.com/docs/reference/engine/classes/GuiObject) | `() -> ()` |
| [`OnFocus`](reference.md#signal) | [`TextBox`](https://create.roblox.com/docs/reference/engine/classes/TextBox) | `"Begin"` → `(Element: TextBox) -> ()`<br>`"End"` → `(Element: TextBox, EnterPressed: boolean) -> ()` |
| [`OnTextChanged`](reference.md#signal) | [`TextBox`](https://create.roblox.com/docs/reference/engine/classes/TextBox) | `(Element: TextBox, NewText: string) -> ()` |

!!! info "`OnClick` Phases"
    `"Begin"` fires on press start (`InputBegan`), `"Activated"` fires only when both press and release happen over the button, and `"End"` fires when the press is released (even if dragged outside). See **[Reference — `.Signal`](reference.md#signal)** for full details.

#### .Signal.<(Event)>:Connect {#signalconnect}

```luau
<_GUI>.<RootElement>.Signal.<Event>:Connect(PhaseOrCallback, Callback?): Connection
<_GUI>.<RootElement>.<ChildElement>.Signal.<Event>:Connect(PhaseOrCallback, Callback?): Connection
```

Connects a persistent listener to an element UI event.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `PhaseOrCallback` | `string | function` | Event phase (`"Begin"`, `"Activated"`, `"End"`) for phased signals, or the callback directly for `OnMount`, `OnUnmount`, and `OnTextChanged`. |
| `Callback` | `function?` | Handler invoked when the phased event fires. |

**Returns:**

| Type | Description |
| :--- | :--- |
| `Connection` | Disconnectable connection object. |

!!! note "Studio Only"
    Connecting class-restricted signals (such as `OnClick` on a `Frame`, or `OnFocus` on a `TextLabel`) prints a warning in Studio and returns a harmless no-op connection.

!!! info "Thread Isolation & Mount Persistence"
    Each callback runs in its own isolated execution thread; listeners on `<_GUI>.<Path>` persist across `Unmount()` → `Mount()` cycles.

---

#### .Signal.<(Event)>:Once {#signalonce}

```luau
<_GUI>.<RootElement>.Signal.<Event>:Once(PhaseOrCallback, Callback?): Connection
<_GUI>.<RootElement>.<ChildElement>.Signal.<Event>:Once(PhaseOrCallback, Callback?): Connection
```

Connects a one-shot listener that disconnects automatically before firing once.

**Parameters:**

| Name | Type | Description |
| :--- | :--- | :--- |
| `PhaseOrCallback` | `string | function` | Event phase (`"Begin"`, `"Activated"`, `"End"`) or direct callback for un-phased signals. |
| `Callback` | `function?` | One-shot handler for phased events. |

**Returns:**

| Type | Description |
| :--- | :--- |
| `Connection` | Disconnectable connection object. |

!!! info "Single-Execution Guarantee"
    Guarantees single execution even if the listener re-triggers visibility or destroys the GUI inside its callback.
