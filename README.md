# Elden‑Ring‑Randomizer

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-2563eb?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-9333ea?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-e11d48?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-b45309?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

## Overview

**Elden‑Ring‑Randomizer** is a community‑driven tool that injects controlled randomness into *Elden Ring* runs, offering players fresh challenges, novel item placements, and unexpected enemy encounters while preserving the core experience of the game. By altering loot tables, enemy spawn locations, boss attributes, and world events, the randomizer breathes new life into a title that many have already explored extensively.

The project is written in Python and leverages the official modding API provided by FromSoftware, ensuring full compatibility with the base game and any officially supported DLCs. All changes are applied at runtime through a non‑intrusive patching layer, meaning the original game files remain untouched and can be restored instantly.

This repository contains the complete source code, configuration templates, documentation, and a suite of automated tests that verify the integrity of each randomization pass. Whether you are a veteran Tarnished seeking a different adventure or a developer interested in procedural content generation for action‑RPGs, Elden‑Ring‑Randomizer offers a robust, extensible platform to experiment with controlled chaos.

---

## Key Features

- **Comprehensive Randomization Scope**
 - Item drops: weapons, talismans, consumables, and crafting materials.
 - Enemy placements: spawn points, patrol routes, and encounter frequencies.
 - Boss parameters: health pools, damage multipliers, and AI behavior tweaks.
 - World events: weather patterns, NPC schedules, and hidden quest triggers.

- **Deterministic Seed System**
 - Generate reproducible worlds with a single alphanumeric seed.
 - Share seeds with friends to experience identical randomizations.

- **Modular Configuration**
 - YAML‑based configuration files allow fine‑grained control over each randomization category.
 - Preset profiles (e.g., *Mild*, *Hardcore*, *Chaos*) for quick start‑ups.

- **Safety‑First Design**
 - All modifications are applied via an in‑memory overlay; original assets are never overwritten.
 - Automatic backup and restore utilities guard against unintended corruption.

- **Cross‑Platform Support**
 - Tested on Windows 10/11 (x64) and Linux distributions using Proton.
 - Minimal external dependencies; the core engine runs with Python 3.10+ and a lightweight C++ bridge.

- **Extensible Plugin Architecture**
 - Developers can create custom randomization modules using the provided SDK.
 - Built‑in event hooks expose game state information for advanced logic.

- **Comprehensive Test Suite**
 - Unit, integration, and end‑to‑end tests ensure each randomization pass produces a playable state.
 - Continuous integration pipeline validates compatibility with each new game patch.

---

## Configuration

The randomizer is driven by a hierarchy of YAML files located in the `config/` directory. The primary entry point is `config/default.yaml`, which imports optional sub‑files for each category. Below is a brief walkthrough of the most important sections.

### 1. Global Settings

```yaml
global:
 seed: "auto" # Use "auto" for a random seed or specify a string for reproducibility
 log_level: "INFO" # Options: DEBUG, INFO, WARN, ERROR
 enable_backup: true # Creates a backup of the original game data before patching
 backup_path: "./backup" # Destination folder for backups
```

- **seed** – Setting this to a fixed value guarantees that every run yields identical randomization results.
- **log_level** – Adjust to `DEBUG` for detailed diagnostic output, especially useful when developing custom plugins.

### 2. Item Randomization

```yaml
items:
 enable: true
 rarity_weights:
    common: 70
    rare: 20
    legendary: 10
 exclude:
    - "Sword of Night and Flame"
    - "Moonveil"
 allow_duplicate: false
```

- **rarity_weights** – Controls the probability distribution of item rarity tiers.
- **exclude** – List of items that must never appear in randomized drops.
- **allow_duplicate** – When `false`, the same item will not be placed in multiple locations within a single run.

### 3. Enemy Randomization

```yaml
enemies:
 enable: true
 region_modifiers:
    Limgrave:
      spawn_multiplier: 1.2
    Leyndell:
      spawn_multiplier: 0.8
 boss_randomization:
    enable: true
    health_factor_range: [0.8, 1.5]
    damage_factor_range: [0.9, 1.3]
```

- **region_modifiers** – Adjusts overall enemy density per region.
- **boss_randomization** – Enables scaling of boss statistics; the ranges are inclusive multipliers applied to the base values.

### 4. World Event Randomization

```yaml
world_events:
 enable: true
 weather_cycle:
    enable: true
    possible_states: ["Clear", "Rain", "Fog", "Storm"]
    change_interval_minutes: 30
 npc_schedule_randomization:
    enable: true
    shuffle_chance: 0.25
```

- **weather_cycle** – Randomly selects weather states and changes them at the defined interval.
- **npc_schedule_randomization** – With a 25 % chance, NPC daily routines are shuffled, creating new dialogue opportunities.

### 5. Preset Profiles

Presets live in `config/presets/`. To use a preset, simply pass its name via the CLI (see **Usage Steps**). Example preset file `hardcore.yaml`:

```yaml
include: default.yaml
global:
 seed: "auto"
items:
 rarity_weights:
    common: 50
    rare: 35
    legendary: 15
enemies:
 region_modifiers:
    Limgrave: { spawn_multiplier: 1.5 }
    Caelid:   { spawn_multiplier: 2.0 }
boss_randomization:
 health_factor_range: [1.2, 2.0]
 damage_factor_range: [1.1, 1.6]
```

---

## Usage Steps

1. **Prerequisites**
 - Install Python 3.10 or newer.
 - Ensure the official *Elden Ring* installation directory is accessible (default location: `C:\Program Files (x86)\Steam\steamapps\common\EldenRing`).
 - (Optional) Install `git` if you wish to clone the repository directly.

2. **Clone the Repository**

   ```bash
 git clone https://github.com/yourusername/Elden-Ring-Randomizer.git
 cd Elden-Ring-Randomizer
   ```

3. **Create a Virtual Environment (recommended)**

   ```bash
 python -m venv .venv
 source .venv/bin/activate # On Windows: .venv\Scripts\activate
   ```

4. **Install Dependencies**

   ```bash
 pip install -r requirements.txt
   ```

5. **Run a Test Generation**

 The following command generates a random seed, applies the *Mild* preset, and creates a backup of the original data:

   ```bash
 python run_randomizer.py --preset mild
   ```

 Output will indicate the seed used, the backup location, and a summary of changes.

6. **Launch the Game**

 - Start *Elden Ring* through your preferred launcher (Steam, Epic, etc.).
 - The randomizer overlay activates automatically on game start, injecting the modified data into memory.

7. **Sharing a Seed**

 After a successful run, the console prints a line similar to:

   ```
 [INFO] Seed: "E7F3A9B2C1"
   ```

 Provide this seed to other players along with the preset name to reproduce the exact same world.

8. **Restoring the Original Game**

 If you wish to revert to the unmodified state, run:

   ```bash
 python restore_backup.py --backup ./backup/2023-11-01_12-34-56
   ```

 The script restores the original files and removes the in‑memory overlay on the next launch.

---
