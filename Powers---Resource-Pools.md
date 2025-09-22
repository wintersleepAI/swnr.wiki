# Using Resource Pools

The system automatically creates resource pools based on your character's features:

- **Effort Pools** - Psychic, High Mage, Necromancer etc.
- **Spell Slots** - By level (Lv1, Lv2, Lv3, etc.)  
- **Custom Pools** - Any homebrew resource system

Pools appear in the **Powers** tab with:
- Current/maximum values with visual bars
- Automatic refresh on rest/scene changes
- Manual release buttons for committed resources
- Tracking of which powers consumed resources

## Creating Custom Pools and Powers

The SWNR system provides a flexible resource pool system that works across all Kevin Crawford games (SWN, WWN, CWN, AWN). This section explains how to create custom resource pools and powers that consume them.

### Custom Resource Pools

Resource pools are granted by **Features** (foci, edges, class abilities, etc.) and consumed by **Powers** (psychic abilities, spells, arts, etc.). Each pool has a unique identifier combining a resource name and optional sub-resource.

#### Creating Pool-Granting Features

1. **Create a Feature Item** in your world
2. **Configure Pool Details** in the feature's data:
   - **Resource Type**: Main category (e.g., "Effort", "Slots", "Points", "Mana")
   - **Sub Resource**: Subcategory (e.g., "Psychic", "Lv3", "Fire", leave blank for generic)
   - **Cadence**: When it refreshes ("commit", "scene", "day")
   - **Formula**: How much the pool grants (supports dynamic calculations)
   - **Condition**: When the pool is granted (optional, leave blank for always)

#### Pool Examples

**Basic Psychic Effort Pool:**
```
Resource Type: Effort
Sub Resource: Psychic
Cadence: scene
Formula: 1 + @skills.psychic.highest + Math.max(@stats.wis.mod, @stats.con.mod)
Condition: (leave blank)
```

**Spell Slots by Level:**
```
Resource Type: Slots  
Sub Resource: Lv1
Cadence: day
Formula: @stats.int.mod
Condition: (leave blank)
```

**Conditional High-Level Spell Slot:**
```
Resource Type: Slots
Sub Resource: Lv3
Cadence: day  
Formula: Math.max(0, @stats.int.mod - 2)
Condition: @level >= 5
```

**Custom Mana Pool:**
```
Resource Type: Mana
Sub Resource: (leave blank)
Cadence: scene
Formula: @level * 2 + @stats.cha.mod
Condition: (leave blank)
```

#### Formula Variables

Your formulas can reference:
- **Stats**: `@stats.str.mod`, `@stats.dex.mod`, `@stats.con.mod`, `@stats.int.mod`, `@stats.wis.mod`, `@stats.cha.mod`
- **Level**: `@level` or `@lvl` 
- **Skills**: `@skills.skillname.rank`, `@skills.skillname.highest`
- **Math**: `Math.max()`, `Math.min()`, `Math.floor()`, `Math.ceil()`

### Custom Powers

Powers consume resources from pools when activated. The system supports flexible consumption patterns including timing control.

#### Creating Resource-Consuming Powers

1. **Create a Power Item** in your world
2. **Set Basic Power Info**:
   - **Type**: "psychic", "art", "spell", "adept", or "mutation"  
   - **Level**: Power level (0-9)
   - **Source**: Discipline or school name
3. **Configure Resource Consumption**:
   - **Resource Type**: Must match a pool's resource type exactly
   - **Sub Resource**: Must match a pool's sub-resource exactly (or leave blank)
   - **Cost**: How much to consume
   - **Timing**: When to consume ("preparation", "manual", "immediate")

#### Power Consumption Examples

**Basic Psychic Power:**
```
Resource Type: Effort
Sub Resource: Psychic
Cost: 1
Timing: manual (shows buttons in chat)
```

**Spell Consuming Slot on Prep:**
```
Resource Type: Slots
Sub Resource: Lv2  
Cost: 1
Timing: preparation (consumed when prepared)
```

**Prepared Spell that Consumes on Cast:**
```
Resource Type: Slots
Sub Resource: Lv1
Cost: 1
Timing: manual (shows buttons in chat)
Prepared: Yes (must be prepared before use)
```

**Immediate Consumption Power:**
```
Resource Type: Mana
Sub Resource: (leave blank)
Cost: 3
Timing: immediate (consumed when sent to chat)
```

#### Charging Items (Consumable Items)

Powers can spend charges from items (ammo, batteries, potions) on use.

- Configure in Power → Attributes → Resource Consumption:
  - Type: Consumable Item
  - Cost: Number of charges to spend
  - Item: Pick an owned item that has `Uses` configured
  - Timing: Preparation, Manual, or Immediate

Behavior and tips:
- If an Item is selected, that specific item is charged the specified amount.
- If no Item is selected, a dialog appears at use-time listing all readied consumables. You can pick multiple items and exact amounts to spend; all selected items are deducted accordingly.
- “Manual” timing shows a Spend Resources button on the chat card; “Immediate” spends on send; “Preparation” spends when preparing the power.
- Item depletion respects the item’s Uses settings (max/value) and empty handling (`keepEmpty` and `emptyQuantity`).

Example:
```
Type: Consumable Item
Cost: 1
Item: (leave blank to choose at runtime)
Timing: manual
```

#### Internal Uses (Per‑Power Counters)

Use this when a power has its own limited uses independent of pools.

- Configure in Power → Attributes → Resource Consumption:
  - Type: Uses
  - Uses: Set current `value` and `max`
  - Cadence: Optional auto-refresh on Scene or Day
  - Timing: Preparation, Manual, or Immediate

Behavior and tips:
- Each activation consumes 1 internal use. The UI shows the current `value/max` beside the power.
- If Cadence is set, internal uses refresh to max on rest/scene per cadence.
- “Manual” timing shows a Spend Resources button; “Immediate” deducts on send; “Preparation” deducts on prepare.
- You can reset a power’s uses to max from the powers list when below max.

#### Consumption Types (Summary)

- Pool Resource: Spend from any pool you grant (Effort, Slots, Points, etc.). Supports commit/scene/day cadences and commitments.
- System Strain: Applies strain directly to the actor.
- Consumable Item: Spends charges from items; supports multi-item selection if no item is preset.
- Uses: Internal per-power counter that can auto-refresh by cadence.

#### Consumption Timing Options

- **"preparation"**: Resource consumed when power is prepared (no chat buttons shown)
- **"manual"**: Resource consumed via chat card buttons (original behavior)  
- **"immediate"**: Resource consumed immediately when power is sent to chat

### Pool Management

Once created, pools appear in the **Powers tab** of character sheets with:
- **Current/Max values** with visual bars
- **Commitment tracking** showing which powers consumed resources  
- **Manual release buttons** for all commitments regardless of cadence
- **Automatic refresh** during rest/scene transitions based on cadence

#### Pool Key Format

Pools are internally identified as `"ResourceType:SubResource"`:
- `"Effort:Psychic"` - Psychic effort pool
- `"Slots:Lv3"` - 3rd level spell slots  
- `"Mana:"` - Generic mana pool (note the colon)
- `"Points:Gunnery"` - Gunnery skill points

### Advanced Features

#### Multiple Consumption Types
Powers can have multiple consumption requirements (e.g., effort + system strain).

#### Batch Pool Updates  
The system efficiently batches all pool changes in single database operations for performance.

#### Cross-Game Compatibility
The pool system works identically across SWN, WWN, CWN, and AWN - just adjust the resource names and formulas for each game's needs.
