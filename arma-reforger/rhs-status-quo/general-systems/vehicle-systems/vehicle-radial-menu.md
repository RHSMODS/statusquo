# Vehicle Radial Menu

{% hint style="info" %}
Introduced in **0.15**
{% endhint %}

The vehicle radial menu is where you control the systems of an RHS vehicle: engine, lights, vision modes, countermeasures, ammunition and more. It shows only the entries that exist on your vehicle and belong to your seat.

## Requirements

* You must be inside a vehicle seat. The menu does not open on foot.
* The vehicle must have at least one RHS menu entry for your seat. An empty menu does not open.

## How it works

The menu groups entries into up to five categories. A category is shown only when it has entries for you.

| Category | Contents |
| --- | --- |
| **Role Actions** | Systems tied to your seat: engine and ESS for the driver, APS and passenger control for the commander, and similar. |
| **Primary Actions** | Vision modes and the ballistic computer for the gunner and commander. |
| **Weapons** | One entry per weapon of your turret, plus ammunition selection. Gunner seats only. |
| **Hunter-Killer** | The Hunter-Killer controls. Gunner and commander seats, on vehicles with the system. |
| **General Controls** | Lights, hatches and other controls for the driver, gunner and commander. Passengers do not get this category. |

Entries that cannot be used right now are hidden. The menu reads the vehicle state every time it opens, so the labels are always current. For example the engine entry reads **Engine: ON** or **Engine: OFF**.

Your seat is taken from the seat name: driver, gunner or commander. Any other seat is a passenger.

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| Hold **`\`** | Open the radial menu | Opens the menu for your seat. |
| Mouse | Choose a category or entry | Highlights it. |
| Left click | Confirm | Runs the entry or opens the category. |
| **Back** entry | Close the category | Returns to the main menu. |

### Gamepad

| Buttons | Action |
| --- | --- |
| Hold **`RB`**, or press **`View`** | Open the radial menu |

All keys can be changed in **Settings > Keybinds** under the **RHS** category.

## Entries on the T-90M

### Driver

| Entry | Category | What it does |
| --- | --- | --- |
| **Engine: ON / OFF** | Role | Starts or stops the engine. |
| **Engine Smoke Generating System** | Role | Starts the [Engine Smoke System](engine-smoke-system.md). Shows **Cooldown** and the seconds left while the smoke runs. |
| **Light: ON / OFF** | General | Headlights. |
| **Hi Light: ON / OFF** | General | High beams. |
| **Interior Light Dim: ON / OFF** | General | Dim interior lamp. |
| **Interior Red Dim: ON / OFF** | General | Red dim interior lamp. |
| **Voice annunciator: ON / OFF** | General | Switches the RITA voice warnings on or off for **you only**. It does not mute other crew members. |
| **Close Hatches (n)** | General | Closes every open hatch and door of the vehicle. The number is how many are open. |
| **Fire Suppression** | General | Puts out the fire. See [Fire Suppression](fire-suppression.md). |

### Gunner

| Entry | Category | What it does |
| --- | --- | --- |
| **Vision: Normal** | Primary | Switches the sight to normal vision. |
| **Vision: Night** | Primary | Switches the sight to night vision. Reads **[ON]** while active. |
| **Vision: Thermal** | Primary | Switches the sight to thermal. Select it again to cycle the thermal filters. Leaving thermal remembers the last filter. |
| **Thermal Filter: name** | Primary | Changes the thermal filter. |
| Weapon names | Weapons | Selects that weapon. |
| **Ammo: APFSDS**, **HEAT**, **HE-Frag**, **ATGM** | Weapons | Selects the next round for the [Autoloader](autoloader.md). Hidden when that type is out of rounds. |
| **HK: Enable / Disable** | Hunter-Killer | Turns the Hunter-Killer on or off. |
| **HK: Cycle Targets (n/m)** | Hunter-Killer | Moves to the next marked target. Shown only with two or more targets. |
| **HK: Aim Turret** | Hunter-Killer | Turns the turret to the active target. |
| **HK: Delete Target** | Hunter-Killer | Deletes the marked target under your crosshair. |
| **Close Hatches**, **Fire Suppression** | General | As for the driver. |

### Commander

| Entry | Category | What it does |
| --- | --- | --- |
| **Hardkill: ON / OFF** | Role | Switches the APS interceptors. Reads **Need Reload** when empty. See [APS](active-protection-system.md). |
| **Softkill: ON / OFF** | Role | Switches the automatic smoke. |
| **Fire smoke** | Role | Fires one smoke burst by hand. |
| **Eject Passengers (n)** | Role | Throws every passenger out of the vehicle at once. Shown only when someone is riding as a passenger. The number is how many. |
| **Vision: Normal**, **Night**, **Thermal**, **Thermal Filter** | Primary | Same as for the gunner, for the commander sight. |
| **HK: Add Target (n/3)** | Hunter-Killer | Marks the point under your crosshair for the gunner. Up to three marks. Reads **Full** when there are three. |
| **HK: Delete Target** | Hunter-Killer | Deletes the mark under your crosshair. |
| **HK: Set Priority** | Hunter-Killer | Makes the mark under your crosshair the first target. |
| **Close Hatches**, **Fire Suppression** | General | As for the driver. |

The commander Hunter-Killer entries appear only while the gunner has the Hunter-Killer switched on.

## Known limitations

* Entries are hidden, not greyed out, when they cannot be used.
* Passengers only get the entries that are assigned to every seat.
* The **Ballistic Computer [ON/OFF]** entry exists in the system but is not fitted to the T-90M.

## Related pages

* [Active Protection System](active-protection-system.md)
* [Autoloader](autoloader.md)
* [Engine Smoke System](engine-smoke-system.md)
* [Fire Suppression](fire-suppression.md)
* [Fire Control System](fire-control-system.md)
* [RHS Radial Menu](../radial-menu.md)
