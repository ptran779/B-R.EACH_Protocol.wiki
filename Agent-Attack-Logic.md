# 🧠 Agent AI Behavior – *Aegis Ops Mod*

Agent AI in Aegis Ops is divided into two core systems:

- **🎯 Targeting Goals** – How agents detect and track enemies
- **⚔️ Attacking Goals** – How agents decide to engage in combat

---

## 🎯 Targeting System

The **targeting system** handles **marking enemies** for attack. Once an enemy is marked, the Agent will keep tracking it until it is manually removed from the attack goal logic.

### Marking Conditions

An enemy can be marked in **three ways**:

- **Hits the Agent**
- **Hits the Agent’s owner** (player who deployed it)
- **Detected via periodic scan** based on the Agent's **seeking mode**

Marked enemies are passed to the attacking logic for processing.

---

## ⚔️ Attacking System

There are two attack behaviors depending on the Agent's class:

1. **Normal Attack** – Used by all classes
2. **Special AI** – Unique behavior depending on class (e.g. Medic heal, Engineer deploy, Sniper crouch)

### Normal Attack Logic

Normal attacks are distance-based and use four configurable parameters:

| Parameter         | Description |
|------------------|-------------|
| `meleeRange`      | Below this range, Agent uses melee weapon (if available) |
| `gunLowRange`     | Between `meleeRange` and `gunLowRange`, Agent uses gun **without aiming** (hip-fire); straddles backward slightly |
| `gunHighRange`    | Between `gunLowRange` and `gunHighRange`, Agent uses gun **with aiming** (increased accuracy) |
| `maxRange`        | Between `gunHighRange` and `maxRange`, Agent moves closer |
| *(> maxRange)*    | Target is dropped and ignored |

> 🗡 **Melee Fallback Logic**:  
If no usable gun is equipped (or no ammo is available) **but** the Agent has a melee weapon, then `meleeRange` is **doubled**, encouraging close-combat fallback.

---

## 📌 Notes

- All values are configurable per class.
- Special AI logic is class-specific and tied to abilities/items (e.g., Sniper may gain extra accuracy or movement logic).
- Future updates may refine targeting and add additional special behaviors.

