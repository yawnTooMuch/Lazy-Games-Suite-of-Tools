# Update Timeline

Release history, version numbers, and ongoing improvements for **Lazy GUI Builder**.

---

## Upcoming Update

!!! note "Free vs. Pro Update Scope"
    All **Major** updates (including additional UI frameworks) are exclusive to **Pro**—the **Free** edition supports `React_Luau` only. **Minor** and **Patch** updates will also be available in the **Free** edition where applicable.

| Major | Minor | Patch |
| :--- | :--- | :--- |
| **Additional UI framework export support** | **Planned editor & workflow enhancements**<br>• Gradient child support on stroke modifier<br>• Support community-designed editor themes<sup>Pro</sup><br>• Canvas zooming support<sup>Pro</sup><br>• Keyboard hotkeys & shortcuts<sup>Pro</sup> | **Ongoing stability & bug fixes**<br>• Type wrapper to fix Luau type checker limits on large UI component exports |

---

<div class="update-timeline-grid" markdown>

<div markdown>

## Constant Update

- **Stability Updates:** Ongoing bug fixes, edge-case hardening, studio performance optimizations, strict Luau typing refinements, and Roblox Engine compatibility maintenance across all releases.

</div>

<div markdown>

## Version History

*Latest updates appear at the top; older updates move to the bottom.*

| Version | Date | What's Updated |
| :--- | :--- | :--- |
| **v1.1.0** | `2026-12-19` | Complete `ViewportFrame` 3D pipeline **(Pro & Free)**: multi-slot **Source Container** staging (Explorer `Link` & `AssetID`), `AutoFrameCamera` + Orbit Camera framing, `WorldModel` / `SkyReflections`, exported non-blocking `ViewportRuntime` (`20s` replication wait & fallback cube), `Skeleton`<sup>Pro</sup> 3D snapshot export, Smart raw Studio `ViewportFrame` import extraction, `CameraMode`<sup>Pro</sup> (`LockFacing`, `FollowRoot`, `FollowHead`), `LiveSync`<sup>Pro</sup> + `:SetLiveSyncTarget()`, `RigAnim`<sup>Pro</sup>, 3D `Cam*`/`Obj*`<sup>Pro</sup> camera and per-slot object animations, and Viewport & Source Container precision dials<sup>Pro</sup> (`18` per-place gear sensitivity modals), along with bug fixes and runtime optimizations. |
| **v1.0.2** | `2026-12-09` | Enforced Roblox's single-`Contextual` `UIStroke` limit per element across the Properties Editor: automatically defaults additional `UIStroke` modifiers to `Border` and blocks conflicting `Contextual`/`Dual` switches **(Pro & Free)**; cross-validates `VisualEffectOutlineStrokeGradient` / `VisualEffectStrokeApplyMode` against attached `UIStroke` cards and guards `ElementType` text conversions **(Pro)**. |
| **v1.0.1** | `2026-12-09` | Added opt-in `AllowDuplicate` parameter on `.Render()` / `:Render()` for multi-instance Passive widgets and updated `.Clear(Component)`/`:Clear(Component)` to unmount all matching duplicates while keeping `Widget:Clear()` per instance (Pro & Free). |
| **v1.0.0** | `2026-12-07` | Initial public release — visual drag-and-drop canvas, 10 `GuiObject` elements, 15 modifiers, `React_Luau` Active/Passive exports, lossless re-import, and Pro animations/VisualEffects/macros. |

</div>

</div>
