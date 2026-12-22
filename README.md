# Party Auto Join

<!-- drh:show -->
Automatically join your chosen leader's game wherever they are, whenever joining is possible. Once auto mode is enabled, Party Auto Join follows them through floors, dungeon changes and restarts, and waits for their next game when they are in Town. A movable panel keeps up to four friends and their status in view.

- **First use:** the mod starts enabled. Open a friend's portrait menu to add your first party member; the roster panel appears once a member is added. If previously hidden, press **Ctrl+Shift+P** first.
- **Add friends:** choose **Party +** in a friend's portrait menu. Use the row menu to choose a leader or remove someone.
- **Manual mode:** selecting a leader starts here. No automatic joining, welcome prompts or end-screen restrictions. Normal controls and Dungeon Manager automation work as usual.
- **Auto mode:** click **Join** beside the leader. It waits while they are in Town, then follows their floors and restarts. Switching dungeons while playing asks for confirmation unless Auto follow everywhere is on. Normal game admission rules apply. End-screen next/restart automation waits for the leader; loot collection and animation skipping still work.
- **Auto follow everywhere** (Settings > Mods, default off): follows the leader on its own, with no prompts. After a floor has loaded the other players, a leader who is not in your dungeon is followed right away, into another dungeon, a new run of the same dungeon, or Town (Town needs one second of Town presence, because a restart passes through Town briefly). Leaving forfeits unclaimed loot, so following waits until the end-screen rewards are finished. Ultimate Rampage runs are never left early.
- **Wait in current dungeon** (Settings > Mods, default off): stay in your current dungeon while your leader is away. In a live dungeon the mod never takes you out, even if the leader goes offline, returns to Town or starts another dungeon. End-screen and Town joining work as usual. **Turn it on** to finish your run when your leader leaves early. **Leave it off** to always stay with your leader. Ignored while Auto follow everywhere is on (you always follow); no effect for the leader.
- **Retry failed joins automatically** (Settings > Mods, default off): retries a failed join by itself (5 s, then up to 60 s) instead of asking "Retry joining?".
- **Leader offline:** an offline leader is never followed. The mod does not take you out of your dungeon or end screen and does not try to join; it waits. When the leader is online again, following resumes on its own.
- **No weapon equipped:** the game does not let a hero without a weapon enter a dungeon. The mod then shows one notice instead of retrying, and follows again as soon as a weapon is equipped.
- **Pause Auto Join** returns to manual mode.
- **Replays:** while Dungeon Replay Cinema plays a replay, the mod waits, and goes on when you are back in Town.
- **Ctrl+Shift+P** pauses and hides the panel, stopping background work. Press again to show it in **manual mode**. Your roster and leader are kept.

Hold a row for half a second to drag it. Town and dungeon positions save separately. Rows show friend status, or hero health/mana when playing together. No party invitations are sent. Between stages, recent companions keep their last hero display for up to five seconds while loading; if they have not arrived by then, their row turns grey.

The game does not expose dungeon instance IDs, so a new run of the same dungeon is recognized by the leader's presence changing or by their absence from your floor.

### Compatibility

Works alongside [Auto Dungeon / Loot Manager](https://github.com/Drandoxy/DRH-Mod-Auto-Dungeon-Loot-Manager); neither mod replaces the other. While automatically following a leader, Party Auto Join pauses only the manager's automatic Next/Restart actions. Loot collection and animation skipping remain active, and the manager's saved settings are preserved. Returning to manual mode restores normal manager behavior. Use Auto Dungeon / Loot Manager 0.2.35 or later. Both mods can be enabled together; the manager is optional.
<!-- /drh:show -->

Upgrading from the previous mod ID: disable or remove the old Party Time Auto Game Joiner copy to avoid running both. Existing party preferences are copied on first launch when available.

### Screenshots

![Add a friend](docs/screenshots/add-to-party.png)

![Choose a leader](docs/screenshots/leader-menu.png)

![Town roster](docs/screenshots/town-roster.png)

![Manual Join and offline status](docs/screenshots/manual-join-status.png)

![End screen](docs/screenshots/victory.png)

## Changes since 0.1.67

- Auto follow everywhere: follows without prompts between dungeons, new runs of the same dungeon and Town. A leader move is acted on as soon as the floor has loaded the other players, plus one second.
- Recovers when the leader restarts or moves while you are still loading into their game.
- End-screen rewards (reveal, XP, chests, crates and reward dialogs) always finish before following leaves; there is no reward deadline.
- Ultimate Rampage runs are kept across floors and missing presence.
- New option: Wait in current dungeon.
- A party member with a hero in your dungeon is shown online even if the friends service lags.
- The progression hold for Auto Dungeon / Loot Manager uses a shared overlay marker instead of a cross-mod static lookup.
- No popup when the leader is already in Town; the panel shows it. "In Town" is capitalized.

## Changes since 0.1.86

- Shorter "Wait in current dungeon" description so it shows in full in the MODS tab.
- Fixed the Ultimate Records credit link.
- Finishing the last floor no longer looks like the leader leaving: the follower stays for the results instead of returning to Town.
- When the leader loads a floor more slowly, the follower waits up to 10 seconds for them to appear instead of leaving.
- With "Auto follow everywhere" on, a follower now follows its leader from one dungeon straight into another even if "Wait in current dungeon" is also on. Waiting still applies when Auto follow everywhere is off.

## Changes since 0.1.87

- Clearer description of Wait in current dungeon: what it does, and when to turn it on or leave it off.

## Changes since 0.1.88

- Fixed a crash after dungeon runs when following the leader from the results screen: the mod no longer restores its "Waiting for Leader" changes on a results screen the game has already closed.

## Changes since 0.1.89

- An offline leader is never followed: no return to Town while they are offline (also from a dungeon you started yourself) and no join attempts. Following resumes on its own when they are back online, without a prompt.
- After returning to Town, a leader in the same dungeon type as your last run (for example Proving Grounds again) is followed: Town no longer remembers the previous dungeon's map.
- With no weapon equipped, the game refuses to enter a dungeon. The mod now shows one notice saying so and waits, instead of retrying silently several times a second.
- Errors that were silently ignored (an unreadable saved party file, a failed friend lookup for the Party + button) are now written to the game log. A missing party file on first use is normal and not reported.

## Changes since 0.1.92

- Joining a leader who is still on the victory page of a finished dungeon (the server answers ERROR 105) no longer shows the "Retry joining?" popup. Nothing is shown: the mod simply tries again every 3 seconds until the leader leaves the victory page and their next game can be entered.

## Changes since 0.1.93

- After the leader leaves the results screen, the mod now waits until the leader's next game exists (their presence changes, usually within 2 seconds) before joining, checking every 0.1 seconds. Joining too early is what caused ERROR 105.
- After an ERROR 105 the join is tried again every 2 seconds (at once when the leader's presence changes) for up to 10 seconds, without any popup. Only then the "Could not join the leader's game" message appears.
- Other failed joins are retried quietly 3 times, 2 seconds apart, first. Only then the popup appears, saying how long and how many tries it could not join for, with the last error.

## Changes since 0.1.94

- A leader who goes back into the same dungeon while you are still collecting the end-screen rewards is now followed. Before, the mod could miss that move and stay on the results screen.
- Joining from Town now waits for an open window (the daily gift, Settings) to close first, so the window is not left on top of the run.
- On the results screen, each change of what the mod waits for is written to the log, to make a stuck report easy to read.
- Marked for DRH 18 to 20.

## Changes since 0.1.97

- A join that loads so slowly that the leader has already finished the dungeon, landing you on its results screen, no longer leaves the mod waiting forever: the join ends there, and the mod follows the leader to Town or into their next game once the rewards are done.

## Changes since 0.1.98

- Works on DRH 18 to 21.

## License and credits

Licensed under GPL-3.0; see [LICENSE](LICENSE).

Dialog artwork loading follows [Ultimate Records](https://github.com/THEYAKUZI/DRH-Mod-Records). Game artwork loads at runtime.
