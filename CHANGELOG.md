# Changelog

Versions are X.Y.Z: Y goes up for new features, Z for bug fixes. Changes not released yet go under the next version's heading.

## 1.1.0

### Added
- Initiative in the exploration bar's Checks rolls initiative when there's an encounter on the scene, and adds the character to it first. With no encounter it still shows what initiative will use.
- Deleting an action's chat card gives the action back in the HUD: its actions or reaction, and its MAP step for an attack. Damage it did stays applied, and clearing the whole chat log gives nothing back.
- GM settings › Game settings › Target intel: **Suggest the Recall Knowledge skill**, off by default. Recall Knowledge no longer stars the skill that identifies the creature, or picks it first, unless it's on: that gave away what kind of creature it is. On, everyone sees the star.
- GM settings › Game settings › Target intel: **Hide health until a knowledge check passes**, with Always approximate or Reveal with intel. Players see no health band on a creature until the party has learned something about it.
- **Damage Queue** for the GM: a button beside Plan and History, with the count of hits waiting, opens every hit waiting on any creature in the scene, oldest first: who was hit, by whom with what, the result, the damage, and Damage, Half and Double (Block when the creature can block). Applying or dismissing a hit there takes it off that creature's flag too.

### Fixed
- Recall Knowledge used without clicking a skill failed ("no skill was specified"). It now rolls the skill shown as chosen, and a macro step saved without a skill rolls the best one.
- The Half button's icon on the incoming damage card showed only its faded half.

## 1.0.2

### Fixed
- Undo takes back the damage the undone action did: Hit Points, shield and persistent damage are restored, PF2e's damage card is marked reverted, and a hit still waiting on the flag is removed. A player's undo on a creature they don't own goes through the GM.
- Undoing the hit that dropped a character removes Dying and Unconscious without adding Wounded.
- Macros roll a Strike's damage on a hit (critical damage on a critical hit), with or without ArcHUD on.
- Running the plan rolls a Strike's damage on a hit ([#2](https://github.com/Emilithe-tech/archud-pf2e/issues/2)).

## 1.0.1

### Added
- **Incoming damage.** A hit on a creature puts a flag on its portrait, above the turn tab, with the damage and how many hits are waiting. Clicking the flag slides out a card with who hit you, the result, the damage, and Damage, Half and Double (Block when you have a shield raised). Applying slides it back in and the next hit's flag comes out. Right-click the flag to dismiss a hit; Esc or the card's top row goes back to the flag. A hit applied any other way (the attacker's card, PF2e's chat card) clears from the flag too.
- **Apply damage automatically** (GM settings › Automation › Damage). Hits are applied as they're rolled, with no flag; Shield Block and reactions are left to the table.

### Changed
- Block is on the defender's card only. The attacker's result card no longer has it.

### Fixed
- Players get Damage, Half and Double on their own hits. On a creature they don't own, the GM's window applies it.

## 1.0

First release.
