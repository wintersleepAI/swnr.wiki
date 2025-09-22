Welcome to the Systems Without Number (SWN,CWN,AWN) for Foundry VTT wiki!

# Basics

## Character Creation

1. Create a new **Actor** of type **Character**
2. Set basic attributes (stats, background, class, level)
3. Add **Features** (foci, edges, class abilities) from compendiums
4. Add **Skills** and allocate skill points using the lock/unlock system
5. Equip **Weapons**, **Armor**, and **Items** as needed
6. Add **Powers** (psychic abilities, spells, arts) if applicable. See The [Powers wiki page](https://github.com/wintersleepAI/swnr/wiki/Powers---Resource-Pools) for details.

## Languages

Languages are managed per-character with a world-defined list.

- GM: System Settings → SWNR → Available Languages. Enter a comma-separated list (e.g., “Common, Elven, Dwarven”).
- Player: Actor → Biography tab → Languages.
  - Click the + button to open the add panel.
  - Choose a language from the dropdown and click Add.
  - Remove languages with the trash icon.
- Presets: GMs can use the language preset selector in settings to quickly seed the available list, then edit freely.

Notes:
- The add panel only appears if the GM has configured at least one Available Language.
- Languages are simple strings; no skill rolls or fluency levels are enforced by the system.

## Containers

You can mark items as containers and place other items inside them with capacity tracking.

- Configure a container on an Item (gear) sheet → Attributes:
  - Enable “Is Container”.
  - Set Capacity Max and toggle Open/Closed.
- On the character’s Items list:
  - A Containers section lists all container items with current/maximum capacity.
  - Click the box icon to open/close the container. Only open containers accept drops.
  - Drag items onto a container row to place them inside if capacity allows. Drag out to remove.
  - Container capacity is the sum of contained items’ encumbrance and updates automatically.
  - Changing the container’s location propagates to contained items.

Limitations:
- Nesting containers is not supported.
- Only physical items (gear, weapons, armor) can be contained. 