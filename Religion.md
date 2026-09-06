# Religion and sacrifices

[Wiki home](Home) · [Player commands](Commands) · [Get help](FAQ)

Offer ordinary items to six Greek gods for temporary blessings.

> This wiki documents Civilizations **1.0.0**. Numbers are bundled defaults; in-game menus and previews show your server’s current values.

> **A sacrifice uses the entire held stack.** With the default rules, 33 correct items guarantee acceptance; 32 can still fail. Rejection consumes the offering, starts the cooldown, and calls down lightning.

Religion is available through `/religion`, independent of civilization leadership. Choose a god in the menu or run `/religion <god>`, then hold your intended offering and use `/sacrifice [god]`. Giving the god key directly avoids relying on your current menu selection.

| God / key | Required ordinary item | Default blessing |
| --- | --- | --- |
| Zeus (`zeus`) | Gold ingot | Speed I + Jump Boost II |
| Poseidon (`poseidon`) | Cod | Water Breathing I + Dolphin's Grace I |
| Demeter (`demeter`) | Wheat | Regeneration I + Health Boost I |
| Ares (`ares`) | Iron ingot | Strength I + Resistance I |
| Athena (`athena`) | Book | Haste I + Luck I |
| Artemis (`artemis`) | Feather | Speed I + Night Vision I |

Blessings last **30 minutes** by default. The sacrifice cooldown is **4 hours per player, per god**, and persists in MySQL. Choosing a god for `/sacrifice` is a menu/command selection, not a permanent faction conversion.

A recorded sacrifice consumes the **entire held stack**, succeeds only if it is the correct item and its size **exceeds** a random roll from **1 through 32**, and starts that god's cooldown whether accepted or rejected. Rejection grants no blessing and calls down lightning. Sacrifices require Survival or Adventure mode.

For a correct item, the default chance is:

| Stack offered | Acceptance chance |
| --- | --- |
| 1 | 0% |
| 16 | 15/32 = 46.875% |
| 32 | 31/32 = 96.875% |
| 33 or more | 100% |

The wrong material is rejected regardless of amount. A cooldown or storage denial is not an accepted sacrifice; the command restores items when the result proves restoration is safe. Read the offering in the menu before using the command, since offering the wrong held stack is still a real trial.

---

**Continue reading:** [Getting started](Getting-Started) · [Player command reference](Commands) · [Player FAQ and troubleshooting](FAQ)
