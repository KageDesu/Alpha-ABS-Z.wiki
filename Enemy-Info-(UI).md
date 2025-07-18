⚠️ Information actual for version 0.10.2 and above

# Enemy Info Guide

<img width="431" height="318" alt="2025-07-11_15-05-14" src="https://github.com/user-attachments/assets/0c07cd37-4e01-4239-992c-7a317f4bae6c" />

## 1. What is it?

**Enemy Info** is a UI feature provided by the **Alpha ABSZ** plugin for **RPG Maker MZ**. It displays information about enemies when:

<img width="318" height="156" alt="2025-07-11_15-03-53" src="https://github.com/user-attachments/assets/5e8e15c4-e775-41df-a677-5106a1d6eaad" />


* You hover over an enemy
* You attack an enemy
* You are attacked by an enemy

---

## 2. Parameters

Go to the plugin parameters section:
**`Enemies settings/UI Elements/`**

<img width="574" height="445" alt="2025-07-18_15-18-21" src="https://github.com/user-attachments/assets/33e39c1c-125c-4207-8c8a-f282de5b589a" />


All relevant parameters are described there.

To disable the enemy info display entirely, set:
**`Show Enemy Info?` → `false`**

**Note:**
You can set the priority of enemy info display for different actions:

* Hover
* Attack
* Attacked by enemy

---

## 3. Styles

You can create your **own styles** for enemy info.

### Steps:

1. Go to the folder:
   **`data/AABSZ/enemy_info_styles/`**
2. Copy the `default.json` file and rename it (e.g., `MyStyle.json`)
3. Edit the copied file to customize the style.

To change the **default style** for all enemies, replace or modify `default.json`.

To assign a **custom style** to a specific enemy:

* Use the ABS parameter:
  **`UIInfoStyle:NAME`**

Add it in the **Database** or as a **comment** for the enemy event in the **map editor**.

**Example:**

```plaintext
UIInfoStyle:MyStyle
```
<img width="261" height="201" alt="2025-07-18_15-22-23" src="https://github.com/user-attachments/assets/468db12f-3891-424d-95e1-2c8956c526ab" />

<img width="418" height="248" alt="2025-07-18_15-22-42" src="https://github.com/user-attachments/assets/ef474e65-ce8e-421f-86ab-8daf1906211f" />


---

## 4. Script Calls

### Enable/Disable Enemy Info UI

```js
AAUIEnemyInfoManager.setActiveState(true or false)
```

Use this to toggle visibility of the enemy info UI (e.g., for cutscenes).

---

### Pin Enemy Info to a Specific Enemy

```js
AAUIEnemyInfoManager.setEnemyForInfo(eventId or 0)
```

* Set a specific event ID to **pin** enemy info.
* Pass `0` to **clear** the pinned enemy info.

**Example:**

```js
AAUIEnemyInfoManager.setEnemyForInfo(1)
```

Pins the enemy info to the event with ID **1**.

<img width="477" height="182" alt="2025-07-18_15-27-02" src="https://github.com/user-attachments/assets/70164a6d-3299-4c18-b628-6273b68ace9d" />


**Note:**
Before leaving the map with pinned enemy info, always call:

```js
AAUIEnemyInfoManager.setEnemyForInfo(0)
```

This prevents issues on the next map.

---

## 5. Examples

* Check out the example style in:
  **`data/AABSZ/enemy_info_styles/`**

* Explore the `EnemyInfo&BossGauge` map in the **Alpha ABSZ demo project** to see the enemy info system in action.

---
