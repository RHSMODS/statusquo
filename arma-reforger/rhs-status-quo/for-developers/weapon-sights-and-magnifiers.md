# Weapon Sights and Magnifiers

## Purpose

This guide shows how to set up a red dot sight, a scope and a magnifier with RHS: Status Quo. It also shows how to add a magnifier slot to a weapon. For the player side, see [G33 Magnifier](../blufor/weapons/attachments/optics/g33-magnifier.md).

## Prerequisites

* RHS: Status Quo as a dependency of your mod.
* An imported model with a collider.
* A weapon with a rail that uses the RHS slide system, see [Sliding Attachments](sliding-attachments.md).

## Select the sight component

Each sight prefab has one main sight component. Start from the parent prefab in this table:

| Sight type | Component | Parent prefab |
| --- | --- | --- |
| Red dot or holographic sight | `RHS_CollimatorSightsComponent` | `{6AC534A7590A67B5}Prefabs/Weapons/Attachments/Core/Optic_Collimator_Base.et` |
| Scope | `RHS_2DPIPSightsComponent` | `{061785BDE2DB997E}Prefabs/Weapons/Attachments/Core/Optic_Scope_Base.et` |
| Magnifier behind a red dot | `RHS_MagnifierSightsComponent` | `{69A2D1C7E40B5315}Prefabs/Weapons/Attachments/Optics/g33/Optic_G33.et` |
| Iron sight | `SightsComponent` | `{E8DCF8A85533895A}Prefabs/Weapons/Attachments/Core/Optic_Base.et` |

`RHS_MagnifierSightsComponent` inherits from `RHS_2DPIPSightsComponent`, so it has all attributes of a scope.

## Set up a red dot or holographic sight

1. Add these bones or empties to the model: the eye position, the center of the glass, the top left corner of the glass and the bottom right corner of the glass.
2. Make a prefab that inherits from `Optic_Collimator_Base.et`, and set the model.
3. Set the attachment type, for example `AttachmentOpticsRIS1913Short`.
4. Use `RHS_CollimatorSightsComponent` as the sight component.
5. Set **SightsPosition** to the eye bone.
6. Set **CollimatorCenter**, **CollimatorTopLeft** and **CollimatorBottomRight** to the bones of the glass.
7. Set the reticle size with **ReticleDefaultAngularSize** and **ReticleDefaultTexturePortion**.
8. Add the reticle colors to **ReticleColors**.
9. Add `RHS_SlideAttachmentAction` to let the player move the sight on the rail.
10. If the sight fits in front of a magnifier, enable **m\_bIsMagnifierCompatible** (category RHS).

{% hint style="warning" %}
**m\_bIsMagnifierCompatible** is off by default. The player cannot mount a rail sight without this flag together with a magnifier.
{% endhint %}

This example is a part of the SU-231A/PEQ prefab:

```
RHS_CollimatorSightsComponent "{5D0CC83435B55855}" {
 SightsPosition PointInfo "{5CF0DCE307FB9719}" {
  PivotID "eye"
 }
 CollimatorTopLeft PointInfo "{5CF0DAB909047386}" {
  PivotID "collimator_TL"
 }
 CollimatorBottomRight PointInfo "{5CF0DAB8E59B1363}" {
  PivotID "collimator_BR"
 }
 CollimatorCenter PointInfo "{5CF0E5F804BFB63F}" {
  PivotID "collimator_center"
 }
 ReticleDefaultAngularSize 2.04
 ReticleDefaultTexturePortion 0.44
 m_bIsMagnifierCompatible 1
}
```

## Set up a scope

1. Make a prefab that inherits from `Optic_Scope_Base.et`, and set the model.
2. Use `RHS_2DPIPSightsComponent` as the sight component.
3. Set **SightsPosition** to the eye position behind the scope.
4. Set the attributes in the table below.

| Attribute | Description | TA31RCO | G33 |
| --- | --- | --- | --- |
| **m\_fMagnification** | Magnification of the scope | 4 | 3 |
| **SightsFOVInfo** > **m\_fBaseZoom** | Zoom of the view. Use the same value as the magnification. | 4 | 3 |
| **m\_fObjectiveFov** | Field of view of the scope, in degrees | 7.022 | 12 |
| **m\_fScopeRadius** | Radius of the scope picture, in meters | 0.0128 | 0.0149 |
| **m\_sReticleTexture** | Reticle texture | ACOG reticle | Empty |
| **m\_fReticleAngularSize** | Size of the reticle, in degrees | 5.625 | Not set |
| **m\_fReticlePortion** | Part of the texture that the reticle fills | 0.67627 | Not set |
| **m\_fReticleBaseZoom** | Zoom at which the reticle size is correct | 4 | 3 |
| **m\_rScopeHDRMatrial** | HDR material of the scope picture | Own material | Own material |
| **m\_bIsNVGCompatible** | The scope works with night vision goggles | 1 | 1 |

The model needs a separate mesh for the scope picture. In the G33 this mesh uses the shared material `{1C8A9AC4A0AE4921}Assets/Weapons/Attachments/Optics/Shared/SightsPIPMaterial.emat`.

## How a magnifier works

The magnifier finds the red dot in front of it and shows its reticle. The player flips the magnifier with the normal key to switch sights.

```mermaid
flowchart TD
    A[Player switches sights] --> B{Magnifier selected?}
    B -- Yes --> C[Magnifier flips in]
    B -- No --> D[Magnifier flips to the side]
    C --> E{Red dot in front, on the same axis?}
    E -- Yes --> F[Magnifier shows the reticle of the red dot]
    E -- No --> G[View without a reticle]
```

These rules apply:

* The red dot must be in front of the magnifier. The distance between the two axes must be 20 mm or less.
* The magnifier takes the shape, the color and the brightness from the red dot. You do not set up a reticle.
* The illumination key changes the red dot while the player looks through the magnifier.
* The red dot moves forward if it is in the way. The gap to the magnifier is 3 mm. The system calculates it from the bounds of the models.
* The sights with the flag, and only those, fit together with a magnifier. The rule covers all sights with the type `AttachmentOpticsRIS1913` or a type that inherits from it.

## Add a magnifier slot to a weapon

{% hint style="info" %}
Weapons that inherit from an RHS weapon with a magnifier slot already have it. See the list on the [G33 Magnifier](../blufor/weapons/attachments/optics/g33-magnifier.md#weapons) page.
{% endhint %}

1. Set up the optic slot as a sliding slot, see [Sliding Attachments](sliding-attachments.md). The weapon must have `RHS_WeaponRplComponent`.
2. Make sure that **AttachmentObstructs** is 0 on the optic slot. With the value 1, the player cannot select the magnifier.
3. Add an `AttachmentSlotComponent` to the `WeaponComponent`. Put it after the other slots.
4. Set **AttachmentSlot** to `RHS_SlidingInventoryStorageSlot`.
5. Set **AttachmentType** to `AttachmentRIS1913Magnifier`.
6. Set **PivotID** to the same pivot as the optic slot.
7. Set **Offset** to the same height as the optic slot, and to a position near the rear end of the rail.
8. Set the slide limits from the two ends of the rail.
9. Set **AttachmentObstructs** to 0 and **ShowInInspection** to 1.
10. Set **InspectionWidgetOffset** to put the marker above the slot in the weapon inspection. The value is in weapon space.

This example is the slot of the M4A1:

```
AttachmentSlotComponent "{69A2D1C7E40B5720}" {
 AttachmentSlot RHS_SlidingInventoryStorageSlot Magnifier {
  Offset 0 0.1118 -0.035
  MergePhysics 1
  InspectionWidgetOffset 0 0.1422 -0.05
  m_fMaximumPositiveSlideOffset 0.0515
  m_fMaximumNegativeSlideOffset -0.0215
 }
 AttachmentType AttachmentRIS1913Magnifier "{69A2D1C7E40B5721}" {
 }
 AttachmentObstructs 0
 ShowInInspection 1
}
```

{% hint style="warning" %}
If a child prefab changes the **Offset** of the optic slot, change the **Offset** of the magnifier slot too. If not, the two sights are at different heights.
{% endhint %}

### Iron sights

* To keep the iron sights of the weapon out of the switch order, set **SightsSwitchSkip** to 1 on the `SightsComponent` of the weapon. The weapon still uses them when it has no other sight.
* To stop a rear iron sight and a magnifier on the same rail position, use `SCR_WeaponAttachmentObstructionAttributes`. Add it to **CustomAttributes** of both prefabs, and add the type of the other item to **m\_aObstructedAttachmentTypes**. See `Optic_G33.et` and `BUIS_Rear_base.et`.

## Make a new magnifier

1. Give the model two bones: a root bone for the base, and a flip bone on the hinge pin for the body.
2. Attach the body, the lenses, the scope picture mesh and the `eye` point to the flip bone.
3. Make a procedural animation that turns the flip bone from a signal. The G33 uses the signal `MagnifierFlip` with a value from 0 to 90 and a 300 ms transition.
4. Make a prefab that inherits from `Optic_G33.et`, and set your model.
5. Set your animation and the name of the flip bone in the `ProcAnimComponent`.
6. Set **m\_fMagnification**, **m\_fBaseZoom**, **m\_fObjectiveFov** and **m\_fScopeRadius**.
7. Set **m\_sSignalName**, **m\_fUnfoldedAngle** and **m\_fFoldedAngle** on `RHS_FlipMagnifierUserAction`.
8. Set **m\_fBaseHalfLength** on `RHS_SlideAttachmentAction` to half of the length of the mount.

If the model uses the same bone names and hinge position as the G33, you can keep the animation. `Optic_G33_low.et` is an example: it changes only the model, the name and the description.

For a color variant, make a child prefab that replaces only the material. See `Optic_G33_tan.et`.

{% hint style="info" %}
An attachment on a weapon that lies on the ground does not play its procedural animation. Test the flip with the weapon in the hands of a character.
{% endhint %}

## Reference

| Class | Description |
| --- | --- |
| `RHS_MagnifierSightsComponent` | Sight component of a magnifier. `GetMagnifier()` returns it for an item, and `FindOnWeapon()` returns the magnifier of a weapon. |
| `RHS_FlipMagnifierUserAction` | Flip action. It selects the matching sight after the flip. A magnifier must have this action. |
| `RHS_SlideAttachmentAction` | Slide action for all attachments on a sliding slot. |
| `RHS_SlidingInventoryStorageSlot` | Sliding slot. `GetCurrentSlideOffset()` returns the offset from the player, and `GetPlacedSlideOffset()` returns the real offset with the magnifier. |
| `AttachmentRIS1913Magnifier` | Attachment type of the magnifier and its slot. |
| `SCR_CollimatorSightsComponent.IsMagnifierCompatible()` | Returns the value of the magnifier flag of a sight. |

## Known limitations

* The compatibility rule applies when a player attaches an item. It does not check the attachments that you set in a prefab.
* The arsenal can offer a sight that does not fit together with the magnifier. The weapon does not accept it.
* The magnified reticle does not include the elevation correction of the red dot.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| The player cannot switch to the magnifier. | Set **AttachmentObstructs** to 0 on the optic slot and on the magnifier slot. |
| The iron sights are in the switch order behind the red dot. | Set **SightsSwitchSkip** to 1 on the `SightsComponent` of the weapon. |
| The magnifier shows no reticle. | Make sure that the red dot is in front, at the same height, and that its **Collimator** points are set. |
| The weapon does not accept your red dot together with the magnifier. | Enable **m\_bIsMagnifierCompatible** on the red dot. |
| Other players do not see the slide position. | Add `RHS_WeaponRplComponent` to the weapon. |
| The marker is not visible in the weapon inspection. | Set **ShowInInspection** to 1 on the slot. |

## Prefabs

| Prefab | Description |
| --- | --- |
| `{69A2D1C7E40B5315}Prefabs/Weapons/Attachments/Optics/g33/Optic_G33.et` | Magnifier |
| `{69A2D1C7E40B5811}Prefabs/Weapons/Attachments/Optics/g33/Optic_G33_low.et` | Magnifier with a different model |
| `{7A384E61D86D580F}Prefabs/Weapons/Attachments/Optics/exps/Optic_su231A_base.et` | Holographic sight with the magnifier flag |
| `{482B9B157016B0DC}Prefabs/Weapons/Attachments/Optics/aimpoint_t1/Optic_t1_base.et` | Red dot sight with the magnifier flag |
| `{5D117F017CF82EFC}Prefabs/Weapons/Attachments/Optics/ta31rco/Optic_TA31RCO_base.et` | Scope with a fixed magnification |
| `{69A2D1C7E40B5729}Prefabs/Weapons/Rifles/M4A1/Rifle_M4A1_RAS_EXPS_G33.et` | Weapon with a red dot and a magnifier |
