# 🏰 ClanCraft (v26.1)

**ClanCraft** is a comprehensive Minecraft Fabric mod that integrates chunk-based land claiming, clan management, waypoints, ranks, and nickname features directly into Xaero’s World Map.

---

## 🌟 Features

* 🏳️ **Clans & Nations**
  Create and manage clans with custom names and colors.

* 🗺️ **Visual Chunk Claiming**
  Claim and unclaim chunks directly in Xaero’s World Map. Claimed land is color-coded and labeled with your clan name.

* 🛡️ **Territory Protection**
  Protect clan land from block breaking, placing, entity damage, and unauthorized inventory access.

* ⚙️ **Flexible Claim Settings**
  Configure PvP, chest access, and protection rules per clan.

* 📍 **Waypoints System**
  Create and manage private waypoints synced with the world map.

* 🏅 **Rank System**
  Player hierarchy with ranks such as Player, King, and Admin.

* 🧑‍💻 **Admin Tools**
  Admin Duty mode for managing claims, teleporting via map clicks, adjusting limits, and nicknames.

* 🌍 **Multilanguage Support**
  Automatic language selection (English, Dutch, German, French, Spanish) on first join.

---

## ⚙️ Requirements

* Minecraft **26.1**
* Fabric Loader
* Fabric API (compatible version)
* XaeroLib **v26.1**
* Xaero’s World Map **v26.1**

---

## 📥 Installation

1. Install Fabric Loader for Minecraft 26.1
2. Download required dependencies:

   * XaeroLib: [https://mega.nz/file/Z3I2wJhD#bBEQDHCfTQuYTDCmZk4Tj6sKVIezzJ67aGjk8drNoMY](https://mega.nz/file/Z3I2wJhD#bBEQDHCfTQuYTDCmZk4Tj6sKVIezzJ67aGjk8drNoMY)
   * Xaero’s World Map: [https://modrinth.com/mod/xaeros-world-map/version/fabric-26.1.2-1.41.3](https://modrinth.com/mod/xaeros-world-map/version/fabric-26.1.2-1.41.3)
3. Place these files in your `.minecraft/mods` folder:

   * `clancraft-26.1.jar`
   * `xaerolib-fabric-26.1.jar`
   * `xaeroworldmap-fabric-26.1.jar`
   * Fabric API
4. Launch the game

---

## 📢 Discord & Support

Need another Minecraft version or help?

👉 [https://discord.gg/YCQCDJMvFZ](https://discord.gg/YCQCDJMvFZ)

---

## ⌨️ Controls

* **M** → Open Xaero World Map
* **Right Click (Map)** → Open ClanCraft menu:

  * Toggle claim mode
  * Claim / unclaim chunks
  * Create waypoints
  * Admin panel (if enabled)

---

## 💬 Commands

### 👥 Clan Commands

* `/clan create <name> <color>`
* `/clan invite <player>`
* `/clan accept`
* `/clan deny`
* `/clan leave`
* `/clan kick <player>`
* `/clan info [name]`
* `/clan list`
* `/clan delete`

### 🗺️ Claims

* `/claims`

### 📍 Waypoints

* `/waypoint add <name>`
* `/waypoint remove <name>`
* `/waypoint list`

### 🛡️ Admin Commands

* `/rank set <player> <rank>`
* `/rank get <player>`
* `/rank remove <player>`
* `/nick <player> <nickname>`
* `/nick <player> off`
