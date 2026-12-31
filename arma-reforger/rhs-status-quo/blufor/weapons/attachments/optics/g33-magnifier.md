# G33 Magnifier

{% hint style="info" %}
Introduced in **0.17**
{% endhint %}

The G33 is a 3x magnifier on a flip-to-side mount. It sits on the rail behind a red dot or holographic sight and magnifies the view through that sight.

<figure><img src="../../../../../../.gitbook/assets/g33-magnifier-m4a1.webp" alt="G33 magnifier behind an SU-231A/PEQ holographic sight on an M4A1"><figcaption><p>G33 behind an SU-231A/PEQ on the M4A1</p></figcaption></figure>

## Description

The G33 has no reticle. It shows the reticle of the sight in front of it, with the same shape, color and brightness.

<figure><img src="../../../../../../.gitbook/assets/g33-magnifier-sight-picture.webp" alt="View through the G33 with the reticle of the holographic sight in the center"><figcaption><p>View through the G33</p></figcaption></figure>

When you select the sight in front, the G33 flips to the right side of the weapon.

<figure><img src="../../../../../../.gitbook/assets/g33-magnifier-flipped.webp" alt="View through the holographic sight with the G33 flipped to the right side"><figcaption><p>The G33 flips out of the way when you use the sight in front</p></figcaption></figure>

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| **`Middle mouse button`** (short push) while you aim, or **`D-pad right`** on a gamepad | Switch sights | The G33 flips in or out, and you aim through the selected sight. |
| **`Middle mouse button`** (hold) while you aim | Change the reticle illumination | The illumination of the sight in front changes, also when you look through the G33. |
| **`R`** (hold), then the flip action on the G33 | Flip the G33 by hand | The G33 flips, and the weapon selects the matching sight. |
| **`R`** (hold), then the slide action on the G33 | Move the G33 on the rail | The G33 moves forward or back. |

These are the default keys.

### Attach the G33

1. Remove the scope, the rear iron sight or the carry handle, if the weapon has one of them.
2. Attach a compatible sight. This step is optional.
3. Attach the G33 to the magnifier slot of the weapon.

If the sight is in the way, it moves forward to make room. It goes back when you remove the G33.

{% hint style="warning" %}
You cannot attach the G33 together with a scope, a night vision sight or a thermal sight. You must remove one of them first.
{% endhint %}

If the G33 is the only sight on the weapon, it works as a 3x optic without a reticle.

## Compatibility

### Sights

The G33 works with these sights:

* SU-231A/PEQ, SU-231C and EXPS3 series
* Aimpoint T1 and SU-278/PVS
* Vzor-3
* RMR
* 1P87, but not together with the 1P90 or the 1PN138

The low version fits better behind sights on a low mount.

### Weapons

These weapons have a magnifier slot. The AK family, PKM, PKP and RPK need a version with an optic rail on the receiver or dust cover.

| Type | Weapons |
| --- | --- |
| BLUFOR rifles | M4A1 family, HK416A5, M27 IAR, M40 |
| REDFOR rifles | AK-74M and AK-100 series, AK-200 series, AKM, AKS-74UN (B-33 rail), AN-94, SV-98 |
| Machine guns | M240, PKM and PKP (B-51 rail), RPK-74M, RPK-74N |

## Specifications

| Category | Data |
| --- | --- |
| Magnification | 3x |
| Weight | 312 g |
| Mount | Flip-to-side, MIL-STD-1913 rail |
| Night vision compatible | Yes |
| Arsenal | USMC, ION |
| Supply cost | 25 |

## Variants

<figure><img src="../../../../../../.gitbook/assets/g33-magnifier-variants.webp" alt="Four G33 magnifiers: standard black, standard tan, low black and low tan"><figcaption><p>From left to right: standard black, standard FDE, low black, low FDE</p></figcaption></figure>

| Variant | Description |
| --- | --- |
| Standard | The body sits on a spacer. |
| Low | The mount has no spacer, and the body sits 6.9 mm lower. |

Both variants are available in black and in FDE.

## Related pages

* [Weapon Sights and Magnifiers](../../../../for-developers/weapon-sights-and-magnifiers.md): how to add a magnifier or a compatible sight to your mod.
* [1P87](../../../../redfor/weapons/attachments/optics/1p87/README.md)

## Prefabs

{% hint style="info" %}
Use these prefabs in Workbench or in your own mission/mod.
{% endhint %}

| Prefab | Description |
| --- | --- |
| `{69A2D1C7E40B5315}Prefabs/Weapons/Attachments/Optics/g33/Optic_G33.et` | Base prefab, standard, black |
| `{69A2D1C7E40B5812}Prefabs/Weapons/Attachments/Optics/g33/Optic_G33_tan.et` | Standard, FDE |
| `{69A2D1C7E40B5811}Prefabs/Weapons/Attachments/Optics/g33/Optic_G33_low.et` | Low, black |
| `{69A2D1C7E40B5813}Prefabs/Weapons/Attachments/Optics/g33/Optic_G33_low_tan.et` | Low, FDE |
| `{69A2D1C7E40B5729}Prefabs/Weapons/Rifles/M4A1/Rifle_M4A1_RAS_EXPS_G33.et` | M4A1 RAS with an SU-231A/PEQ and a G33 |
