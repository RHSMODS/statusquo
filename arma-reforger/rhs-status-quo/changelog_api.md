---
description: >-
  This document is regenerated automatically from our systems at a time of a
  release.
---

# Changelog

<!-- reset point -->
﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿<!-- changelog insert -->

## 0.17.5335

<!-- revision 5335 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5335

_<mark style="color:red;">Date:</mark>_ Saturday, December 19, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 15 (5320)

_<mark style="color:red;">Changes:</mark>_ 2 additions, 5 improvements, 7 fixes and 0 deletions.
{% endhint %}


##### Added


[Added] RHS_MissileRegistrationComponent for rockets with no pick-up action or RHS seeker

[Added] Register third-party missiles using RHS_GenericSeekerComponent with the APS


##### Improved


[Improved] Accept APS toggle and smoke launcher requests only from the vehicle's own crew

[Improved] Reload hardkill launchers on the server only; switching the system back on no longer refills spent launchers

[Improved] Scan only missiles in flight instead of every registered rocket on the map

[Improved] Limit PKPAN sensor module discovery to one attempt per sensor tick

[Improved] Reject invalid (NaN or out of range) FCS solutions sent by clients


##### Fixed


[Fixed] Fixed blocked radio channel cycling

[Fixed] APS, sensor and softkill authority checks failing on a dedicated server while a gunner or driver is seated

[Fixed] Commander radial menu missing Hardkill, Softkill and Fire Smoke on dedicated server clients

[Fixed] Hardkill and softkill toggles from the crew menu not reaching the server

[Fixed] APS ignoring 9M119M Invar and SMAW Mk153 rockets

[Fixed] Thermal filter staying on when the gunner dies during the vision mode blink

[Fixed] Thermal gain keys staying active after leaving thermal mode


##### Deleted




## 0.17.5320

<!-- revision 5320 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5320

_<mark style="color:red;">Date:</mark>_ Thursday, December 17, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 39 (5281)

_<mark style="color:red;">Changes:</mark>_ 21 additions, 11 improvements, 10 fixes and 0 deletions.
{% endhint %}


##### Added


[Added] Added Thor Covert Vest

[Added] Added Ana Tactical Alpha (Atacs FG)

[Added] Added Defender 2 vest

[Added] Added Defender 2 vest with Ana Tactical Alpha rig

[Added] AKM metal magazines with 57N231, 57N231 1989, 57N231U, 57T231P, 7N23 and 57BZ231 loads

[Added] 7.62x39 versions of the 6P20, 6P44, DTK-1 and DTK-2 muzzle brakes

[Added] Added SV-98

[Added] T-90M added to vehicle catalog

[Added] T-90M Autoloader

[Added] T-90M Sosna-U / Kalina sights

[Added] T-90M interactive PMF screens (PlaceHolder)

[Added] RITA voice warning integration with APS, MWS, Hunter-Killer, and other T-90M systems

[Added] New 125mm ammo models, cosmetic rounds and propellant charges ()

[Added] Added USMC dump pouch

[Added] Added radial menu functionality for the commander to deploy smoke screens.

[Added] PKPAN system

[Added] PMF system for the T90M’s Driver, Gunner, and Commander

[Added] K-16 added to vehicle catalog

[Added] Added GPNVG-18

[Added] Added Fort Redut vest

[Added] Added Ana Tactical Alpha (Black, Atacs FG)


##### Improved


[Improved] AK-103 and AK-104: muzzle slot accepts only 7.62x39 devices

[Improved] ASC target box

[Improved] Thermal gain and pixelation filters now configurable with zoom level

[Improved] Turret stabilization can now cancel hull motion from firing (opt-in per vehicle)

[Improved] New Component to simulate fake vehicle motion physics

[Improved] Status indicators (hearing protection, weapon light/laser): new Insert / RB+D-pad right shortcut to hide and show them, with a brief hint; fixes [#1479](https://github.com/RHSMODS/statusquo/issues/1479)

[Improved] Radial menu keybind hint now hides 10 seconds after it appears

[Improved] T-90M bright interior light changed to yellow

[Improved] T-90M Sosna-U sight border increased by 10%

[Improved] T-90M thermal filter adjustments

[Improved] Target Recognition V2 now accounts for widget frame bounds


##### Fixed


[Fixed] AKM metal magazine: own name and correct ammo type

[Fixed] 6B46 double mesh ([#1474](https://github.com/RHSMODS/statusquo/issues/1474))

[Fixed] Firing now detects APFSDS ammunition for sabot/fin particles

[Fixed] Possible fix for player view getting stuck on MFD/PMF screens

[Fixed] MFD/PMF screens now work on attached turrets

[Fixed] T-90M ERA tiles were indestructible / side ERA stayed on the wreck

[Fixed] Hunter-Killer marker leaking outside the Kalina lens / showing as a dot

[Fixed] Crash with null muzzle in weapon recoil component

[Fixed] Weapon lights and lasers: switch click is now 3D for other players, about 20 dB quieter (matches the vanilla fire mode switch) and no longer plays when a player with a light comes into range; fixes [#1480](https://github.com/RHSMODS/statusquo/issues/1480)

[Fixed] T-90M main gun locking up when switching ammunition with another weapon selected


##### Deleted




## 0.17.5281

<!-- revision 5281 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5281

_<mark style="color:red;">Date:</mark>_ Thursday, November 5, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 44 (5237)

_<mark style="color:red;">Changes:</mark>_ 11 additions, 31 improvements, 28 fixes and 0 deletions.
{% endhint %}


##### Added


[Added] Added magazine repacking

[Added] Helstar, MS2000 and VIP strobes can now also be thrown or placed on objects (equip into grenade slot, LMB to throw, RMB then LMB to place); fixes [#403](https://github.com/RHSMODS/statusquo/issues/403); fixes [#775](https://github.com/RHSMODS/statusquo/issues/775)

[Added] Ability to toggle light and laser devices on a weapon independently through own keybinds (= and - by default, doubletap for mode switch, switch between similar type with ]), with small UI indicators; fixes [#1344](https://github.com/RHSMODS/statusquo/issues/1344)

[Added] Hearing protection system for active headphones, use H to toggle volume level. Unprotected will accelerate Tinnitus

[Added] You can now connect Vector 21 to DAGR and transfer target details

[Added] APS Hardkill sensor destruction (disables system when destroyed)

[Added] Individual launcher reload action for APS Hardkill

[Added] APS Hardkill interceptor damage (proximity to interceptor explosion now causes damage)

[Added] K-25 commander

[Added] K-25 Bulat Animations

[Added] Flip-up iron sights (M27/M38, RPG-7, HK416, MBUS, KAC, Matech) fold automatically when an optic is attached and unfold when it is removed; weapons spawned with an optic have them folded (not in preview); fixes [#1377](https://github.com/RHSMODS/statusquo/issues/1377)


##### Improved


[Improved] Moved K17 to new 1.9 wheeled setup

[Improved] K17 wheels should be more on par with Typhoon with respect to absorbing bullets

[Improved] Moved K4386 to new 1.9 wheeled setup

[Improved] Moved 2S1 to new 1.9 wheeled setup

[Improved] Moved T14 to new 1.9 wheeled setup

[Improved] Moved T90 to new 1.9 wheeled setup

[Improved] Moved K25 to new 1.9 wheeled setup

[Improved] Improved tracked vehicle handling

[Improved] Marine RTOs now equipped with FILBE radio backpacks and Vector 21.

[Improved] RHS_RadioSourceComponents are now properly cleaned up between sessions; fixes [#1475](https://github.com/RHSMODS/statusquo/issues/1475)

[Improved] Finalized DAGR navigation functionality, navigation to WPs and through Routes now possible

[Improved] Tweaked hearing protection with regard to distant shots, speed of sound taken into account

[Improved] Tinnitus stepping a bit more smooth and more clear ringing

[Improved] Finalize Orion functionality with regards to navigation. Can connect PDU-4 to it to get target information.

[Improved] Hearing protection keybind hint now disappears after some time

[Improved] Throwable strobes now defaults to smoke grenade slot instead of grenade slot

[Improved] Tinnutus threshold now depletes faster, half-life of 20 seconds instead of 45

[Improved] Orion compass refreshes more often now

[Improved] APS system rework

[Improved] APS Hardkill/Softkill turret rotation tracking

[Improved] Reformulated APS Softkill system

[Improved] APS Softkill smoke charges now consume vehicle ammunition

[Improved] APS Softkill automatic turret alignment towards detected threats

[Improved] FCS pitch angle adjustment without moving crosshair

[Improved] T-90M2 animations (procedural to Anim Graph transition and general improvements)

[Improved] T-90M2 commander stabilization component

[Improved] K-25 animations (procedural to Anim Graph transition and general improvements)

[Improved] Improved the weapon holster component to reflect better the usage of the sidearm; fixes [#1066](https://github.com/RHSMODS/statusquo/issues/1066)

[Improved] Tweaked SR-3M ammo and iron sights; fixes [#1151](https://github.com/RHSMODS/statusquo/issues/1151)

[Improved] Tweaks to 1P87 aiming; fixes [#1158](https://github.com/RHSMODS/statusquo/issues/1158)

[Improved] AI aiming tables for 9x39 SP5 and SP6 regenerated from the engine ballistics


##### Fixed


[Fixed] Fixed various GM-94 related issues; fixes [#1467](https://github.com/RHSMODS/statusquo/issues/1467)

[Fixed] Fixed some AK optic rail offsets; fixes [#1472](https://github.com/RHSMODS/statusquo/issues/1472)

[Fixed] LBT-1961 now blocks pouch slot; fixes [#1470](https://github.com/RHSMODS/statusquo/issues/1470)

[Fixed] Fixed missing fonts in Vector 21

[Fixed] Fixed Garmin and AN PRC152 render to texture targets not working in 1.9

[Fixed] Tinnutus no longer affects you if you are not in a living body

[Fixed] Boonie hats with Peltors were not engaging the hearing system

[Fixed] Fixed triplex overlay not appearing in MP

[Fixed] Callin action names were not showing in the radial

[Fixed] Fixed shimmering in the character hands due to thermal model shining through

[Fixed] Missing SCR_EditableVehicleUIInfo on various vehicle prefabs

[Fixed] Hardkill APS launcher selection incorrectly excluding the last available launcher

[Fixed] Fixed error in K4386 sound files; fixes [#1333](https://github.com/RHSMODS/statusquo/issues/1333)

[Fixed] Fixed Berezhok missiles; fixes [#1315](https://github.com/RHSMODS/statusquo/issues/1315)

[Fixed] Some fixes for the spectrum monitoring device

[Fixed] Fixed reload of USMC LAV -? M923 spawned now has the correct faction set so the LAV ammo should be there; fixes [#1287](https://github.com/RHSMODS/statusquo/issues/1287)

[Fixed] Fixed reload sound event flag on all turrets; fixes [#1267](https://github.com/RHSMODS/statusquo/issues/1267)

[Fixed] Bumped 3UBR6 init speed to try to get rid of the over spalling in tanks at short distances; temporary fix for [#1469](https://github.com/RHSMODS/statusquo/issues/1469)

[Fixed] Possible fix for vehicle gunner HUD staying on the screen after death; fixes [#1330](https://github.com/RHSMODS/statusquo/issues/1330)

[Fixed] Fixed possible crash with whip antenna script on vehicle destruction.

[Fixed] Fixed T-14 collider warnings in log; fixes [#1456](https://github.com/RHSMODS/statusquo/issues/1456)

[Fixed] Fixed FORECON/MARSOC missing equipment; fixes [#1386](https://github.com/RHSMODS/statusquo/issues/1386)

[Fixed] Overlapping issues on Bagari and Taktika vest colliders

[Fixed] RPO-A: rocket now hits the point of aim with the front post centred in the peep hole at all sight ranges; fixes [#1148](https://github.com/RHSMODS/statusquo/issues/1148)

[Fixed] SMAW: R now unloads a loaded rocket; fixes [#1154](https://github.com/RHSMODS/statusquo/issues/1154)

[Fixed] 1P87 with 1PN138: night vision no longer zooms, eyepiece size and brightness control corrected; fixes [#819](https://github.com/RHSMODS/statusquo/issues/819)

[Fixed] Null pointer in RHS_SwitchNearbyIRLights from deleted devices

[Fixed] NVG illuminator null camera handler


##### Deleted




## 0.17.5273

<!-- revision 5273 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5273

_<mark style="color:red;">Date:</mark>_ Saturday, October 31, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 12 (5261)

_<mark style="color:red;">Changes:</mark>_ 5 additions, 10 improvements, 13 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added


[Added] APS Hardkill sensor destruction (disables system when destroyed)

[Added] Individual launcher reload action for APS Hardkill

[Added] APS Hardkill interceptor damage (proximity to interceptor explosion now causes damage)

[Added] K-25 commander

[Added] K-25 Bulat Animations


##### Improved


[Improved] APS system rework

[Improved] APS Hardkill/Softkill turret rotation tracking

[Improved] Reformulated APS Softkill system

[Improved] APS Softkill smoke charges now consume vehicle ammunition

[Improved] APS Softkill automatic turret alignment towards detected threats

[Improved] FCS pitch angle adjustment without moving crosshair

[Improved] T-90M2 animations (procedural to Anim Graph transition and general improvements)

[Improved] T-90M2 commander stabilization component

[Improved] K-25 animations (procedural to Anim Graph transition and general improvements)

[Improved] Improved the weapon holster component to reflect better the usage of the sidearm; fixes [#1066](https://github.com/RHSMODS/statusquo/issues/1066)


##### Fixed


[Fixed] Missing SCR_EditableVehicleUIInfo on various vehicle prefabs

[Fixed] Hardkill APS launcher selection incorrectly excluding the last available launcher

[Fixed] Fixed error in K4386 sound files; fixes [#1333](https://github.com/RHSMODS/statusquo/issues/1333)

[Fixed] Fixed Berezhok missiles; fixes [#1315](https://github.com/RHSMODS/statusquo/issues/1315)

[Fixed] Some fixes for the spectrum monitoring device

[Fixed] Fixed reload of USMC LAV -? M923 spawned now has the correct faction set so the LAV ammo should be there; fixes [#1287](https://github.com/RHSMODS/statusquo/issues/1287)

[Fixed] Fixed reload sound event flag on all turrets; fixes [#1267](https://github.com/RHSMODS/statusquo/issues/1267)

[Fixed] Bumped 3UBR6 init speed to try to get rid of the over spalling in tanks at short distances; temporary fix for [#1469](https://github.com/RHSMODS/statusquo/issues/1469)

[Fixed] Possible fix for vehicle gunner HUD staying on the screen after death; fixes [#1330](https://github.com/RHSMODS/statusquo/issues/1330)

[Fixed] Fixed possible crash with whip antenna script on vehicle destruction.

[Fixed] Fixed T-14 collider warnings in log; fixes [#1456](https://github.com/RHSMODS/statusquo/issues/1456)

[Fixed] Fixed FORECON/MARSOC missing equipment; fixes [#1386](https://github.com/RHSMODS/statusquo/issues/1386)

[Fixed] Overlapping issues on Bagari and Taktika vest colliders


##### Deleted




## 0.17.5261

<!-- revision 5261 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5261

_<mark style="color:red;">Date:</mark>_ Tuesday, October 20, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 1 (5260)

_<mark style="color:red;">Changes:</mark>_ 0 additions, 0 improvements, 0 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added



##### Improved



##### Fixed



##### Deleted




## 0.17.5260

<!-- revision 5260 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5260

_<mark style="color:red;">Date:</mark>_ Monday, October 19, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 1 (5259)

_<mark style="color:red;">Changes:</mark>_ 0 additions, 0 improvements, 2 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added



##### Improved



##### Fixed


[Fixed] Callin action names were not showing in the radial

[Fixed] Fixed shimmering in the character hands due to thermal model shining through


##### Deleted




## 0.17.5259

<!-- revision 5259 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5259

_<mark style="color:red;">Date:</mark>_ Monday, October 19, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 3 (5256)

_<mark style="color:red;">Changes:</mark>_ 0 additions, 4 improvements, 1 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added



##### Improved


[Improved] Hearing protection keybind hint now disappears after some time

[Improved] Throwable strobes now defaults to smoke grenade slot instead of grenade slot

[Improved] Tinnutus threshold now depletes faster, half-life of 20 seconds instead of 45

[Improved] Orion compass refreshes more often now


##### Fixed


[Fixed] Fixed triplex overlay not appearing in MP


##### Deleted




## 0.17.5256

<!-- revision 5256 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5256

_<mark style="color:red;">Date:</mark>_ Sunday, October 18, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 3 (5253)

_<mark style="color:red;">Changes:</mark>_ 0 additions, 0 improvements, 1 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added



##### Improved



##### Fixed


[Fixed] Boonie hats with Peltors were not engaging the hearing system


##### Deleted




## 0.17.5253

<!-- revision 5253 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5253

_<mark style="color:red;">Date:</mark>_ Saturday, October 17, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 1 (5252)

_<mark style="color:red;">Changes:</mark>_ 0 additions, 0 improvements, 2 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added



##### Improved



##### Fixed


[Fixed] Fixed Garmin and AN PRC152 render to texture targets not working in 1.9

[Fixed] Tinnutus no longer affects you if you are not in a living body


##### Deleted




## 0.17.5252

<!-- revision 5252 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5252

_<mark style="color:red;">Date:</mark>_ Saturday, October 17, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 1 (5251)

_<mark style="color:red;">Changes:</mark>_ 0 additions, 3 improvements, 0 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added



##### Improved


[Improved] Tweaked hearing protection with regard to distant shots, speed of sound taken into account

[Improved] Tinnitus stepping a bit more smooth and more clear ringing

[Improved] Finalize Orion functionality with regards to navigation. Can connect PDU-4 to it to get target information.


##### Fixed



##### Deleted




## 0.17.5251

<!-- revision 5251 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5251

_<mark style="color:red;">Date:</mark>_ Saturday, October 17, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 3 (5248)

_<mark style="color:red;">Changes:</mark>_ 3 additions, 3 improvements, 1 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added


[Added] Ability to toggle light and laser devices on a weapon independently through own keybinds (= and - by default, doubletap for mode switch, switch between similar type with ]), with small UI indicators; fixes [#1344](https://github.com/RHSMODS/statusquo/issues/1344)

[Added] Hearing protection system for active headphones, use H to toggle volume level. Unprotected will accelerate Tinnitus

[Added] You can now connect Vector 21 to DAGR and transfer target details


##### Improved


[Improved] Marine RTOs now equipped with FILBE radio backpacks and Vector 21.

[Improved] RHS_RadioSourceComponents are now properly cleaned up between sessions; fixes [#1475](https://github.com/RHSMODS/statusquo/issues/1475)

[Improved] Finalized DAGR navigation functionality, navigation to WPs and through Routes now possible


##### Fixed


[Fixed] Fixed missing fonts in Vector 21


##### Deleted




## 0.17.5248

<!-- revision 5248 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5248

_<mark style="color:red;">Date:</mark>_ Wednesday, October 14, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 9 (5239)

_<mark style="color:red;">Changes:</mark>_ 2 additions, 8 improvements, 3 fixes and 0 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added


[Added] Added magazine repacking

[Added] Helstar, MS2000 and VIP strobes can now also be thrown or placed on objects (equip into grenade slot, LMB to throw, RMB then LMB to place); fixes [#403](https://github.com/RHSMODS/statusquo/issues/403); fixes [#775](https://github.com/RHSMODS/statusquo/issues/775)


##### Improved


[Improved] Moved K17 to new 1.9 wheeled setup

[Improved] K17 wheels should be more on par with Typhoon with respect to absorbing bullets

[Improved] Moved K4386 to new 1.9 wheeled setup

[Improved] Moved 2S1 to new 1.9 wheeled setup

[Improved] Moved T14 to new 1.9 wheeled setup

[Improved] Moved T90 to new 1.9 wheeled setup

[Improved] Moved K25 to new 1.9 wheeled setup

[Improved] Improved tracked vehicle handling


##### Fixed


[Fixed] Fixed various GM-94 related issues; fixes [#1467](https://github.com/RHSMODS/statusquo/issues/1467)

[Fixed] Fixed some AK optic rail offsets; fixes [#1472](https://github.com/RHSMODS/statusquo/issues/1472)

[Fixed] LBT-1961 now blocks pouch slot; fixes [#1470](https://github.com/RHSMODS/statusquo/issues/1470)


##### Deleted




## 0.17.5239

<!-- revision 5239 -->

{% hint style="info" %}
### **Release Meta Information**

_<mark style="color:red;">Built from Revision:</mark>_ 5239

_<mark style="color:red;">Date:</mark>_ Wednesday, October 7, 2026

_<mark style="color:red;">Revisions Since Last:</mark>_ 90 (5149)

_<mark style="color:red;">Changes:</mark>_ 10 additions, 11 improvements, 42 fixes and 5 deletions.
{% endhint %}


{% hint style="danger" %}
This release is only available on **Arma: Reforger Experimental**
{% endhint %}


##### Added


[Added] LBT-1961 and TT MK2 Strings, added to US and ION Arsenals

[Added] Added ARC V2 vest in RGR and MC variants

[Added] Added FILBE Assault backpack with radio

[Added] Added Matech BUIS

[Added] Added Radio_ANPRC152A_DEV.et (WIP), frequency switching implemented so far

[Added] Added new diag menu for creating touch-screen-based items (display bounds visualization, button visualization)

[Added] Added T14 turret depression limiter when rotating the turret towards the rear

[Added] Physics observer support to RHS_HelmetNodeStorageComponent for helmet knockoff handling

[Added] Knockoff support for RHS helmets with m_bIsDetachable enabled

[Added] Asset image generator script overrides


##### Improved


[Improved] M4A1 now equipped with Matech BUIS

[Improved] RHS_LoadoutSlotInfo improvements, thanks to Degman; fixes [#1440](https://github.com/RHSMODS/statusquo/issues/1440)

[Improved] Expose ClothNode Slotted Items in Backpack Inventory UI, thanks to Degman; fixes [#1441](https://github.com/RHSMODS/statusquo/issues/1441)

[Improved] RHS_MagazineAnimationComponent improvement, thanks to Degman; fixes [#1442](https://github.com/RHSMODS/statusquo/issues/1442)

[Improved] Typhoon windshield wipers can only be controlled by driver now; fixes [#1421](https://github.com/RHSMODS/statusquo/issues/1421)

[Improved] To UH1Y config files

[Improved] UH1Y blend files.

[Improved] 6B23 with 6Sh117 now blocks vest loadouts so you can no longer double layer

[Improved] Removed possibility to put armored plates into 6Sh117; fixes [#1457](https://github.com/RHSMODS/statusquo/issues/1457)

[Improved] Redone all vest prefab inventory previews

[Improved] Various weapon prefabs that inherited incorrect strings


##### Fixed


[Fixed] Fixed T14 Get out action showing when in driver triplex view; fixes [#1430](https://github.com/RHSMODS/statusquo/issues/1430)

[Fixed] Removed clothing offset from the core radio prefab

[Fixed] Fixed Vehicle Triplex blocking UI elements

[Fixed] RHS Faction errors

[Fixed] Fixed T14 Hatch texture bleeding in exterior light when closed

[Fixed] Wristwatch render targets crashing dedicated servers and widget cleanup

[Fixed] Russian AA-AVS vests now slot Granit plates instead of ESAPI; fixes [#1429](https://github.com/RHSMODS/statusquo/issues/1429)

[Fixed] Removed default plates from LBT1961 and TT Mk2 rigs; fixes [#1436](https://github.com/RHSMODS/statusquo/issues/1436)

[Fixed] Fixed rangefinder loosing context after coming out of ADS; fixes [#1437](https://github.com/RHSMODS/statusquo/issues/1437), [#1444](https://github.com/RHSMODS/statusquo/issues/1444)

[Fixed] Get Out and Open Door actions no longer appear when looking through driver triplex in T-14; fixes [#1448](https://github.com/RHSMODS/statusquo/issues/1448)

[Fixed] Some AA-CPC MC pouch presets had FG textures; fixes [#1402](https://github.com/RHSMODS/statusquo/issues/1402)

[Fixed] AA-CPC could not load dropped Granit plates back; fixes [#1428](https://github.com/RHSMODS/statusquo/issues/1428)

[Fixed] Fixed GM94 RplComponent problems; fixes [#1420](https://github.com/RHSMODS/statusquo/issues/1420)

[Fixed] BNZ pouch presets were not saving to the arsenal; fixes [#1460](https://github.com/RHSMODS/statusquo/issues/1460)

[Fixed] Fixed unstable call to RandomInt() in APSV2 script, resolving a recurring crash

[Fixed] Potential T14 turret crash related to destruction

[Fixed] Supply drop callins would get stuck in midair

[Fixed] Enemies could see markers for offensive callins

[Fixed] Offensive callin markers displayed the wrong player name

[Fixed] Offensive callin markers are now properly cleaned up when cancelled

[Fixed] Callins were blocked when the character was in a crouched or prone stance

[Fixed] Fixed T14/K17 Commander seat rotating with Gunner turret; fixes [#1464](https://github.com/RHSMODS/statusquo/issues/1464); fixes [#1446](https://github.com/RHSMODS/statusquo/issues/1446)

[Fixed] Fixed T14 Gunner seat positions; fixes [#1461](https://github.com/RHSMODS/statusquo/issues/1461)

[Fixed] Fixed K4386/K17 dual-feed cannon fire rate increase bug; fixes [#1446](https://github.com/RHSMODS/statusquo/issues/1446)

[Fixed] OG-7V was spawning anti-tank spall projectiles

[Fixed] Updated optic layers and material overrides to latest Reforger standards, resolving nighttime matte lens glow

[Fixed] TA31 reticle texture conflict between 3D materials and 2D sights

[Fixed] Arsenal restores no longer loop indefinitely and freeze the server

[Fixed] Sliding attachment positions are now saved and restored for the correct weapon

[Fixed] Saved loadouts are no longer deleted when RHS extra data is missing

[Fixed] Camo headgear is now preserved when spawning Arsenal loadouts (restored missing Reforger v1.8.x code)

[Fixed] Item insertion now correctly checks that both network storages exist (restored missing Reforger v1.8.x code)

[Fixed] NVG device cleanup code

[Fixed] Attachment swapping and restore inventory focus after replacements

[Fixed] Clothing attachment validation on blocked slots

[Fixed] Missing vanilla helmet knockoff handling in the armor damage override

[Fixed] Corrected and simplified helmet item colliders to prevent knocked off helmets falling through terrain

[Fixed] Garmin watch screens appearing grey when inactive or remaining blank until first inspection after spawning

[Fixed] Corrected Garmin watch screen materials for night time rendering

[Fixed] More fixes for various callin faction related issues and cleanup; fixes [#1471](https://github.com/RHSMODS/statusquo/issues/1471)

[Fixed] Collider issues on Harris bipod

[Fixed] Watch component not working on dedicated servers


##### Deleted


[Removed] Obsolete callsigns config file

[Removed] EditorImageGenerator scripts that already exist in vanilla Reforger

[Removed] VONMenuActiveActionCondition null reference workaround that now exists in vanilla Reforger

[Removed] Obsolete turret zoom workaround

[Removed] Legacy reticle workaround on RHS_2DPIPSightsComponent


