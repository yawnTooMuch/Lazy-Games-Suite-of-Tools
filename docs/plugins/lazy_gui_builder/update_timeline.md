# Update Timeline

Release history, version numbers, and ongoing improvements for **Lazy GUI Builder**.

---

## Upcoming Update

!!! note "Free vs. Pro Update Scope"
    All **Major** updates (including additional UI frameworks) are exclusive to **Pro**—the **Free** edition supports `React_Luau` only. **Minor** and **Patch** updates will also be available in the **Free** edition where applicable.

| Major | Minor | Patch |
| :--- | :--- | :--- |
| **Additional UI framework export support** | **Planned editor & workflow enhancements**<br>• Gradient child support on stroke modifier<br>• `ViewportFrame` complete implementation capabilities (3D models, `WorldModel`, & `CurrentCamera` support)<br>• Support community-designed editor themes<sup>Pro</sup> | **Ongoing stability & bug fixes** |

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
 **v1.0.2** | `2026-12-09` | Enforced Roblox's single-`Contextual` `UIStroke` limit per element across the Properties Editor: automatically defaults additional `UIStroke` modifiers to `Border` and blocks conflicting `Contextual`/`Dual` switches **(Pro & Free)**; cross-validates `VisualEffectOutlineStrokeGradient` / `VisualEffectStrokeApplyMode` against attached `UIStroke` cards and guards `ElementType` text conversions **(Pro)**. |
| **v1.0.1** | `2026-12-09` | Added opt-in `AllowDuplicate` parameter on `.Render()` / `:Render()` for multi-instance Passive widgets and updated `:Clear(Component)` to unmount all matching duplicates while keeping `Widget:Clear()` per instance (Pro & Free). |
| **v1.0.0** | `2026-12-08` | Initial public release — visual drag-and-drop canvas, 10 `GuiObject` elements, 15 modifiers, `React_Luau` Active/Passive exports, lossless re-import, and Pro animations/VisualEffects/macros. |

</div>

</div>
