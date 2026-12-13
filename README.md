# ⚔️ Quest Adventure

<div align="center">

![Unity](https://img.shields.io/badge/Unity-6000.5.6f1-black?style=for-the-badge&logo=unity)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Pipeline](https://img.shields.io/badge/Render%20Pipeline-URP%202D-blue?style=for-the-badge)
![Type](https://img.shields.io/badge/Course%20Project-Udemy%20Unity%206%20RPG-purple?style=for-the-badge)

**Complete 2D Action RPG implementation built while completing *The Ultimate Guide to Creating an RPG Game in Unity 6* (Udemy), covering scalable RPG state machines, combat, stats, skill trees, inventory/crafting, quests, and persistence.**

[📜 View Udemy Certificate](https://udemy-certificate.s3.amazonaws.com/pdf/UC-ec8db864-b021-4954-bf8e-d2030aa34c4c.pdf)

</div>

---

## 📚 Course Context

This repository contains my full hands-on implementation (**193 C# scripts** across 4 scenes) from the Udemy course ***The Ultimate Guide to Creating an RPG Game in Unity 6*** (`07/2026 – 12/2026`). The project served as my practical foundation for modular C# architecture, `ScriptableObject`-driven data design, and complex UI/gameplay integration in Unity 6.

---

## ✨ Systems Implemented

* **Hierarchical Entity & Enemy FSM (`StateMachine/`, `PlayerStates/`, `EnemyStates/`):** Modular state machine architecture driving 15 player states (movement, dash, wall slide, attacks, counter, skill casts) and 7 enemy states across multiple enemy archetypes (Archer, Mage, Reaper).
* **Combat & Interfaces (`IDamageable`, `ICounterable`, `IInteractable`):** Physics 2D combat hitboxes, status effects (`Entity_StatusHandler`), knockback/VFX feedback (`Entity_VFX`), and event-driven health/combat delegates.
* **Data-Driven `ScriptableObject` Architecture (`Assets/Scripts/Data/`):** 11 `ScriptableObject` asset types powering items (`ItemDataSO`, `ItemListDataSO`), item effects (`ItemEffect_DataSO`), skills (`SkillDataSO`), stats (`StatSetupDataSO`), quests (`QuestDatabaseSO`), dialogue (`DialogueLineSO`, `DialogueSpeakerSO`), and audio (`AudioDatabaseSO`).
* **RPG Progression & UI Systems (`UI/`, `InventorySystem/`, `SkillSystem/`, `StatSystem/`):** Character stats & modifiers, unlockable skill tree (`UI_SkillTree`, `UI_SkillSlot`), inventory/equipment/storage/merchant/crafting slots using `UnityEngine.EventSystems` (`IPointer` handlers), quest tracking (`QuestUI`), and `AudioMixer` volume controls (`UI_Options`).
* **Persistence (`SaveSystem/`):** JSON serialization (`FileDataHandler`, `SaveManager`, `GameData`, `ISaveable`, generic `SerializableDictionary`) with optional data encryption and cross-scene portals (`SceneManager`).

---

## 📁 Project Structure

```text
Assets/
├── Scenes/
│   ├── MainMenu.unity
│   ├── Level_0.unity
│   ├── LeveL_1.unity
│   └── LeveL_2.unity
├── Data/                       # ScriptableObject databases (Items, Skills, Stats, Quests, Dialogue, Audio)
├── InputSystem/                # Unity New Input System action maps
└── Scripts/
    ├── StateMachine/           # Base FSM framework
    ├── Entity/                 # Shared Entity, Combat, Health, StatusHandler, VFX, DropManager
    ├── Player/ & PlayerStates/ # Player controller & 15 FSM states
    ├── Enemy/ & EnemyStates/   # Enemy archetypes (Archer, Mage, Reaper) & 7 FSM states
    ├── SkillSystem/            # Modular skills & projectile/shard objects
    ├── StatSystem/             # Dynamic RPG stats & modifiers
    ├── InventorySystem/        # Inventory, Equipment, Storage, Merchant
    ├── InteractiveObjects/     # Checkpoints, Chests, Blacksmith, Portals
    ├── SaveSystem/             # SaveManager, FileDataHandler, GameData, ISaveable, SerializableDictionary
    ├── Data/                   # ScriptableObject definitions & item effects
    └── UI/                     # CharacterUI, CraftUI, InGameUI, QuestUI, SkillTreeUI, Options
```

---

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/Towie1206/Quest_Adventure.git
   ```
2. Open the project folder in **Unity Hub** using **Unity 6 (`6000.5.6f1`)** or newer.
3. Open `Assets/Scenes/MainMenu.unity` and press **Play**.

---

## 👤 Author

**Nguyen Cong Bang** — Unity / C# Gameplay Developer  
GitHub: [@Towie1206](https://github.com/Towie1206) • Itch.io: [towie1206.itch.io](https://towie1206.itch.io)
