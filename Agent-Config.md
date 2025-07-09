# 🛠️ Agent Configuration Guide – *Aegis Ops Mod*

The **Aegis Ops** mod provides a highly customizable Agent system. This guide explains how to configure skins, weapons, and ammo behavior to suit your gameplay or modpack balance.

---

## 🎨 Custom Skin Configuration

After launching the mod for the first time, a skin folder will be generated at:

/config/aegisops/skins/

This folder includes:

- `male/` – for wide model skins (based on Minecraft "Steve")
- `female/` – for slim model skins (based on Minecraft "Alex")

### How it works:

- Each Agent has a **50% chance** to be male or female on spawn.
- Based on gender, a **random skin** is selected from the corresponding folder.
- Skins are selected by **filename**, and filenames can be anything.
- Reloading the game updates the available skin list.

> ⚠ **Important**: If you remove or rename a skin file that an Agent is using, the game may behave unexpectedly. (This will be improved in future updates.)

---

## 🔫 Weapon & Ammo Configuration

Each Agent class has specific weapon permissions and virtual ammo limits. These can be adjusted per class.

### TACZ Gun Compatibility (Default)

| Class        | Allowed TACZ Weapons         |
|-------------|------------------------------|
| All Classes | Pistol                       |
| Soldier     | Rifle, SMG                  |
| Sniper      | Rifle, Sniper               |
| Heavy       | Shotgun, MG                 |
| Demolition  | SMG                         |
| Engineer    | Rifle                       |
| Swordman    | Shotgun                     |

### Custom Guns

- When adding new TACZ gun packs, **you must manually whitelist each gun** in the class config.
- If you delete the class config file, the mod will generate a **fresh config** with defaults for all registered guns.

---

### ⚔️ Melee Weapon Compatibility

- By default, **all agents can use vanilla Minecraft melee weapons**.
- For modded melee weapons, you must **manually add each entry**.
- This will become more important once **Swordman AI** is expanded.

---

## 📦 Virtual Ammo System

Agents use virtual ammo as a way to balance resource consumption and dispenser behavior.

### Max Virtual Ammo

- Sets how much ammo an agent can store internally.
- One shot = one virtual ammo.
- Set to `0` to **disable** virtual ammo usage for that class.

### Charge per Ammo

- Controls **how many dispenser charges** are consumed per virtual ammo refilled.
- This helps balance powerful classes like Snipers.

#### Example:
Sniper:
* Max Virtual Ammo: 20
* Charge Per Ammo: 3
* Total Charge Cost: 20 * 3 = 60 per full reload
This prevents stacking agents like snipers without consuming base resources.
---

## 🧩 Notes

- All configuration files can be found under:
/config/aegisops/
- Changes require **game reload** to take effect.