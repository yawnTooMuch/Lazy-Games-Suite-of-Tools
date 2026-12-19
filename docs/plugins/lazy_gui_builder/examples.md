# Exported Module Examples

Practical `--!strict` Luau integration patterns for exported [`<ComponentName>_GUI`](reference.md#active-vs-passive-exports) and [`<ComponentName>_Component`](reference.md#active-vs-passive-exports) modules inside a client [LocalScript](https://create.roblox.com/docs/reference/engine/classes/LocalScript).

---

## Mount, Visible, and Unmount

**Root Lifecycle Family.** Mounts, reveals, and tears down a standalone GUI.

!!! info "`Mount` & `Unmount` Timing"
    `Mount` never triggers animations and `Unmount` never waits for animations to complete. Call `Mount(false)` followed by `Visible(true)` to play an entrance animation, or call `Unmount()` inside `.Signal.OnVisibilityOut:Once("End", ...)` to animate out before tearing down.

**Scenario A — Immediate HUD Mount with Interactive Panel Toggle**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local MainHUD = require(StarterPlayer.StarterPlayerScripts.UI.MainHUD_GUI)

-- Mounts visible immediately without playing an entrance animation
MainHUD.Mount(true)

local ShopConn = MainHUD.RootFrame.OpenShopBtn.Signal.OnClick:Connect("Activated", function(): ()
	MainHUD.RootFrame.ShopPanel:Visible(not MainHUD.RootFrame.ShopPanel:Visible())
end)

-- Later when resetting UI cleanly:
ShopConn:Disconnect()
MainHUD.Unmount()
```

**Scenario B — Animated Entrance on Spawn and Animated Exit Before Teardown**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local RewardModal = require(StarterPlayer.StarterPlayerScripts.UI.RewardModal_GUI)

-- Mount hidden first so the UI enters disabled with no 1-frame flash
RewardModal.Mount(false)

-- Reveal to trigger the configured VisibilityIn entrance animation
RewardModal.Visible(true)

-- Wait for the exit animation to finish before destroying the UI
local RootFrame = RewardModal.RootFrame

RootFrame.ClaimBtn.Signal.OnClick:Once("Activated", function(): ()
	RootFrame.Signal.OnVisibilityOut:Once("End", function(): ()
		-- Safe to destroy now that the exit transition is finished
		RewardModal.Unmount()
	end)

	RewardModal.Visible(false)
end)
```

**Scenario C — Non-Destructive Child Visibility Across Root `.Visible()` Toggles**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local InventoryHUD = require(StarterPlayer.StarterPlayerScripts.UI.InventoryHUD_GUI)

InventoryHUD.Mount(true)

-- Individually hide a nested panel
InventoryHUD.RootFrame.BagPanel.DetailsDrawer:Visible(false)

-- Closing and reopening the root UI preserves DetailsDrawer as hidden
InventoryHUD.Visible(false)
InventoryHUD.Visible(true) -- DetailsDrawer stays hidden until DetailsDrawer:Visible(true)
```

---

## Imperative `.Property` and `.Modifier` Updates

**Imperative Accessor Family.** Reads and updates live UI properties, modifiers, and runtime animation settings directly.

!!! info "Frame-0 Buffering"
    Writes made right after `Mount` buffer atomically and apply cleanly before the first rendered frame commits on screen. See **[API Reference — `.Property:Set`](apis.md#propertyset)** for full details.

**Scenario A — Frame-0 Theme Styling Before First Frame Commit**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local AlertHUD = require(StarterPlayer.StarterPlayerScripts.UI.AlertHUD_GUI)

AlertHUD.Mount(true)

-- Cache the element handle and accessor bags for repeated Frame-0 updates
local Banner = AlertHUD.RootFrame.Banner
local BannerProps = Banner.Property
local BannerMods = Banner.Modifier

BannerProps.BackgroundColor3:Set(Color3.fromRGB(30, 38, 54))
BannerProps.HoverDuration:Set(0.25)
BannerMods.UIGradient.Property.Rotation:Set(45)
BannerMods.UIStroke_1.Property.Color:Set(Color3.fromRGB(100, 195, 255))

-- Read-only fields (like UICorner.CornerRadius and AnchorPoint) expose :Get() only
local CornerRadius: UDim? = BannerMods.UICorner.Property.CornerRadius:Get()
local Anchor: Vector2? = BannerProps.AnchorPoint:Get()
```

**Scenario B — Live VisualEffect Tuning and Gradient Syncing**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local ShopHUD = require(StarterPlayer.StarterPlayerScripts.UI.ShopHUD_GUI)

ShopHUD.Mount(true)

-- Cache modifier handles to avoid repeating the path
local CardMods = ShopHUD.RootFrame.FeaturedCard.Modifier
local OutlineProps = CardMods.VisualEffectStrokeOutline.Property

-- Change duration on shimmering outline and adjust its outline transparency
OutlineProps.Duration:Set(1.2)
OutlineProps.Transparency:Set(0.15)

-- Updating a Custom Producer gradient updates every linked Consumer in the same GUI live
CardMods.VisualEffectBodyGradient.Property.CustomBodyGradient:Set(ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 200, 60)),
	ColorSequenceKeypoint.new(0.5, Color3.fromRGB(255, 250, 180)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 200, 60)),
}))
```

---

## `:Render` and `:Clear` for Dynamic Passive Widgets

**Element Handle Family.** Embeds reusable [`<ComponentName>_Component`](reference.md#active-vs-passive-exports) widgets dynamically into any element.

!!! info "Choosing `PreserveCanvasLayout`"
    Pass `true` (default) to map full-screen canvas coordinates into the target's local bounds, or `false` when mounting inside a [`UIListLayout`](https://create.roblox.com/docs/reference/engine/classes/UIListLayout) / [`UIGridLayout`](https://create.roblox.com/docs/reference/engine/classes/UIGridLayout) container. See **[API Reference — `:Render`](apis.md#handlerender)** for full details.

**Scenario A — Animated Toast Widget with Auto-Cleanup**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local MainHUD = require(StarterPlayer.StarterPlayerScripts.UI.MainHUD_GUI)
local ToastCard = require(StarterPlayer.StarterPlayerScripts.UI.ToastCard_Component)

MainHUD.Mount(true)

-- Spawn hidden inside ToastSpot so :Visible(true) triggers the entrance animation
local Toast = MainHUD.RootFrame.ToastSpot:Render(ToastCard, false)

Toast.ToastRoot.Title.Property.Text:Set("Quest Complete!")
Toast:Visible(true)

-- Clear only this widget instance once its exit animation concludes
Toast.ToastRoot.Signal.OnVisibilityOut:Once("End", function(): ()
	Toast:Clear()
end)

task.delay(2.5, function()
	Toast:Visible(false)
end)
```

**Scenario B — Spawning Items Inside a `ScrollingFrame` / `UIListLayout`**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local InventoryHUD = require(StarterPlayer.StarterPlayerScripts.UI.InventoryHUD_GUI)
local ItemSlot = require(StarterPlayer.StarterPlayerScripts.UI.ItemSlot_Component)

InventoryHUD.Mount(true)

-- Cache the container handle when rendering and clearing in the same slot
local ItemList = InventoryHUD.RootFrame.ItemList

-- Pass false as the 3rd argument so UIListLayout controls card size and spacing
local Card = ItemList:Render(ItemSlot, true --[[Visible]], false)

Card.SlotRoot.ItemName.Property.Text:Set("Iron Sword")

-- Calling :Clear() with no argument clears every dynamic widget in ItemList at once
local function clearInventoryList(): ()
	ItemList:Clear()
end
```

**Scenario C — Nested Passive-in-Passive Composition with Cascading `:Clear()`**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local MainHUD = require(StarterPlayer.StarterPlayerScripts.UI.MainHUD_GUI)
local ShopPanel = require(StarterPlayer.StarterPlayerScripts.UI.ShopPanel_Component)
local QuestBadge = require(StarterPlayer.StarterPlayerScripts.UI.QuestBadge_Component)

MainHUD.Mount(true)

-- Mount a Passive widget into a host element, then mount another Passive widget inside it
local ShopWidget = MainHUD.RootFrame.ContentSpot:Render(ShopPanel, true)
local NestedBadge = ShopWidget.PanelRoot.BadgeSlot:Render(QuestBadge, true)

NestedBadge.BadgeRoot.Label.Property.Text:Set("New!")

-- Clearing ShopWidget cascades down and cleans up NestedBadge automatically
ShopWidget.PanelRoot.CloseBtn.Signal.OnClick:Once("Activated", function(): ()
	ShopWidget:Clear() -- Or MainHUD.RootFrame.ContentSpot:Clear(ShopPanel)
end)
```

**Scenario D — Multiple Widgets in One Element with Targeted `:Clear(Component)`**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local MainHUD = require(StarterPlayer.StarterPlayerScripts.UI.MainHUD_GUI)
local BannerCard = require(StarterPlayer.StarterPlayerScripts.UI.BannerCard_Component)
local PromoCard = require(StarterPlayer.StarterPlayerScripts.UI.PromoCard_Component)
local AlertBadge = require(StarterPlayer.StarterPlayerScripts.UI.AlertBadge_Component)
local StatusChip = require(StarterPlayer.StarterPlayerScripts.UI.StatusChip_Component)

MainHUD.Mount(true)

-- Cache the slot handle when mounting or clearing multiple widgets in one element
local OverlaySpot = MainHUD.RootFrame.OverlaySpot

-- Multiple distinct Passive components can occupy the same element simultaneously
local Banner = OverlaySpot:Render(BannerCard, true)
local Promo = OverlaySpot:Render(PromoCard, true)
local Alert = OverlaySpot:Render(AlertBadge, true)
local Status = OverlaySpot:Render(StatusChip, true)

-- Target-clear only 2 of the 4 widgets; Promo and Status stay mounted untouched
OverlaySpot:Clear(BannerCard)
Alert:Clear() -- Equivalent to OverlaySpot:Clear(AlertBadge)
```

---

## Live `ViewportFrame` Orbit, `Cam*` Tuning & `:SetLiveSyncTarget`<sup>Pro</sup>

**Element Handle & Imperative Accessor Families.** Adjusts [`ViewportFrame`](https://create.roblox.com/docs/reference/engine/classes/ViewportFrame) [orbit framing & lighting](reference.md#viewportframe-3d-staging-worldmodel-cameramode) and [3D camera animations](reference.md#viewport-3d-animations-pro-only)<sup>Pro</sup> via [`.Property:Set`](apis.md#propertyset), or swaps live replicated [`Model`](https://create.roblox.com/docs/reference/engine/classes/Model) inspect targets via [`:SetLiveSyncTarget`](apis.md#setlivesynctarget)<sup>Pro</sup>. See **[Reference — `CameraMode` & First-Slot Priority](reference.md#cameramode-pro-options-and-priority)** for multi-slot tracking behavior.

**Scenario A — Unlocking `AutoFrameCamera`, Adjusting Lighting & Live-Tuning `Cam*` Presets**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local InspectHUD = require(StarterPlayer.StarterPlayerScripts.UI.InspectHUD_GUI)

InspectHUD.Mount(true)

local PreviewProps = InspectHUD.RootFrame.ItemPreview.Property

-- Always disable AutoFrameCamera before setting manual CameraDistance
PreviewProps.AutoFrameCamera:Set(false)
PreviewProps.CameraDistance:Set(9.5)
PreviewProps.CameraFieldOfView:Set(45)
PreviewProps.CameraAngles:Set(Vector3.new(-15, 145, 0))
PreviewProps.CameraOffset:Set(Vector3.new(0, 0.5, 0))

-- Update viewport lighting & tint live
PreviewProps.Ambient:Set(Color3.fromRGB(165, 175, 195))
PreviewProps.LightDirection:Set(Vector3.new(-1, -1, 0))

-- Context-sensitive 3D Camera Animation overrides (active only when preset is exported)
PreviewProps.CamStaticLoopDuration:Set(5.0)
PreviewProps.CamHoverDistance:Set(0.75) -- Clamped automatically for DollyZoom+ / DollyZoom- polarity
```

**Scenario B — Switching Inspect Targets at Runtime with [`:SetLiveSyncTarget`](apis.md#setlivesynctarget)<sup>Pro</sup>**

```luau
--!strict
local Workspace = game:GetService("Workspace")
local StarterPlayer = game:GetService("StarterPlayer")
local PortraitHUD = require(StarterPlayer.StarterPlayerScripts.UI.PortraitHUD_GUI)

PortraitHUD.Mount(true)

local PortraitViewport = PortraitHUD.RootFrame.CharacterCam

-- Dynamically inspect another rigged model on Slot #1
local BossModel = Workspace:FindFirstChild("DungeonBoss")

if BossModel and BossModel:IsA("Model") then
	PortraitViewport:SetLiveSyncTarget(BossModel, 1)
end

-- Later, revert Slot #1 back to its Studio-authored ModelSource entry (e.g., LocalPlayer)
PortraitHUD.RootFrame.ResetButton.Signal.OnClick:Connect("Activated", function(): ()
	PortraitViewport:SetLiveSyncTarget(nil, 1)
end)
```

---

## `:GetElement` and `.Signal.*` Subscriptions

**Element Handle & Signal Families.** Retrieves raw Roblox [Instance](https://create.roblox.com/docs/reference/engine/classes/Instance) objects for custom effects or binds typed button and text-box callbacks.

!!! warning "`:GetElement()` Scope & Property Mutation Safety"
    - **Elements Only:** `:GetElement()` is available only on element handles (`<_GUI>.<RootElement>` / `<_GUI>.<RootElement>.<ChildElement>`), not on modifiers.
    - **Do Not Mutate Properties Directly:** Avoid setting properties directly on the returned `Instance`; use `.Property.*:Set()` and `.Modifier.*.Property.*:Set()` instead, as direct writes bypass runtime tracking and cause state desyncs or unwanted behavior.
    - **Custom Animations:** Running custom animations on the returned `Instance` is allowed, but always capture and restore the exact resting baseline—otherwise the same desync or unwanted behavior will occur.

!!! tip "Reading from Signal-Provided Element Instances"
    `.Signal.*` callbacks (except `OnUnmount`) pass the live `Element` `Instance` directly as their first parameter. Because signals always fire at the exact live event, reading properties directly from that `Element` bypasses `:Get()` overhead and keeps your code cleaner by avoiding repeated handle path traversals (while still using `.Property.*:Set()` for any writes).

**Scenario A — Non-Yielding Peek vs. Default Wait for Raw Instances**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local HUD = require(StarterPlayer.StarterPlayerScripts.UI.HUD_GUI)

HUD.Mount(true)

local Card = HUD.RootFrame.Card

-- Instant check right after Mount() (returns nil if the first commit hasn't finished yet)
local ImmediateCard = Card:GetElement(0)

-- Wait up to the default 5 seconds if you need the committed Roblox Frame immediately
local CommittedCard = Card:GetElement()

if CommittedCard then
	print("Committed card size:", CommittedCard.AbsoluteSize)
end
```

**Scenario B — `TextBox` Focus, Text Filtering, and Cancelable Button Connections**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local SearchModal = require(StarterPlayer.StarterPlayerScripts.UI.SearchModal_GUI)

SearchModal.Mount(true)

local QuerySignals = SearchModal.RootFrame.QueryBox.Signal

local TextConn = QuerySignals.OnTextChanged:Connect(function(_Box, NewText: string): ()
	-- Fires live as the player types
	print("Filtering results for:", NewText)
end)

local FocusConn = QuerySignals.OnFocus:Connect("End", function(_Box, EnterPressed: boolean): ()
	if EnterPressed then
		-- Submit search when the player presses Enter
		SearchModal.Visible(false)
	end
end)

SearchModal.RootFrame.CloseBtn.Signal.OnUnmount:Once(function(): ()
	TextConn:Disconnect()
	FocusConn:Disconnect()
end)
```

**Scenario C — Direct Read on Signal-Provided `Element` + Typed `.Property`/`.Modifier` Update**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")
local SearchModal = require(StarterPlayer.StarterPlayerScripts.UI.SearchModal_GUI)

SearchModal.Mount(true)

local RootFrame = SearchModal.RootFrame

RootFrame.QueryBox.Signal.OnFocus:Connect("End", function(Box: TextBox): ()
	-- Read Box.Text directly from the signal's live Element (bypasses :Get() overhead)
	local HasQuery: boolean = #Box.Text > 0

	-- Apply state updates through .Property / .Modifier :Set() to keep baselines in sync
	RootFrame.SubmitBtn.Property.Interactable:Set(HasQuery)
	RootFrame.QueryBox.Modifier.UIStroke_1.Property.Color:Set(
		if HasQuery then Color3.fromRGB(90, 200, 130) else Color3.fromRGB(120, 125, 135)
	)
end)
```

---

## Direct UI Framework Composition (`<ComponentName>_Component`)

**Passive Component Surface.** Embeds exported components straight inside custom UI framework trees without creating a second host.

!!! note "When You Need This Pattern"
    In a full Lazy GUI Builder-driven project, you will rarely need this pattern (prefer `_GUI.Render(...)` or `Handle:Render(...)` instead so you keep typed element handles). This approach is primarily for existing UI framework-driven projects where new UIs built with the plugin need to plug into a legacy codebase.

**Scenario A — `React_Luau`: Conditional Widget Driven by Custom State**

```luau
--!strict
local StarterPlayer = game:GetService("StarterPlayer")

local React = require(StarterPlayer.StarterPlayerScripts.Lazy_GUI_Builder_Dependencies.Framework.React_Luau.React)
local ToastCard = require(StarterPlayer.StarterPlayerScripts.UI.ToastCard_Component)

local function CustomHUD(): any
	local ShowBanner, SetShowBanner = React.useState(true)

	return React.createElement("Frame", {
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
	}, {
		Banner = React.createElement(ToastCard, { Visible = ShowBanner }),
	})
end

return CustomHUD
```
