# PKPAN PMF (Commander Screen)

{% hint style="info" %}
Introduced in **0.17**
{% endhint %}

The PKPAN PMF is the T-90M commander's touchscreen. It brings together the tactical map, the vehicle status, the target manager, the indirect fire computer and the active protection panel.

<figure><img src="../../../../.gitbook/assets/pkpan-pmf-boot-screen.png" alt="PKPAN PMF boot screen"><figcaption><p>PKPAN PMF boot screen</p></figcaption></figure>

{% hint style="warning" %}
The PKPAN PMF is **not** the PKPAN sight. The sight is the commander's 2D sight. See [PKPAN Sight](pkpan-commander-sight.md).
{% endhint %}

## Requirements

* A T-90M, in the commander seat.
* The vehicle must be running for the screen to show data.

## How it works

### Using the screen

1. Look at the screen and use the **Look** action (**`F`**) to move your view onto it.
2. Move the mouse: a touch cursor appears on the screen and the system pointer is hidden.
3. Click the buttons. Clicks go to the screen and do not fire the weapon.
4. Use **Look** again to leave.

The touch cursor trails the mouse by about two frames. This is normal.

### Startup

When the screen powers on it runs a boot sequence: first the BIOS screen with the memory test, then the system loading log, which ends with **System ready**. The map appears after that.

### Language

The screen starts in Russian, like the real device. You can switch to English in **Settings**. The change applies to every window.

### Top bar

| Field | Shows |
| --- | --- |
| **LT** / **OT** (**ПВ** / **ОВ**) | The in-game time. |
| Officer | The name of the player in the commander seat. |
| **Training task** (**УТР** / **TRN**) | Training mode button. It has no effect yet. |
| Coordinates | The tank position. |
| Speed and heading | The current speed and the hull direction in degrees. |
| Windows button (right corner) | Opens the **Windows** menu. |

### Windows menu

The **Windows** menu opens the screen's windows:

| Window | What it does |
| --- | --- |
| **Map** | Closes the open windows and returns to the map. |
| **Status** | Opens the vehicle status window. |
| **Targets** | Opens the target manager. |
| **Active protection** | Opens the APS panel. |
| **Settings** | Opens the settings. |

### Map

The map starts centered on the tank. An arrow shows your tank, pointing in the hull direction.

It also shows:

* **Friendly vehicles** nearby, with name and distance. Only vehicles already loaded on your machine appear (up to about 3 km).
* **Game map markers** placed by players on your team, with the distance to them.
* **Armor markers**, shared between the armored crews of the same team.

Clicking a vehicle, marker or flag (with no tool selected) opens an **Information** window with the name, type, distance, bearing and coordinates, and a button to delete it.

**Toolbar**

| Button | Action |
| --- | --- |
| Map | Shows or hides the place names. |
| Contrast | Changes the map brightness. |
| Gear | Opens the settings. |
| Flag | Marker tool: click the map to create a marker there. Click the button again to turn it off. |
| Compass | Locks the map on the tank. While locked, the map follows the tank and cannot be dragged. |
| Diamond | No function yet. |
| **+** / **−** | Zooms the map in and out. The mouse wheel does the same. |
| Reset | Returns to the default zoom and centers on the tank. |

Drag the map with the mouse to move the view.

### Creating a marker

Clicking the map with the flag tool, or **Add** in the target manager, opens the **New marker** window:

| Field | What it does |
| --- | --- |
| **Name** | The marker name. Type it with the on-screen **Keyboard** (Russian or English) or pick one of the **Preset names**: Tank, APC/IFV, Infantry, ATGM, Ambush, Landmark, Depot, Target. |
| **Coordinates** | The marker coordinates. They are filled in with the clicked point and can be edited. |
| **Icon** | **Enemy**, **Friend** or **Target**. |
| **Visible to** | **Everyone**: becomes a game map marker, visible to the whole team. **Armor**: becomes an armor marker, visible only to the armored crews of the team. |

**OK** creates the marker, **Cancel** closes without creating it and **Clear** erases the name.

### Status window

<figure><img src="../../../../.gitbook/assets/pkpan-pmf-status-window.png" alt="Equipment status window"><figcaption><p>Equipment status window</p></figcaption></figure>

The **Equipment status** window has two pages, chosen under **Function**:

**Info from DKMV** (vehicle state):

| Field | Shows |
| --- | --- |
| Speed | The current speed. |
| Engine | Engine state and damage. |
| Movement | Stopped, forward or reverse. |
| Transmission | Transmission damage. |
| Chassis | Track and chassis damage. |
| Signal «Fire» | Whether the vehicle is on fire. |
| Distance traveled, Engine hours | Kilometers and hours since you started. They are counted on your machine only. |

Fields with no data source, such as the DKMV link, the cooling system and the air filter, show **no data**.

**Turret status**:

| Field | Shows |
| --- | --- |
| Turret drive | Whether the turret drive works. |
| Turret azimuth | The turret direction. |
| Gun elevation | The gun elevation. |
| Commander sight, Sight state | The state of the commander sight. |
| Fire control | Whether the fire control system is active. |
| Rangefinder, Range | The rangefinder state (**measuring** or **ready**) and the last measured range. |

The **BTVT** button on the screen also opens and closes this window.

### Target manager

<figure><img src="../../../../.gitbook/assets/pkpan-pmf-target-manager.png" alt="Target management window"><figcaption><p>Target management window</p></figcaption></figure>

The **Target management** window lists your targets and markers with number, name, kind, coordinates, creation time and range. Click a row to select a target.

| Button | Action |
| --- | --- |
| **Up** / **Down** | Changes the selected target. |
| **Add** | Creates a new target at the center of the map (opens the **New marker** window). |
| **Edit** | Edits the selected target. Game map markers cannot be edited. |
| **Show** | Closes the window and shows the target on the map. |
| **Delete** | Deletes the selected target. |
| **Send** | Sends the target to the armored crews of the team. Once sent, it becomes an armor marker. |
| **Aim gunner** | Turns the main turret to the target. |
| **Aim commander** | Turns the commander cupola to the target. |
| **Stop** | Stops the turn. |
| **Fire solution** | Opens the indirect fire computer for the selected target. |
| **Auto LRF** | Turns on automatic marking by the rangefinder (see below). |
| **Close** | Closes the window. |

In the kind column, **[A]** marks targets visible only to armor.

**Auto LRF**: while the button is on, every new rangefinder measurement creates a **Target LRF** target at the measured point, shared with the armored crews. A measurement less than 15 m from the previous one does not create a new target.

### Indirect fire computer

<figure><img src="../../../../.gitbook/assets/pkpan-pmf-fire-solution.png" alt="Fire solution window with an ammunition error"><figcaption><p>Fire solution window with an ammunition error</p></figcaption></figure>

The **Fire solution** window computes an indirect shot of the main gun at the selected target, with the loaded ammunition:

| Field | Shows |
| --- | --- |
| Target | The target name. |
| Ammunition | The round loaded in the gun. |
| Range | The horizontal distance to the target. |
| Azimuth | The direction in degrees and in mils (6000 per circle). |
| Elevation | The gun angle in degrees and in mils. |
| Flight time | The projectile flight time. |
| Elevation limits | The elevation limits of the gun. |

The box at the bottom shows **Solution ready** or the reason for the error:

| Error | Reason |
| --- | --- |
| **ammunition not supported** | Only HEAT and HE-Frag can be used for indirect fire. Change the ammunition. |
| **too close** | The target is less than 50 m away. |
| **out of range** | The projectile cannot reach the target. |
| **elevation above gun limit** / **below gun limit** | The required angle is outside the gun limits. |

With a valid solution, **Aim** turns the gun to the computed azimuth and elevation. **Back** returns to the target manager and **Close** closes the window.

### Active protection panel

<figure><img src="../../../../.gitbook/assets/pkpan-pmf-aps-panel.png" alt="Active protection window"><figcaption><p>Active protection window</p></figcaption></figure>

The **Active protection** window shows the state of the [Active Protection System](active-protection-system.md):

* **Sector coverage**: the tank seen from above, with the eight hardkill sectors. Each sector shows the interceptors left in it (for example **4/4**). Colors: **green** healthy, **red** sensor pod lost, **yellow** threat coming from that sector, **gray** system off.
* **State**: whether the system (**System**) and smoke (**Smoke screen**) are on, the current threat (**Threat**), and the interceptors and smoke rounds left.
* **Interceptor ammunition**: one square per interceptor. Yellow is loaded, black is spent.
* **Event log**: the system log. When opened it shows the self-test. After that it records every threat, interceptor fired, sector lost or restored, smoke screen, reload, and when the system is switched on or off.

### Settings

<figure><img src="../../../../.gitbook/assets/pkpan-pmf-settings.png" alt="Settings window"><figcaption><p>Settings window</p></figcaption></figure>

| Option | What it does |
| --- | --- |
| **Language** | Russian or English, for every window. |
| **Map layers** | Turns the map layers on and off: **Base map**, **Topography**, **Roads**, **Buildings** and **Place names**. |
| **Name size** | Size of the place names: **Small**, **Medium** or **Large**. |

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| **`F`** at the screen | Look | Enters or leaves the screen view. |
| Mouse | Move cursor | Moves the touch cursor. |
| Left click | Press | Presses the button under the cursor, or selects an object on the map. |
| Click and drag | Move the map | Drags the map (unless it is locked on the tank). |
| Mouse wheel | Zoom | Zooms the map in and out. |

All keys can be changed in **Settings > Keybinds** under the **RHS** category. **`F`** is the default interact key.

## Known limitations

* The diamond button and the **Training task** button have no function yet.
* Friendly vehicles only appear on the map once they are loaded on your machine.
* Distance traveled and engine hours are local to your machine.
* The indirect fire computer only accepts HEAT and HE-Frag.

## Related pages

* [PKPAN Sight (commander 2D sight)](pkpan-commander-sight.md)
* [Active Protection System](active-protection-system.md)
* [Fire Control System](fire-control-system.md)
* [PMF-5.1](../pmf-5.1.md)
* [T-90M](../../redfor/vehicles/t-90m.md)
