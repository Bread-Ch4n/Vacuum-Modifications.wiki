## Reference Resources

1. **Gamepad Controls** – Use the names from the **Control** column:  
   [Unity Input System Gamepad Manual](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/Gamepad.html#controls)

2. **Keyboard Keys** – Use the **Name** column:  
   [Unity Input System Key API](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/api/UnityEngine.InputSystem.Key.html#fields)

3. **Dumped Input Bindings** – Check the generated file:  
   `UserData/VacuumModifications/InputBindingsDump.txt` which generates when you enter the main menu.

---

## Config File Structure

All settings are stored in `UserData/VacuumModifications/VacuumModifications.cfg`. To reset it just delete the `VacuumModifications.cfg` file

### Example Configuration

```cfg
[Vacuum_Modification_Player_Preferences]
Insta_Vacpack = { Enabled = true, Hotkeys = [ "<Keyboard>/LeftCtrl", "<Gamepad>/buttonNorth" ] }
Vacuum_Shoot_Cooldown = { Cooldown = 0.12, Enabled = true }
Player_Item_Limit = { Enabled = true, Limit = 1000 }

[Vacuum_Modification_Collectors_Preferences]
Plort_Collector_Limit = { Enabled = true, Limit = 1000 }
Elder_Collector_Limit = { Enabled = true, Limit = 1000 }

[Vacuum_Modification_Feeder_Preferences]
Feeder_Limit = { Enabled = true, Limit = 1000 }

[Vacuum_Modification_Silo_Preferences]
Silo_Custom_Limit = { Enabled = true, Limit = 1000 }

[Vacuum_Modification_Compatibility_Preferences]
Half-space_for_More_Vaccables_Mod_Largos = false
```