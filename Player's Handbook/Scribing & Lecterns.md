In Enchanting Overhauled 3.0.0, **Lecterns** become active workstations for inscribing, combining, and ascending stored enchantments. With the built-in `scribe_menu` datapack enabled (default), you can place an **Enchanted Book** or **Enchanted Tome** onto a Lectern and open the **Scribe** logic mini-game!

---

## Getting Started with Lectern Scribing

1. **Place a Target Book on a Lectern:** Right-click an empty Lectern while holding an **Enchanted Book** or **Enchanted Tome**.
   * Lecterns synchronize their held book to all nearby clients and render custom **3D Enchanted Book** and **3D Enchanted Tome** models complete with enchantment glint!
2. **Open the Scribe Menu:** Right-click the Lectern again to open the **Scribe** interface (you can also reclaim the book at any time using the `Take Book` / `Take Tome` button).
3. **Insert a Catalyst & Fuel:**
   * **Source Slot (Bottom-Left):** Place any stored enchantment source (`Enchanted Page`, `Enchanted Book`, or `Enchanted Tome`).
   * **Fuel Slot (Next to Source):** Place **Lapis Lazuli** (`#enchanting_overhauled:enchanting_fuel`).
4. **Select an Enchantment & Begin:** Choose which enchantment from your Source to inscribe into the Lectern's book, then click **Scribe Enchantment** to start the puzzle.

<p align="center">
  <img src="https://i.imgur.com/701wT20.png" alt="Lectern with Enchanted Book" width="210">&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/lLVyYlW.png" alt="Lectern with Enchanted Tome" width="210"><br>
  <em><strong>Figure 1:</strong> Custom 3D Lectern rendering with enchantment glint: (a) Enchanted Book and (b) Enchanted Tome.</em>
</p>

> **Note:** Concealed curses (controlled by `curse_concealment_mode`) cannot be selected or scribed from a source item.

---

## How the Scribe Mini-Game Works

<p align="center">
  <img src="https://i.imgur.com/nwurhVE.png" alt="Scribe Menu Source and Index Selection" width="340">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/dM6re8J.png" alt="Scribe Menu Mid-Game Puzzle Grid" width="340"><br>
  <em><strong>Figure 2:</strong> The Scribe Menu interface: (a) selecting a source enchantment from an Enchanted Page with Lapis Lazuli fuel loaded, and (b) an active 22 × 11 inscription puzzle showing revealed safe runes and numbered contradiction clues.</em>
</p>

Scribing takes place on a fixed **`22 × 11` grid (`242` cells)** layered over arcane Standard Galactic Alphabet paradoxes. Hidden within the manuscript are **Contradictions** (mines) that you must carefully deduce around without triggering them.

### Controls
* **Left-Click (Hidden Cell):** Reveal the cell. Your very first click is always guaranteed a **3×3 safe zone**.
* **Right-Click (Hidden Cell):** Toggle a **Rune Seal** (flag) on a suspected Contradiction.
* **Left-Click (Revealed Number):** **Chord**—if the number of adjacent Rune Seals matches or exceeds the cell's number, automatically reveals all remaining unsealed immediate neighbor cells.
* **Win Condition:** Reveal every safe cell on the manuscript.

### Difficulty, Fuel Cost & XP Rewards
The complexity of the puzzle scales with how magically dense the Lectern's target book already is:

* **Contradictions (Mines):**

$$\text{Contradictions} = \min\!\Big(6 + (\text{Total Enchantment Levels on Target Book} \times \text{Mine Scalar}),\; 72\Big)$$

  * Default `scribe_mine_scalar = 3` (capped at `72` mines, or ~30% board density).
* **Lapis Lazuli Cost:**
  * Equal to `clamp(max(1, floor(Contradictions × scribe_fuel_cost_scalar)), 1, 64)` (default scalar `1.0`; if set to `0.0`, costs a flat `1` Lapis).
* **XP Reward on Victory:**
  * Awards `Contradictions × scribe_xp_reward_scalar` **XP points** upon successfully completing the inscription (default `1` XP point per Contradiction).

---

## Minigame Variants: `SUPERPOSITION` vs. `CLASSIC`

You can choose between two puzzle engines via `global.lectern.scribe_minigame_variant`:

### `SUPERPOSITION` (Default — Quantum Minesweeper)
Inspired by quantum constraint-solving Minesweeper, `SUPERPOSITION` does **not** lock mine positions behind the scenes. Instead, every time you click a cell, an asynchronous constraint solver evaluates up to 5,000 valid Contradiction configurations consistent with every revealed number on the board and enforces the **Quantum Savior Doctrine**:

* **Provably Safe Cell:** Always safe.
* **Provably a Contradiction:** Always triggers a failure.
* **Unavoidable Guess (No provably safe move exists anywhere on the board):** **Forgiven!** The board dynamically collapses so your forced 50/50 guess is safe.
* **Unforced / Lazy Guess (An ambiguous cell clicked while a logically deducible safe cell exists elsewhere):** **Punished!** The board collapses a Contradiction directly under your cursor.

This rewards pure logical deduction while eliminating unfair RNG 50/50 deaths!

### `CLASSIC`
Traditional Minesweeper: immediately after your first click (preserving a 3×3 safe zone), all Contradictions are placed in fixed coordinates for the rest of the game.

---

## Enchantment Stacking & Ascending to an Enchanted Tome

When you win a Scribe game, the selected enchantment is **added** to the Lectern's book:

* **Additive Levels:** If the Lectern's book already has that enchantment, the Source's level is added directly (`targetLevel + sourceLevel`), clamped to the book's maximum allowed level.
* **Overleveling Tomes:** If the target is already an **Enchanted Tome**—or is **converting into an Enchanted Tome** during this inscription—and `tomes_have_greater_enchantments` is enabled (default), the enchantment can be pushed up to **`Natural Max Level + 1`** (e.g., Level IV)!

<p align="center">
  <img src="https://i.imgur.com/qkVQmYF.png" alt="Scribe Menu Success State" width="340">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/AOU83pt.png" alt="Scribe Menu Overleveled Tome Contents" width="340"><br>
  <em><strong>Figure 3:</strong> Completing an inscription: (a) victory screen revealing all sealed arcane contradictions across the manuscript, and (b) an ascended Enchanted Tome index displaying an overleveled Level IV enchantment.</em>
</p>

### Tome Conversion Rules
An **Enchanted Book** sitting on a Lectern automatically transforms into a persistent **Enchanted Tome** when a successful inscription satisfies either conversion trigger:

| Config Setting | Default | Options & Behavior |
| :--- | :--- | :--- |
| **`tome_conversion_upgrade_condition`** *(when upgrading an existing enchantment)* | **`OVERLEVELED`** | `NONE` (always on upgrade), `CUSTOM` (reaches `custom_tome_conversion_upgrade_level`, default `3`), `MAXED` (reaches natural max), **`OVERLEVELED`** (exceeds natural max), `DISABLED` (never). |
| **`tome_conversion_append_condition`** *(when adding a new enchantment)* | **`CAP`** | **`CAP`** (reaches `max_enchantment_amount`, default `3`), `CUSTOM` (reaches `custom_tome_conversion_append_amount`, default `3`), `DISABLED` (never). |

> **Tip:** By default, scribing a 3rd distinct enchantment onto an Enchanted Book (`CAP`) or pushing an existing enchantment above Level III (`OVERLEVELED`) ascends that Enchanted Book into a permanent **Enchanted Tome**!

---

## ⚠️ Failure & Lethal Scribing ⚠️

Triggering a Contradiction immediately puts the manuscript into a failed state:

1. All Contradictions are revealed while a red countdown bar (`scribe_failure_display_time`, default **`10` seconds**) drains across the screen. You may click **`Accept your Fate`** (or close the menu) to trigger the outcome immediately.
2. Any non-persistent Source item in Slot 0 (such as an Enchanted Book or Page) is **destroyed**, and any uncharged Lapis fuel is consumed. Persistent **Enchanted Tomes** in Slot 0 are spared.
3. If **`lethal_scribing`** is enabled (default **`true`**):
   * The Lectern and the **target book resting on it are destroyed**.
   * A **Power `5.0` fiery Arcane Retribution explosion** detonates at the Lectern amidst 1,500 Soul particles!

<p align="center">
  <img src="https://i.imgur.com/NUZJGzt.png" alt="Scribe Menu Failure State" width="352"><br>
  <em><strong>Figure 4:</strong> Failed inscription screen showing revealed contradictions, the draining red countdown bar, and the <code>Accept your Fate</code> trigger.</em>
</p>

---

## Aborting & Refund Policies

Once a game begins (`Start`), you may click **Abort Scribing** to walk away safely without detonating the Lectern. What gets refunded depends on two settings:

* **Source Item (`abortion_refund_policy`, default `UNTAGGED`):**
  * **Persistent Sources (`Enchanted Tome`):** Never consumed under any policy.
  * **`UNTAGGED` (Default):** Fleeting sources (`Enchanted Page`) are consumed immediately on Start (lost if you abort), while untagged sources (`Enchanted Book`) wait until Win/Loss (refunded if you abort, destroyed if you lose).
  * **`NONE`:** All non-persistent sources are consumed on Start (no refund on abort).
  * **`FULL`:** All non-persistent sources wait until Win/Loss (full refund on abort).
* **Fuel (`refund_enchant_fuel`, default `false`):**
  * When `false`, Lapis Lazuli is spent on Start (lost on abort). When `true`, Lapis is only consumed on Win or Loss.

---

➡️ Next Page: **[Enchantment Themes & Magic Schools](enchantment-themes-&-magic-schools)**
