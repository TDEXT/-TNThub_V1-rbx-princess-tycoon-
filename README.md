# ⚡ TNT Hub 🔥

A fast, modular **Luau** hub built around a sleek **Rayfield** interface (`440x290`) designed for aggressive target control, live chat automation, mid-air & world-space shape rendering, custom 3D text drawing, and dynamic admin management.

---

## 🔥 Core Capabilities Inside the Map

* **💀 Target & Mass Elimination:**
  * **Black Hole Kill:** Pulls targets into lethal black hole logic for rapid elimination.
  * **Spam Kill & Kill All:** Continuously pressure a selected player or hit targets across the map via UI or chat commands.
* **🛡️ Proximity Aura Control:**
  * Activate close-range **Aura** pressure around targets and disable it anytime with `;unaura` or `;stopaura`.
* **🌌 Mid-Air & World Shape Rendering:**
  * Spawns geometric formations directly in space, including **Mid-Air Star**, **Mid-Air Square**, **Circle**, **Heart**, **Tower**, **Wall**, **Dome**, and **Cross**.
* **🔤 3D Text & Glyph Drawer:**
  * Renders custom text (`;h1 [text]` or UI input) at configured coordinates with adjustable letter scale (`10–60` studs).
* **👑 Admin System & Visual Highlights:**
  * Assign or revoke admin permissions, toggle **Admin All**, and highlight active admins clearly with **AdminHighlight**.
* **🧹 Instant Cleanup:**
  * Wipe active black holes and auras cleanly in one click whenever you want a reset.

---

## 📖 How to Use (Step-by-Step Guide)

### 1. Launch & Load the Script
1. Join your target Roblox experience with a compatible Luau executor.
2. Copy the script code from `TNT_Hub.lua` (or run it directly from your executor script editor).
3. Execute the script and wait for the **Rayfield** window (`440x290`) to load on screen.

### 2. Navigate the Tabs
* **Players:** Select a target player from the list and apply direct player actions or spam kill toggles.
* **Tools:** Access combat/effect tools, proximity aura toggles, and mid-air / world shape generators (`star`, `square`, `circle`, `heart`, `tower`, `wall`, `dome`, `cross`).
* **Control:** Manage 3D text rendering (`;h1 [text]` / text input + letter scale slider from `10` to `60` studs), admin assignments, **Admin All**, visual highlights, and instant effect cleanup.
* **Commands:** Reference available chat commands and quick triggers.
* **Info:** View credits for **TNT**, developer **TNTDEX**, and TikTok **mr.robot391**, and use the one-click clipboard copy buttons.

### 3. Run Actions via Chat Commands
Type commands directly into Roblox chat (works with both **TextChatService** and **Legacy Chat**):
* **Single or All Elimination:** Type `;kill [playername]` to target a specific user, or `;kill all` to target everyone.
* **Continuous Pressure:** Type `;spamkill [playername]` to keep applying kill logic on a target, and `;unspamkill [playername]` to stop it.
* **Aura Control:** Type `;aura` to turn on proximity aura, and `;unaura` or `;stopaura` to turn it off.
* **3D Text & Shapes:** Type `;h1 [your text]` to draw custom letters in the world, or use the shape triggers to spawn mid-air stars/squares and other formations.

### 4. Manage Admins & Clean Up Effects
* **Assign / Revoke Admin:** Pick a player in the control section to grant or remove admin access, with **AdminHighlight** marking active admins visually.
* **Admin All:** Toggle **Admin All** when you want all players included in admin control.
* **Cleanup:** Use the cleanup action whenever you want to clear active black holes and auras for a clean slate.

---

## 💬 Chat Commands Reference

| Command | Action |
| :--- | :--- |
| `;kill [name/all]` | Eliminates a matching player or targets everyone |
| `;spamkill [name]` | Starts continuous spam kill on a target |
| `;unspamkill [name]` | Stops spam kill on a target |
| `;aura` | Activates proximity aura |
| `;unaura` / `;stopaura` | Deactivates proximity aura |
| `;h1 [text]` | Draws custom 3D text in the world |
| Shape commands | Triggers mid-air & world shapes (`star`, `square`, `circle`, `heart`, `tower`, `wall`, `dome`, `cross`) |

---

## 🛠️ Credits & Contact

* **Team:** TNT
* **Developer:** **TNTDEX**
* **TikTok:** **mr.robot391** (includes one-click clipboard copy in the **Info** tab)
