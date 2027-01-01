# Public changelog

Only content marked Public is listed. Entries describe released versions unless marked Upcoming; encounter improvements do not imply a verified live clear.

## 4.1.1.17 - 2027-01-01 - Nearby attackers and combat approach

- **Fixed automatic targeting of nearby attackers.** Enemies attacking you or your party within 25 yalms take priority among ordinary eligible targets, even when a farther enemy is already selected. All Eligible and Engaged also prefer the nearest eligible enemy when there are no nearby attackers.
- **Fixed a stalled approach to distant enemies in bundled BossMod Reborn.** Presets that stay within attack range now give the local pathfinder a goal toward the selected enemy when its attack range lies outside the current navigation grid.

## 4.1.1.16 - 2027-01-01 - Combat approach and retaliation

- **Tank and melee presets approach to 2.3 yalms from the target's hitbox.** Warrior can use Tomahawk during combat while closing in. Dragoon can use Piercing Talon, Reaper can use Harpe, Samurai can use Enpi, and Viper can use Writhing Snap. Monk can use Thunderclap to close the gap.
- **Ranged and healer presets approach to 24 yalms from the target's hitbox.** FrenRider's automatic healer selection uses the updated ranged preset. **FRENRIDER - HEALER** is also available for manual selection.
- **Automatic targeting prefers the closest eligible enemy attacking you** when you have no selected or forced target and the encounter has no higher-priority target.

## 4.1.1.15 - 2027-01-01 - WigglyQuest combat compatibility

Version 7.5.38 or later of WigglyQuest is required for this integration.

- **Restored WigglyQuest combat with GMC's bundled BossMod Reborn.** In WigglyQuest, choose **Boss Mod** as the combat module. WigglyQuest can activate its combat preset and restore the previous preset when it finishes.

## 4.1.1.14 - 2027-01-01 - FrenRider per-character aggro

- **Added support for FrenRider per-character aggro settings.** In FrenRider 4.4.0.6 or later, use the **Combat** tab or **GMC aggro** in `/fr mini` to choose a mode for inside and outside duties. Each setting can follow GMC's preference for that location.

## 4.1.1.13 - 2027-01-01 - Testing build

- **Testing only.** This build uses the same plugin dependencies as Stable 4.1.1.11.

## 4.1.1.12 - 2026-12-31 - Testing build

- **Testing only.** This build is available through Dalamud's Testing channel.

## 4.1.1.11 - 2026-12-31 - Aggro settings by duty

- **Added separate aggro settings for inside and outside duties.** Open `/gmc` and select **Duty Settings** to find both dropdowns and descriptions of all six modes. GMC defaults to **Auto** outside duties and **Engaged** inside.
- **Fixed Engaged retaliation.** GMC fights back when an enemy attacks you or a party member, and can keep fighting an enemy your party is already engaged with during a duty.
- **Fixed recovery of missing bundled presets.** GMC restores missing presets such as `FRENRIDER - RANGED` while its runtime is active.
- **Brought the Fren Rider automatic targeting startup fix to Stable.** GMC exposes the targeting setting that Fren Rider reads before enabling automatic targeting.

## 4.1.1.10 - 2026-12-30 - Fren Rider automatic targeting (Testing)

- **Fixed automatic targeting startup with Fren Rider.** GMC's bundled BossMod exposes the targeting setting that Fren Rider reads before enabling automatic targeting. With Fren Rider set to use automatic targeting, the follower can pick up an enemy already fighting the party without a manual target selection.

## 4.1.1.9 - 2026-12-30 - Combat updates while minimized

- **Fixed missed dodges and stale movement while minimized.** GMC's bundled BossMod now checks mechanics and updates movement on game ticks, including when the game window is minimized.

## 4.1.1.8 - 2026-12-30 - Bundled cooldown plan replacement

- **GMC now replaces its bundled cooldown plans on every load and suite restore.** An update or a reload of the same version restores the shipped plans, including Praetorium plans from earlier God Mod builds. To keep a customized plan, make a copy with a new plan ID.

## 4.1.1.7 - 2026-12-30 - Praetorium cooldown plan migration

- **Fixed bundled cooldown plans failing to install after older God Mod builds saved Praetorium plans.** GMC recognizes those plans under the new encounter entries and preserves their edits and selections.

## 4.1.1.6 - 2026-12-30 - Crucible compatibility

- **Fixed Crucible of the Unbroken encounter startup across all five boards.** GMC loads cooldown plans and encounter mechanics with either bundled Boss Mod Reborn or God Mod.
- **Fixed Younger Tablitaur's Tonze Slash warning.** The warning uses the Elder Tablitaur as its source once that enemy is present.

## 4.1.1.5 - 2026-12-30 - Suzaku radar and healer settings

- **Fixed a crash when a boss appeared or unloaded while using GMC with God Mod.** Suzaku's Wing and a Prayer warning supports both versions of the encounter API. GMC skips the warning if an older pack cannot provide it on the active API.
- **Restored GMC healer settings on compatible God Mod builds.** Open `/gmc` and select **Healers** if your God Mod build has no healer settings panel.

## 4.1.1.4 - 2026-12-29 - Engaged targeting and WigglyQuest combat

- **Fixed Engaged targeting startup on the bundled backend.** GMC can apply its targeting rules when a mob resets, including dropping the target and stopping pursuit.
- **Fixed WigglyQuest combat with automovement off.** GMC runs the active WigglyQuest combat preset so it can fight enemies that aggro during a quest while WigglyQuest controls movement.

## 4.1.1.3 - 2026-12-29 - Engaged targeting and caster stack positioning

- **Fixed pursuit of resetting enemies in Engaged mode.** GMC drops a previously engaged enemy when it loses aggro and breaks off or becomes invulnerable, even while your character is still in combat.
- **Fixed passive target pursuit in Engaged mode.** With automatic targeting active and your character out of combat, GMC ignores a selected passive enemy for movement and clears the selection after two seconds. This helps prevent passive targets from pulling you away from WigglyQuest routes.
- **Added opt-in healer bubble positioning for caster stacks.** In **Automovement**, enable **Prefer healer bubbles for caster stacks** to favor safe stack positions inside Sacred Soil or Asylum, with melee range preferred when both are possible. Use **Automatic movement → Caster stack positioning** to override the setting for a preset.

## 4.1.1.2 - 2026-12-29 - Passive targets in Engaged mode (Testing)

- **Fixed passive target pursuit in Engaged mode.** When automatic targeting is active and you’re out of combat, GMC stops chasing a selected passive enemy and clears the target after two seconds. This is intended to prevent GMC from pulling you off WigglyQuest routes. Aggro and targets required by an encounter or preset still take priority.

## 4.1.1.1 - 2026-12-29 - Caster stack positioning (Testing)

- **Added an opt-in caster stack positioning preference.** In the bundled backend's **Automovement** window, enable **Prefer healer bubbles for caster stacks**. When a caster is targeted by a group stack, GMC prefers a safe spot inside Sacred Soil or Asylum and in melee range, then inside a bubble, then melee range.
- **Added a preset override.** Use **Automatic movement → Caster stack positioning** to inherit the global setting, enable it, or disable it for that preset. The global setting starts off.

## 4.1.1.0 - 2026-12-27 - Deep Ducking combat diagnostics

- **Added support for Deep Ducking combat diagnostics.** The bundled combat backend records facing decisions and auto-attacks when you enable diagnostics in Deep Ducking 2.3.1.0 or later. The trace is off by default.

## 4.1.0.3 - 2026-12-27 - GMC mini window

- **Added the compact GMC mini window.** Open it with `/gmc mini` when using the bundled combat backend. It provides encounter variant selection, AI and movement controls, preset actions, cooldown plans, and quick access to follow and targeting settings.

## 4.1.0.2 - 2026-12-27 - Combat startup and rotation recovery

- **Fixed Deep Ducking combat startup.** GMC exposes its bundled Boss Mod Reborn correctly to compatible Deep Ducking builds.
- **Fixed missing rotations.** GMC restores its rotation registrations when they go missing, so preset preparation can recover without enabling FrenRider.

## 4.1.0.1 - 2026-12-26 - Unified AI controls

- **Added unified AI controls.** Use `/bmrai ui` to start or stop automovement, pause movement, toggle actions and choose a preset in one window.
- **Added follow and targeting controls to the same window.** Choose a party slot, adjust follow behavior and distances, switch between full and positional-only movement, or open the preset editor.
- **Added encounter and cooldown plan controls.** See the current encounter, select or suspend its supported cooldown plan, and open the GMC encounter browser.

## 4.1.0.0 - 2026-12-26 - Encounter browser layout

- **Updated the encounter browser.** The global variant choice, Apply variants and combat status sit together. Narrow windows show preferred and actual providers on each encounter card.
- **Grouped pack and module actions.** Open Manage module pack to choose a DLL or paste a download link. Maintenance holds reload and debug actions. On narrow windows, both are under Pack and maintenance. Virtual plans, custom rotations and duty settings open from the encounter browser.


## 4.0.0.0 - 2026-12-26 - Bundled combat backend

- **Updated combat setup.** Install or update God Mod Companion from the [Aethertek repository](https://aethertek.io/x.json). GMC starts its bundled Boss Mod Reborn 7.5.8.37 and imports compatible settings, presets and plans from your previous installation. GMC disables the old backend automatically.
- **Kept existing integrations working.** We had to do something a little silly. GMC introduces its bundled combat engine as Boss Mod Reborn so MOGTOME, WigglyQuest and DAD can find it. Select **Boss Mod Reborn** in WigglyQuest.
- **God Mod is coming soon.** God Mod takes priority when enabled. We’ll retire the BMR skinwalker once God Mod is out and the integrations are ready.

## 3.5.0.10 - 2026-12-26 - Testing with MOGTOME compatibility

- **MOGTOME 4.3.0.6 can find the Boss Mod Reborn runtime bundled with GMC.** Its combat startup checks now resolve the running backend and its presets. Update God Mod Companion through Dalamud testing to use it with your existing MOGTOME, DAD 2.1.0.41, and WigglyQuest installations.

## 3.5.0.9 - 2026-12-26 - Testing with WigglyQuest compatibility

- **WigglyQuest can find GMC’s bundled Boss Mod Reborn.** Select **Boss Mod Reborn** in WigglyQuest. GMC supplies the combat backend and recognizes the same preset IPC and AI commands as the pinned Reborn build. Install or update GMC through Dalamud testing.
- **GMC reports backend startup and attachment errors.** The status shows the actual backend and version when attached. The Boss Mod Reborn discovery entry is removed when GMC releases the bundled backend for God Mod.

## 3.5.0.8 - 2026-12-26 - Testing with the bundled combat backend

- **Install God Mod Companion to get the combat backend.** The testing update bundles the pinned BossMod Reborn 7.5.8.37 build. GMC disables official BossMod Reborn and the separate God Mod Companion Backend when it finds them loaded. Existing GMC backend settings, presets, and plans carry over. On first use, GMC imports compatible settings and plans from official BossMod Reborn.
- **Try the update through Dalamud testing.** Enable plugin testing in Dalamud and select **Receive plugin testing versions** for God Mod Companion.
- **God Mod takes priority when enabled.** Switching providers during a session requires a God Mod build that supports the GMC handoff. Older integration builds may still report BossMod missing until they’re updated for the bundled backend.

## 3.5.0.7 - 2026-12-26 - Testing: pinned combat backend

- **Replaced the upstream BossMod Reborn backend.** GMC now uses its own build of BossMod Reborn 7.5.8.37. The backend imports your existing settings, presets and plans on first run.
- **To test the cutover**, enable plugin testing in Dalamud and select the GMC testing version. Disable official BossMod Reborn in every Dalamud profile and wait for it to unload. Install and enable **God Mod Companion Backend** from the GMC repository. Players using God Mod should keep it as their only active combat backend.
- **Combined Aethertek repository users** need to add the [direct GMC repository](https://raw.githubusercontent.com/McVaxius/BMRVariantLoader-Public/main/repo.json) in Dalamud to install the backend. The combined feed carries the GMC testing update.

## 3.5.0.6 - 2026-12-25 - Crewcible movement

- **Fixed automatic movement stopping at the start of Crewcible combat with BossMod Reborn.** When BossMod Reborn owns movement, it now keeps applying the encounter's movement plan after the opening attack.

## 3.5.0.5 - 2026-12-24 - One radar for duty warnings

- **Fixed duplicate radar windows.** God Mod Companion shows its duty warnings in the host plugin's built-in radar. Trash and boss warnings can appear together during an encounter. The host radar setting controls the display.

## 3.5.0.4 - 2026-12-23 - Duty targeting

- **Fixed Engaged targeting with BossMod Reborn.** In duties such as Brayflox’s Longstop, automatic targeting can assist a fighting party member or Duty Support NPC when their enemy is already in combat and has yet to select a target.
- **Fixed final-wave targeting in History Repeating.** The rotation picks up the Charmed Captain when he’s the remaining attackable thrall, even if the Siren is still selected.

## 3.5.0.3 - 2026-12-22 - Beastmaster preparation

- **Fixed familiar preparation with current BossMod Reborn.** Outside the Crucible, GMC now reads your active Beastmaster preset or encounter plan and respects the Use actions setting.

## 3.5.0.2 - 2026-12-22 - Slidecasting timing

- **Updated Prefer slidecasting.** When GMC already needs to move, it now waits until both cast timers show 0.35 seconds or less, or the spell lands. Urgent dodges still take priority. This change is intended to reduce interruptions on spells such as Ruin.

## 3.5.0.1 - 2026-12-21 - Training dummies

- **Added Ignore training dummies.** Automatic targeting and attacks skip striking dummies by default, even when you select one yourself. Turn the setting off for rotation practice.
- **Fixed loading the interface in languages other than English.** The movement setting for interactions now has a translated label and tooltip in every supported language.

## 3.5.0.0 - 2026-12-21 - Combat during status afflictions

- **Fixed stalled rotations during Pacification, Silence, and Amnesia on BossMod Reborn.** When the game rejects an automated skill because of an affliction, the rotation can use other available skills already in its queue.

## 3.4.0.2 - 2026-12-21 - Shared healer settings and slidecasting

- **Added Healers to the GMC toolbar with BossMod Reborn.** Set shared and job-specific healing percentages using RotationSolver Reborn defaults. The supplied healer presets inherit those values. Custom presets can override individual percentages.
- **Updated automatic Dhog Sage, White Mage, and Astrologian damage** with BossMod Reborn. Their presets use RotationSolver Reborn priorities for area damage, damage-over-time spells, and movement.
- **Fixed Prefer slidecasting** so navigation can start when an active spell is confirmed while the cast bar is still running. The option also leaves room for movement before another cast starts.

## 3.4.0.1 - 2026-12-20 - Scholar damage priorities

- **Updated automatic Dhog Scholar damage** to follow RotationSolver Reborn's spell priorities. At level 80, Scholar refreshes worthwhile Biolysis, uses Art of War against two or more nearby enemies, and uses Broil III against a single target when it can cast. Ruin II covers movement.

## 3.4.0.0 - 2026-12-18 - Interaction movement protection

- **Added “Don’t move while interactions are active.”** This setting is on by default. BossMod Reborn pauses automatic movement during game interactions and resumes when they end. Change the setting in GMC’s combat controls.

## 3.3.1.39 - 2026-12-17 - The Beast Within targeting

- **Fixed targeting in The Beast Within on BossMod Reborn.** During the fight, the module switches from a protected enemy to a nearby Tonberry Creeper it can damage.

## 3.3.1.38 - 2026-12-17 - WigglyQuest solo duties

- **Added the WigglyQuest autorotation preset** for solo duties. It includes rotations for all 21 combat jobs and uses WigglyQuest’s per-duty settings when it supplies them.

## 3.3.1.37 - 2026-12-17 - Healer thresholds

- **Updated Dhog White Mage, Scholar, Astrologian and Sage** with RotationSolver Reborn's default single-target and party healing thresholds, including separate spell, ability and regeneration thresholds.
- **Added preset controls** for the healing thresholds, the co-healer spell policy and job-specific limits. Scholar leaves more minor damage to Eos.

## 3.3.1.36 - 2026-12-14 - Targeting and slidecasting

- **Fixed** automatic targeting after upgrading to BossMod Reborn 7.5.8.16. GMC carries forward previously enabled actions and automatic targeting when the new settings have yet to be saved.
- **Added** **Prefer slidecasting**, off by default. It limits new casts when there is too little time before the next dodge.

## 3.3.1.35 - 2026-12-13 - BossMod Reborn preset recovery

- **Fixed active preset recovery after a GMC reload on the BossMod Reborn planner.** GMC reconnects the selected preset to the newly loaded rotation modules so it can resume attacking.

## 3.3.1.34 - 2026-12-13 - Escape from Castrum Centri

- **Fixed the approach to the final Magitek Field Generator on BossMod Reborn.** GMC routes around the raised corner where characters could get stuck before reaching the generator.

## 3.3.1.33 - 2026-12-13 - Escape from Castrum Centri

- **Fixed targeting in Escape from Castrum Centri on BossMod Reborn.** The rotation picks up the remaining hostile in the hostage room and attacks the current Magitek Field Generator before its Vanguard. GMC uses the duty's existing objective order.

## 3.3.1.32 - 2026-12-13 - Force Reload

- **Fixed Force Reload during combat.** GMC can now reload the active zone module mid-pull.

## 3.3.1.31 - 2026-12-13 - Duty Enemy Engagement

- **Fixed Duty Enemy Engagement on BossMod Reborn 7.5.8.16.** GMC supplies a target before the active preset's rotations run.

## 3.3.1.30 - 2026-12-13 - BossMod Reborn compatibility

- **Fixed loading on stable BossMod Reborn.** The regular Aethertek update works with BossMod Reborn 7.5.8.15 and keeps rotation and cooldown plan support for the 7.5.8.16 planner.

## 3.3.1.29 - 2026-12-13 - BossModReborn rotations

- **Restored job rotations on BossModReborn.** GMC provides the rotations, reinstates the VBM presets, and loads its bundled cooldown plans through BMR's new planner.
- **BossModReborn setup.** Install BMR 7.5.8.16 and update FrenRider to 4.1.0.42 if you use it to select presets. BMR 7.5.8.16 is currently available through Dalamud's plugin testing channel.

## 3.3.1.28 - 2026-12-12 - History Repeating targeting

- **Fixed targeting in History Repeating.** The combat rotation gets a target when one of the Siren's eligible charmed enemies remains alive between waves.

## 3.3.1.27 - 2026-12-12 - Dalamud 15.0.4.3

- **Rebuilt for Dalamud 15.0.4.3.**

## 3.3.1.26 - 2026-12-10 - Force Reload and preset recovery

- **Added Force Reload.** The red button reloads the selected module pack during combat. Reloading can reset active encounter tracking.
- **Fixed bundled preset recovery.** GMC reconnects the saved AI preset if it was cleared during an update and the native AI is still active.

## 3.3.1.25 - 2026-12-10 - Sastasha combat targeting

- **Updated Sastasha targeting on BossModReborn.** The Current module prioritizes Shade Seekers and keeps Giant Clams in combat target selection through their closed-shell phase.

## 3.3.1.24 - 2026-12-10 - Rotation and plan restoration

- **Fixed missing rotations and cooldown plans.** GMC can restore its bundled suite on BossModReborn or GodMod when FrenRider applies a preset.

## 3.3.1.23 - 2026-12-10 - Sastasha Speedrun

- **Updated Sastasha targeting on BossModReborn.** GMC skips Giant Clams. Shade Seekers are eligible only while both you and the Seeker are inside Chopper's arena.
- **Added the Sastasha Speedrun module option.** Select Speedrun in GMC's Sastasha module dropdown to also bypass the last Reaver pack before Denn the Orcatoothed.

## 3.3.1.22 - 2026-12-09 - Sastasha clam targeting

- **Fixed Giant Clam targeting in Sastasha.** BossModReborn prioritizes an open clam in the current fight and attacks nearby Shade Seekers while the shell is closed.

## 3.3.1.21 - 2026-12-09 - Beastmaster familiar cycling

- **Added Beastmaster familiar cycling.** On BossModReborn, Beastmaster spends offensive Tempered Release first, then uses Parting Blow when another Battlehorn is ready.
- **Added single-target Final Sting.** Wespe uses Final Sting when it is ready, only one enemy is in the blast area, and another Battlehorn is ready.

## 3.3.1.20 - 2026-12-06 - Beastmaster horn fallback

- **Fixed Battlehorn availability.** Beastmaster can summon from an assigned, usable horn before the familiar notebook and other party members’ familiars are visible.

## 3.3.1.19 - 2026-12-06 - Beastmaster cast movement and familiar choice

- **Fixed Battlehorn movement.** Beastmaster pauses automatic movement on BossModReborn long enough to cast when the current position is safe.
- **Updated familiar selection in parties.** Beastmasters get first choice by alphabetical order, prefer familiars that are still unused, and summon a duplicate when needed.

## 3.3.1.18 - 2026-12-06 - Beastmaster summons

- **Fixed Beastmaster summons in combat.** On BossModReborn, Beastmaster uses an assigned Battlehorn when its familiar is absent, even if combat starts during notebook setup. The existing Hold strategy withholds summons.

## 3.3.1.17 - 2026-12-06 - Bundled presets

- **Fixed bundled preset updates.** GMC replaces same-name saved copies of its six bundled presets with read-only defaults, including the melee preset used by Beastmaster.

## 3.3.1.16 - 2026-12-06 - Phantom Gaius melee movement

- **Fixed melee movement during Phantom Gaius.** In the Praetorium, tanks and melee DPS move into range of a targetable clone during Gaius's adds phase.

## 3.3.1.15 - 2026-12-05 - BossModReborn targeting

- **Fixed duty enemy engagement on BossModReborn.** GMC can engage eligible enemies again on BossModReborn 7.5.8.15.
- **Fixed Giant Clam targeting in Sastasha on BossModReborn.** GMC skips closed clams and prioritizes nearby Shade Seekers until the shell opens.

## 3.3.1.14 - 2026-12-05 - BossModReborn compatibility

- **Updated BossModReborn compatibility.** Rebuilt GMC against the latest stable release to address errors in healer rotations, the Sastasha radar, and bundled cooldown plans.

## 3.3.1.13 - 2026-12-01 - Shinryu Unreal bridge and splash artwork

- **Added Shinryu Unreal bridge guidance.** After Tail Spit, movement assistance uses the measured bridge approach and a jump route back to the main platform when active hazards allow it.
- **Updated the settings splashes.** The window uses fourteen new illustrations.


## 3.3.1.12 - 2026-12-01 - Native radar routing

- **Fixed supplemental radar placement on BossModReborn.** Vanguard Electrobeam and supported solo-duty cues draw in the native radar window. The native boss controls remain available.

## 3.3.1.11 - 2026-12-01 - Aethertek Dalamud compatibility

- **Updated Aethertek plugins for Dalamud 15.0.4.2.** This compatibility rollout includes GMC and the other Aethertek plugin updates in the installer.
- Open the Dalamud Plugin Installer and check for updates.

## 3.3.1.10 - 2026-11-28 - Forgotten but Not Gone bridge routing

- **Updated Forgotten but Not Gone crate navigation.** BossModReborn keeps the bridge edge in its movement bounds and rejects incomplete or wrong-floor route legs.

## 3.3.1.9 - 2026-11-28 - Forgotten but Not Gone west-shelf recovery

- **Added recovery for the west shelf in Forgotten but Not Gone.** BossModReborn jumps onto the bank and resumes navigation to the stolen crate.

## 3.3.1.8 - 2026-11-28 - Amon's Curtain Call radar

- **Outlined Amon's Curtain Call shelters on radar.** In Syrcus Tower, the small safe spots behind the ice pillars use the same shapes as movement guidance.

## 3.3.1.7 - 2026-11-28 - Labyrinth of the Ancients terrain and comet placement

- **Marked the poison descent before Bone Dragon.** On BossModReborn, the Labyrinth radar outlines the six poison patches and movement avoids them.
- **Aligned the Allagan Bomb arena with the lava boundary.** The arena follows the dry floor during the Vassago fight.
- **Added comet placement guidance for King Behemoth.** The marked player sees and avoids a temporary circle around the boss until the comet drops. Ecliptic Meteor retains its shelter guidance.

## 3.3.1.6 - 2026-11-28 - Forgotten but Not Gone movement map

- **Added a movement map for Forgotten but Not Gone.** On BossModReborn, radar outlines the upper bank and the crate floor. Combat movement uses the local floor bounds, and quest navigation paths straight to the live crate from the east descent.

## 3.3.1.5 - 2026-11-28 - Lord of the Inferno radar

- **Fixed Lord of the Inferno radar timing.** On BossModReborn, the radar stays visible between casts while encounter enemies are in combat. The Devastate outline clears when the cast resolves or expires.

## 3.3.1.4 - 2026-11-28 - UI resource lifetime

- **Updated window resources.** Fonts load when a GMC window opens. Blur and image resources load as needed, and GMC releases these resources after its windows close.

## 3.3.1.3 - 2026-11-27 - Masked Carnivale browser grouping

- **Fixed Masked Carnivale grouping.** Much Ado About Pudding, The Threepenny Turtles, and Some Like It Excruciatingly Hot appear under The Masked Carnivale in the encounter browser.

## 3.3.1.2 - 2026-11-27 - Forgotten but Not Gone crate route

- **Updated the stolen relics route in Forgotten but Not Gone.** On BossModReborn, quest automation takes the upper bank inland before descending to the crate.

## 3.3.1.1 - 2026-11-27 - The Cloud Deck knockback radar

- **Fixed Auri Cyclone on The Cloud Deck (Normal).** The radar shows the two knockbacks as fading, labeled outlines. The existing Arm's Length and Surecast timing still applies.

## 3.3.1.0 - 2026-11-27 - The Dusk Vigil

- **Added boss radar and movement guidance for the Dusk Vigil.** Fading telegraphs and avoidance cover recorded casts from Towering Oliphaunt, Ser Yuhelmeric, and Opinicus on BossModReborn and GodMod.

## 3.3.0.28 - 2026-11-27 - Shared ranged preset

- **Updated shared combat presets.** GMC publishes the existing `FRENRIDER - RANGED` preset for ranged jobs and healers. Update MOGTOME to 4.2.0.32 before installing this GMC update.

## 3.3.0.27 - 2026-11-27 - Angra Mainyu Doom pad tracking

- **Fixed Doom pad guidance for Angra Mainyu on GodMod.** The radar highlights the glowing pad and fades against your Doom timer. Movement assistance stops steering toward the old pad when it goes dark.

## 3.3.0.26 - 2026-11-27 - Forgotten but Not Gone crate routing

- **Fixed stolen crate routing in Forgotten but Not Gone on GodMod.** Quest automation follows the bank and routes to the live crate, which is also marked on the radar.

## 3.3.0.25 - 2026-11-27 - Xande Ancient Quaga guidance

- **Added Ancient Quaga guidance for Xande.** When you need Levitation, the radar highlights a gravity well and movement assistance steers toward it.

## 3.3.0.24 - 2026-11-27 - Sephirot Fiendish Wail guidance

- **Added Fiendish Wail tower guidance for Sephirot (Normal).** The radar highlights your assigned tower, and movement assistance steers toward it on BossModReborn and GodMod.

## 3.3.0.23 - 2026-11-27 - Cloud of Darkness tower guidance

- **Added alliance tower guidance for Cloud of Darkness on GodMod.** The radar highlights the preferred open Particle Beam tower, and movement assistance steers toward it.

## 3.3.0.22 - 2026-11-27 - Cerberus Hex Eye radar and movement

- **Added Cerberus Hex Eye radar and avoidance.** BossModReborn shows the fading circle and dodges it while you are inside the stomach.

## 3.3.0.21 - 2026-11-27 - Cinder Drift Extreme ray radar

- **Updated Cinder Drift Extreme radar.** Ruby Ray and Magitek Ray fade on the native BossModReborn radar when it can display them.

## 3.3.0.20 - 2026-11-27 - Titania Extreme Phantom Rune radar

- **Restored Titania Extreme radar fading.** The Phantom Rune circle follows the live cast on BossModReborn 7.5.8.11.

## 3.3.0.19 - 2026-11-27 - Hades Extreme Purgation radar

- **Updated Hades Extreme radar.** Both Purgation outlines fade with their live casts on BossModReborn 7.5.8.11.

## 3.3.0.18 - 2026-11-27 - Five-headed Dragon Pyretic

- **Added Five-headed Dragon Pyretic handling.** On BossModReborn, the radar shows how long Pyretic lasts after Heat Wave, and movement automation holds your character in place.

## 3.3.0.17 - 2026-11-27 - Cerberus stomach radar and movement

- **Fixed Cerberus stomach radar and movement in World of Darkness.** BossModReborn stops showing and dodging surface attacks while you are inside the stomach.

## 3.3.0.16 - 2026-11-27 - Labyrinth Void Fire II radar

- **Fixed Void Fire II radar in the Labyrinth of the Ancients.** On BossModReborn, the fallback radar keeps Dira's ground circle visible when the Atomos encounter cannot draw it.

## 3.3.0.15 - 2026-11-27 - Labyrinth Desolation radar

- **Fixed Desolation radar in the Labyrinth of the Ancients.** On BossModReborn, the fallback radar shows Vassago's cast whenever the Allagan Bomb arena cannot render it.

## 3.3.0.14 - 2026-11-27 - Emerald Weapon Extreme radar

- **Updated Expire radar in Castrum Marinum (Extreme).** The outline brightens in the native BossModReborn arena as each supported cast resolves.

## 3.3.0.13 - 2026-11-27 - Hades Extreme radar

- **Updated Shadow Stream radar in The Minstrel's Ballad: Hades's Elegy.** BossModReborn's Hades Extreme arena shows the fading outline for the matching cast in one window.

## 3.3.0.12 - 2026-11-27 - Innocence Extreme charge radar

- **Added a radar telegraph for Beatific Vision in The Crown of the Immaculate (Extreme).** The rectangle follows the live cast and brightens as the charge approaches.

## 3.3.0.11 - 2026-11-27 - Ruby Weapon stack radar

- **Updated the radar for High-powered Homing Lasers in Cinder Drift (Extreme).** On BossModReborn hosts with native Ruby Weapon Extreme support, the stack fills brighten as the cast resolves.

## 3.3.0.10 - 2026-11-27 - Xande Imperium stacks

- **Improved Xande's Imperium stacks in Syrcus Tower.** Marked players converge. Other players move toward the strongest overlap of the live stack circles, and the radar shows where those circles are.

## 3.3.0.9 - 2026-11-27 - Garm encounter activation

- **Fixed Garm encounter activation.** On BossModReborn, Garm radar and movement guidance now apply only inside the opening yard in The World of Darkness.

## 3.3.0.8 - 2026-11-27 - Cloud of Darkness tower radar

- **Updated Cloud of Darkness tower radar.** On BossModReborn, Particle Beam tower outlines brighten as the soak approaches.

## 3.3.0.7 - 2026-11-26 - The World of Darkness Atomos guidance

- **Added Black Hole guidance in The World of Darkness.** On BossModReborn, the Atomos radar outlines the cleave and guides other players on the platform out of its path.

## 3.3.0.6 - 2026-11-26 - Forgotten but Not Gone crate navigation

- **Fixed stolen crate navigation in Forgotten but Not Gone.** BossModReborn follows the bank to the live stolen crate and interacts when in range.

## 3.3.0.5 - 2026-11-26 - The Heart of the Problem guidance

- **Added Chaghan mammoth guidance in The Heart of the Problem.** The radar marks live mammoths. With quest assistance enabled, Warriors approach their selected mammoth to melee range.

## 3.3.0.4 - 2026-11-26 - Forlorn Glory radar

- **Added a radar marker in Forlorn Glory.** The quest radar marks Nerva when you target him during the opening fight.

## 3.3.0.3 - 2026-11-26 - Ruby Bazaar escape radar

- **Added a Ruby Bazaar marker in It's Probably a Trap.** The quest radar marks the escape destination while quest assistance is following the escape objective.

## 3.3.0.2 - 2026-11-26 - Keeping the Flame Alive radar

- **Added Ilberd's cast direction to Keeping the Flame Alive.** The radar shows Ilberd's position and Sanguine Blade direction alongside the countdown.

## 3.3.0.1 - 2026-11-26 - An Illuminati Incident radar

- **Added radar markers in An Illuminati Incident.** The radar marks enemies targeting Y'shtola while she casts Spiritual Ray.

## 3.3.0.0 - 2026-11-26 - We Are One for Now

- **Fixed the relic approach in Forgotten but Not Gone.** BossModReborn follows the bank and selects the stolen relics once it reaches their level.
- **Updated the duty coverage tables.** The summary now matches the individual duty rows. Radar credit requires a spatial cue.

## 3.2.11.2 - 2026-11-26 - Ninja Assassin guidance

- **Added summoning-circle guidance in Ninja Assassin.** Radar marks Redway's attackable summoning circles. With quest assistance enabled, Ninjas move into melee range.

## 3.2.11.1 - 2026-11-26 - The Hands of Fate Arcana guidance

- **Added Arcana guidance in The Hands of Fate.** Radar marks live Arcana during Celestial Stasis. With quest assistance enabled, Astrologians move into attack range.

## 3.2.11.0 - 2026-11-26 - Deep Dungeons and Masked Carnivale coverage

- **Completed Deep Dungeon and Masked Carnivale coverage.** All 50 Deep Dungeon rows and 32 Carnivale stages have module, radar, and movement coverage.
- **Fixed Beastmaster readiness on BossModReborn.** GMC presets stay available with Hide Default Presets enabled, so VERMAXION can use them.

## 3.2.10.150 - 2026-11-26 - Crystal Tower radar and movement fixes

- **Fixed Crystal Tower radar eligibility.** King Behemoth and Scylla load at Contributed maturity with their existing radar and movement hints.
- **Fixed Amon’s Curtain Call.** Radar and movement use small shelters behind the ice pillars.
- **Improved Angra Mainyu guidance.** Radar labels the glowing Doom cleanse pad and shows the selected Roulette slice from the middle of the arena. Movement avoids the same slice.
- **Added Five-headed Dragon ice-floor guidance.** BossModReborn radar and movement now account for the ice left by Breath of Ice.
- **Fixed Cerberus stomach targeting.** BossModReborn picks an attackable stomach enemy after entry when the old target is unavailable.
- **Added Cloud of Darkness tower guidance.** BossModReborn outlines active towers and prioritizes uncovered towers for your alliance.
- **Raised guildhest maturity.** Basic Training: Enemy Parties and Under the Armor are marked Verified.
- **Updated Unreal Shinryu compatibility.** GMC attaches to the encounter in the current stable BossModReborn release.

## 3.2.10.149 - 2026-11-26 - Rise of the Machinists guidance

- **Added defense guidance in Rise of the Machinists.** Radar marks enemies attacking Tedalgrinche. Quest assistance guides Machinists into attack range of the selected attacker.

## 3.2.10.148 - 2026-11-26 - Forlorn Glory movement

- **Added opening movement in Forlorn Glory.** With quest assistance enabled, the player moves into attack range of Nerva while targeting him. The approach stops when Cogito Ergo Sum begins.

## 3.2.10.147 - 2026-11-26 - Against the Shadow guidance

- **Added duel guidance in Against the Shadow.** Radar marks D’zentsa and O’tchakha. Quest assistance guides Monks into melee range and pauses while Spirit Pulse orbs are present.

## 3.2.10.146 - 2026-11-26 - Five Easy Pieces radar

- **Added Widargelt radar in Five Easy Pieces.** The radar marks Widargelt during the duel.

## 3.2.10.145 - 2026-11-26 - A Vermilion Vendetta radar

- **Added Fear Gorta radar in A Vermilion Vendetta.** The radar marks the boss during the solo fight.

## 3.2.10.144 - 2026-11-26 - To Calmer Seas guidance

- **Added Indigo Beast guidance in To Calmer Seas.** Radar marks the boss during combat. Quest assistance guides melee DPS into attack range.

## 3.2.10.143 - 2026-11-26 - The Bozja Incident radar

- **Added Varis radar in The Bozja Incident.** The radar marks Varis during the solo fight.

## 3.2.10.142 - 2026-11-26 - Kamapuaa and Delta Gabriel guidance

- **Added Kamapuaa guidance in level 25 Lance of Destiny.** Radar marks the boss and quest assistance guides Lancers and Dragoons into melee range.
- **Added Delta Gabriel guidance in Fit for a Queen.** Radar marks the boss and quest assistance guides players into attack range.

## 3.2.10.141 - 2026-11-26 - With Heart and Steel guidance

- **Added Lilith guidance in With Heart and Steel.** Radar marks Lilith during the final fight. Quest assistance guides Red Mages into spell range.

## 3.2.10.140 - 2026-11-26 - Ewer Right healing guidance

- **Added healing guidance in Ewer Right.** Radar marks injured quest allies. Quest assistance brings Astrologians into range and uses Benefic II.

## 3.2.10.139 - 2026-11-26 - The Spirit Is Willing guidance

- **Added radar and movement for The Spirit Is Willing.** Radar marks active marmots and Alacran henchmen. Quest assistance guides Pugilists and Monks into melee range.

## 3.2.10.138 - 2026-11-26 - Clockwork Dreadnaught guidance

- **Added Clockwork Dreadnaught guidance in Second Coil Turn 3 (Normal and Savage).** Radar marks active Dreadnaughts, and movement assistance brings DPS into attack range.

## 3.2.10.137 - 2026-11-26 - Summoner trial guidance

- **Added radar and movement for Austerities of Earth and Austerities of Wind.** Radar marks active enemies. Quest assistance guides Summoners into spell range.

## 3.2.10.136 - 2026-11-26 - Keeping the Spirit Alive sparring guidance

- **Added radar and movement for Keeping the Spirit Alive.** Radar marks Hamon during sparring. Quest assistance guides Pugilists and Monks into melee range.

## 3.2.10.135 - 2026-11-26 - Lance of Destiny sparring guidance

- **Added radar and movement for level 20 Lance of Destiny.** Radar marks the active guild lancer. Quest assistance guides Lancers and Dragoons into melee range.

## 3.2.10.134 - 2026-11-26 - Master Musosai objective guidance

- **Added radar and movement for Master Musosai.** Radar marks Musosai and Beroald during their fights, and quest assistance brings Samurai into melee range.

## 3.2.10.133 - 2026-11-26 - Return of the Holyfist sparring guidance

- **Added Snap Punch guidance in Return of the Holyfist.** Radar marks Hamon in the first round, and quest assistance brings Pugilists and Monks into melee range.

## 3.2.10.132 - 2026-11-26 - Duty and the Beast healing guidance

- **Added healing radar and movement for Duty and the Beast.** Radar marks a nearby healing Inner Fury flame below half health. Quest assistance guides Warriors toward it until Inner Rage appears.

## 3.2.10.131 - 2026-11-26 - And My Axe healing movement

- **Added movement guidance for And My Axe.** With quest assistance enabled, Warriors below half health move toward a nearby healing Inner Fury flame during the finale.

## 3.2.10.130 - 2026-11-26 - In from the Cold refueling radar

- **Added refueling radar for In from the Cold on BossModReborn.** During the Refuel objective, the radar marks the dropped ceruleum tank or the immobilized reaper while you carry the tank.

## 3.2.10.129 - 2026-11-26 - Much Ado About Pudding

- **Added Golden Tongue interrupt guidance in both acts.** Radar marks the caster and shows the time remaining. Blue Mage assistance moves into range and uses Flying Sardine when it is equipped and the interrupt can land in time.

## 3.2.10.128 - 2026-11-26 - Lurkers in the Grotto add waves

- **Added add-wave guidance for Lurkers in the Grotto.** Radar marks active Bogys and Frenzied Goobbues. Quest assistance guides players into attack range of the adds.

## 3.2.10.127 - 2026-11-26 - A Joye-ful Reunion bridge guidance

- **Added bridge fight guidance for A Joye-ful Reunion.** Radar marks the Assault Dragon, and quest assistance moves Machinists into firing range and prioritizes it.

## 3.2.10.126 - 2026-11-26 - Feather in the Cap healing guidance

- **Added healing guidance for Feather in the Cap.** Radar marks wounded Quimperain. Quest assistance moves Astrologians into range and uses Benefic II.

## 3.2.10.125 - 2026-11-26 - Dark as the Night Sky radar

- **Added Dark as the Night Sky radar.** The radar marks the destination used by the native quest route.

## 3.2.10.124 - 2026-11-26 - Underneath the Sultantree radar

- **Added Underneath the Sultantree radar.** The radar marks the destination used by the native quest route.

## 3.2.10.123 - 2026-11-26 - Kindred Spirits escort radar

- **Added Kindred Spirits escort radar.** The radar marks the Observatorium destination while escorting Rielle.

## 3.2.10.122 - 2026-11-26 - Sworn Upon a Lance guidance

- **Added Sworn Upon a Lance guidance.** Radar marks priority enemies, and quest assistance brings Dragoons into melee range.

## 3.2.10.121 - 2026-11-26 - A Test of Courage tidal walls

- **Added tidal wall guidance in A Test of Courage.** Radar marks walls linked to Shaugi, and quest assistance moves into attack range.

## 3.2.10.120 - 2026-11-26 - Foxfire healing radar

- **Added Foxfire healing radar.** The radar marks injured allied Anguish while it can be healed.

## 3.2.10.119 - 2026-11-26 - Trial by Wind radar and movement

- **Added radar and movement guidance for Trial by Wind.** Radar marks enemies attacking Sister Wulfiue, and quest assistance brings Conjurers and White Mages into spell range.

## 3.2.10.118 - 2026-11-26 - Choices and Paths radar and movement

- **Added radar and movement guidance for Choices and Paths.** Radar marks the Corpse Brigade barber, and quest assistance brings Monks into melee range.

## 3.2.10.117 - 2026-11-26 - To Catch a Poacher radar and movement

- **Added radar and movement guidance for To Catch a Poacher.** Radar marks the Coeurlclaw Healer, and quest assistance brings Archers into attack range.

## 3.2.10.116 - 2026-11-26 - Trial by Water radar and movement

- **Added radar and movement guidance for Trial by Water.** Radar marks wounded soldiers, and quest assistance brings you into Cure range.

## 3.2.10.115 - 2026-11-26 - Absolution movement

- **Added movement guidance for Absolution.** Quest assistance brings Dark Knights into melee range of enemies attacking Rielle.

## 3.2.10.114 - 2026-11-26 - Healer and Aethershare movement

- **Added movement guidance for Sounding Out the Amphitheatre.** Quest assistance brings you into attack range of Cane-waving Heretics during combat.
- **Added movement guidance for Schism between Sisters.** Quest assistance brings you into attack range of enemies channeling Aethershare.

## 3.2.10.113 - 2026-11-26 - Quest movement

- **Added movement guidance for One Autumn's Secret.** Quest assistance brings Bards into attack range of Old Guard bowmen during combat.
- **Added movement guidance for An Illuminati Incident.** Quest assistance brings you into attack range of enemies targeting Y'shtola while she casts Spiritual Ray.

## 3.2.10.112 - 2026-11-26 - Heavensward quest movement

- **Added movement guidance for Destruction in the Name of Justice.** Quest assistance brings Black Mages into spell range of Planar Fissures that summon reinforcements.
- **Added movement guidance for A Journey of Purification.** Quest assistance brings White Mages into spell range of the Stagnant Water Sprite that summons reinforcements.

## 3.2.10.111 - 2026-11-26 - Sweet Dreams Are Made of Peace movement

- **Added movement guidance for Sweet Dreams Are Made of Peace.** Quest assistance brings Bards into attack range of the Binding Chain so they can free Guydelot.

## 3.2.10.110 - 2026-11-26 - Some Like It Excruciatingly Hot movement

- **Added Hydro Pull assistance in Act 2.** Blue Mages with Hydro Pull equipped move into range of the Gas Bombs and use it to interrupt Fulmination when time allows.

## 3.2.10.109 - 2026-11-26 - A Beacon for Bad Things movement

- **Added movement guidance for A Beacon for Bad Things.** Quest assistance helps White Mages get into spell range of a small Void Crack before Void Call finishes.

## 3.2.10.108 - 2026-11-26 - Hands of Healing radar and movement

- **Added radar and movement guidance for Hands of Healing.** Radar marks wounded Stagnant Aether after the undead are cleared, and quest assistance brings White Mages into healing range.

## 3.2.10.107 - 2026-11-26 - As the Heart Bids movement

- **Added movement guidance for As the Heart Bids.** Quest assistance moves you into range of a targetable Clouded Dream so you can use Solicit Siphon Snout.

## 3.2.10.106 - 2026-11-26 - The Threepenny Turtles movement

- **Added movement guidance for The Threepenny Turtles.** Blue Mages move into range of all three turtles when Ram's Voice and Ultravibration are equipped and ready.

## 3.2.10.105 - 2026-11-26 - When Gnaths Cry movement

- **Added When Gnaths Cry movement guidance.** With quest automation enabled, movement guides you toward the targetable Sylviel rescue object outside combat.

## 3.2.10.104 - 2026-11-26 - The Threat of Superiority radar

- **Added The Threat of Superiority radar.** BossModReborn marks Mormo's urn during the active quest objective.

## 3.2.10.103 - 2026-11-26 - Star-crossed Rivals radar

- **Added Star-crossed Rivals radar.** BossModReborn shows the fading Chaotic Eye cone and a look-away cue inside it.

## 3.2.10.102 - 2026-11-26 - Slings and Arrows radar

- **Added Slings and Arrows radar.** BossModReborn marks the townsperson for the opening objective.

## 3.2.10.101 - 2026-11-26 - Quest cast radar

- **Once Upon a Time in Doma.** A new duty module shows a fading circle for Karasu's Makibishi.
- **Every Little Thing She Does Is Magitek.** BossModReborn radar shows the Magitek Vanguard's fading Cermet Drill rectangle.

## 3.2.10.100 - 2026-11-26 - BossModReborn deep-dungeon radar

- **Palace of the Dead, floors 191–199.** Radar shows a fading Accursed Pox circle from the Deep Palace Wraith.
- **Heaven-on-High, floors 91–99.** Radar shows a fading Allagan Meteor circle from the Heavenly Jinba.

## 3.2.10.99 - 2026-11-26 - BossModReborn quest radar

- **Return of the Holyfist.** Radar shows a fading Heartstopper rectangle during the Weggfarr encounter.
- **In Crimson It Began.** Radar shows a fading cone for Zenos's Lightless Spark.

## 3.2.10.98 - 2026-11-26 - BossModReborn quest radar

- **That Old Familiar Feeling.** Radar shows a fading rectangle for Heartstopper.
- **The Reason Roaille.** Radar shows a fading rectangle for Spirits Without.
- **Master of Marksmanship.** Radar shows a fading circle for Bloodstain.

## 3.2.10.97 - 2026-11-26 - BossModReborn quest radar

- **Lord of the Inferno.** Radar shows the fading Devastate rectangle during the Amalj'aa fight.
- **Keeping the Oath.** Radar shows the fading Star Map circle at its live cast location.
- **Big Sollerets to Fill.** Radar shows the fading Whipcrack rectangle from Manipulated Gaze.

## 3.2.10.96 - 2026-11-26 - BossModReborn quest radar

- **The Power of a Tourney.** Radar shows the fading Spirits Without rectangle at its live cast position and facing.

## 3.2.10.95 - 2026-11-26 - BossModReborn quest radar

- **Sweet Sorrows.** Radar marks the active Security Mammets during combat.
- **One Golem to Rule Them All.** Radar shows a fading Igneous Conception countdown on the casting Sable Shard.
- **The Key to Victory.** Radar marks targetable Magitek Shield Generators while the Avenger is targetable.

## 3.2.10.94 - 2026-11-26 - BossModReborn quest radar

- **Forward, the Royal Marines.** Radar marks each marine with Nymian Plague so you can target them with Esuna.
- **Securing the Locks.** Radar shows a fading 30-yalm circle during Svara's Plasma Release cast.

## 3.2.10.93 - 2026-11-25 - BossModReborn quest cast radar

- **Fortune Favors the Bole.** Radar shows the Bandit Leader's fading Summoning Rite countdown.
- **Ishgardian Justice.** Radar shows a fading Cure countdown over each casting Temple Chirurgeon.

## 3.2.10.92 - 2026-11-25 - BossModReborn quest radar

- **Our Compromise.** Radar marks the impenetrable veil while it can be targeted and prompts you to use Souleater.
- **The Defiant Ones.** Radar marks an active Planar Fissure so you can stop its summons.

## 3.2.10.91 - 2026-11-25 - Crystal Tower and guildhest fixes

- **Labyrinth of the Ancients.** Radar and movement now account for Bone Dragon's poison and the Atomos pads. Targeting follows Astral Realignment on Thanatos and alliance assignments on Vassago. Radar and avoidance follow Vassago's Desolation cast, and Ancient Flare guides players to their alliance's pad.
- **Syrcus Tower.** Targeting skips immune Clockwork Wrights and keeps player-tethered Wrights eligible. Xande's Imperium shows all three stack markers and guides the raid toward a shared stack.
- **The World of Darkness.** Added BossModReborn radar and movement for the opening Garm encounter, Angra Mainyu's Double Vision, Doom and Roulette, Jaws platforms and Cloud of Darkness shield hexes. Five-headed Dragon adds Dragonfire Fly tether guidance, plus Breath of Thunder stacks on BossModReborn. Cerberus guides players into Slabber only while Minimum is active.
- **Guildhests.** Basic Training: Enemy Parties guides players toward the final pack and shows Condor's Wing Cutter. Under the Armor prioritizes Bockman and marks active enemies between his casts.

## 3.2.10.90 - 2026-11-25 - Module pack reload

- **Fixed module pack reload on newer host versions.** GMC skips an optional encounter attachment if the host is missing its native type and loads the compatible modules.

## 3.2.10.89 - 2026-11-25 - BossModReborn quest radar

- **Added a radar marker in The Harvest Begins.** BossModReborn marks Drusilla while the opening objective is active and she can be approached.

## 3.2.10.88 - 2026-11-25 - BossModReborn quest radar

- **Added fading Heartstopper radar in BossModReborn.** See the Duskwight Freelancer Captain's live cast in Ul'dah's Most Wanted.
- **Added tome and thunder orb radar in In Loving Memory.** BossModReborn marks the leather-bound tome and shows the six-yalm avoidance circles around live thunder orbs during the final native quest objective.

## 3.2.10.87 - 2026-11-25 - BossModReborn quest radar

- **Added quest radar markers in BossModReborn.** See the active aethertrail, shrine, or shackles in I Could Have Tranced All Night, Come Rain or Shrine, and A Game of Life and Death.

## 3.2.10.86 - 2026-11-25 - BossModReborn quest radar

- **Added radar markers for four quest pickups in BossModReborn.** Find the rosary in In the Eyes of Gods and Men, the grimoire in Pincer Maneuver, the relics in Forgotten but Not Gone, and the sealed missive in Spearheading Initiatives.

## 3.2.10.85 - 2026-11-25 - BossModReborn quest radar

- **Added quest objective markers to BossModReborn radar.** Find the prisoner bindings in Stifled Screams, the stolen firearms in Stray into the Shadows, and the rescue targets in Heroic Reprise, A Series of Unfortunate Events, and As Goes Light, So Goes Darkness.

## 3.2.10.84 - 2026-11-25 - BossModReborn quest radar

- **Added fading Rive radar in BossModReborn.** See Trachtoum's line in The Lominsan Way and Dorgono's line in Curious Gorge Meets His Match.

## 3.2.10.83 - 2026-11-25 - BossModReborn objective radar

- **Added objective markers in BossModReborn radar.** See the basement destination in At the End of Our Hope, the stolen goods in Declaration of Blood, and the first relocation devices in Return to the Rift and The Hunt for Omega. The markers follow the active quest objective.

## 3.2.10.82 - 2026-11-25 - BossModReborn quest radar

- **Added fading Fire II radar in BossModReborn.** See the cast circles in The Rematch and Oh Captain, My Captain.
- **Added fading Anvil Lightning radar in BossModReborn.** Hired Gunblades shows the live five-yalm cast circles.

## 3.2.10.81 - 2026-11-25 - BossModReborn quest radar

- **Added fading cast radar in BossModReborn.** This covers thirteen quests, including Makibishi in Ninja Bathin' and The Crow Knows.

The affected quests are What She Always Wanted, Ninja Bathin', The Crow Knows, The Beast Within, Brother from Another Mother, Cloying Victory, Escape from Castrum Centri, Grinners in the Mist, The Threat of Perplexity, The Voidgate Breathes Gloomy, Chasing Shadows, Violators Will Be Shot, and Notorious Biggs.

## 3.2.10.80 - 2026-11-25 - BossModReborn quest radar

- **Added fading quest radar in BossModReborn.** See Nerve Sever in A Dangerous Proposition and Origins of Fire and Origins of Ice in Shades of Shatotto.

## 3.2.10.79 - 2026-11-25 - Absolution

- **Added radar for Absolution.** Both hosts mark Rielle and the enemies targeting her during the defense.

## 3.2.10.78 - 2026-11-25 - A Journey of Purification

- **Added radar for A Journey of Purification.** Both hosts mark the Stagnant Water Sprite in combat and remind players to defeat it to stop reinforcements.

## 3.2.10.77 - 2026-11-25 - Schism between Sisters

- **Added Aethershare radar in Schism between Sisters.** Both hosts mark the channeling deep-dreaming brahmin and show a fading countdown for each caster.

## 3.2.10.76 - 2026-11-25 - Quest radar outlines

- **Added fading GodMod radar outlines.** The Threat of Perplexity highlights Blizzard II from the Soulsucker Imp, and The Voidgate Breathes Gloomy highlights the Void Tyrant's Bombination.

## 3.2.10.75 - 2026-11-25 - Smoke Screen prompt

- **Added a Smoke Screen radar prompt in It's Probably a Trap.** Both hosts show it while you are bound and have a Smoke Screen charge.

## 3.2.10.74 - 2026-11-25 - ARR quest radar

- **Added fading Fire II outlines in GodMod.** They appear in Cloying Victory, Escape from Castrum Centri, and Grinners in the Mist. Grinners in the Mist also highlights Charged Whisker.
- **Added fading outlines for Blizzard II and the Scourge of Nym in GodMod.** They appear in Brother from Another Mother and The Beast Within.

## 3.2.10.73 - 2026-11-25 - Water II radar

- **Added a fading Water II outline in Violators Will Be Shot.** GodMod highlights Nezul's live cast on the native quest radar.

## 3.2.10.72 - 2026-11-25 - Quest radar cues

- **Added two GodMod quest radar cues.** Chasing Shadows adds a fading outline to Acorn Armageddon. Return of the Holyfist shows Hamon's Hundred Fists countdown in the sparring duty.

## 3.2.10.71 - 2026-11-25 - Quest radar outlines

- **Added fading GodMod quest radar outlines.** A Dangerous Proposition highlights Nerve Sever, Shades of Shatotto highlights Origins of Fire and Origins of Ice, and What She Always Wanted highlights Corrosive Gale during their live casts.

## 3.2.10.70 - 2026-11-25 - Makibishi radar

- **Added fading Makibishi radar outlines in GodMod.** Ninja Bathin' and The Crow Knows show the outline around the live ground telegraph while Karasu Redbeak is casting.

## 3.2.10.69 - 2026-11-25 - Clouded Dream markers

- **Added Clouded Dream markers in As the Heart Bids.** The radar reminds players to use Solicit Siphon Snout on targetable clouds.

## 3.2.10.68 - 2026-11-25 - Ewer Right radar

- **Added a Summoning Rite countdown in Ewer Right.** Both hosts show the Bandit Leader's remaining cast time.

## 3.2.10.67 - 2026-11-25 - Sable Shard countdown

- **Added an Igneous Conception countdown in One Golem to Rule Them All.** GodMod radar shows the time remaining before a Sable Shard transforms.

## 3.2.10.66 - 2026-11-25 - An Egi-stential Crisis radar

- **Added Megaflare and Double Dive radar in An Egi-stential Crisis.** Both hosts draw the circle and line from their live casts.

## 3.2.10.65 - 2026-11-25 - Quest rescue, shield generators and Blast Wave

- **Added a rescue prompt in A Series of Unfortunate Events.** GodMod reminds you to free Emmanellain at the brambleweed rope when it is available.
- **Added a shield-generator reminder in The Key to Victory.** GodMod prompts you to destroy the generators while the Avenger and a targetable generator are present.
- **Added a Blast Wave countdown in Notorious Biggs.** GodMod radar shows the time remaining on Blast Wave.

## 3.2.10.64 - 2026-11-25 - Quest objective and thunderball cues

- **Added a generator reminder in Escape from Castrum Centri.** GodMod prompts you to destroy the Magitek Field Generator while a Vanguard and a targetable generator are present.
- **Added thunderball markers in Hired Gunblades.** GodMod radar labels live thunderballs to intercept during combat.
- **Added a stolen-goods marker in Declaration of Blood.** GodMod radar labels the goods when they are targetable and you are out of combat.

## 3.2.10.63 - 2026-11-25 - Celestial Stasis and Tedalgrinche cues

- **Added a Celestial Stasis countdown in The Hands of Fate.** GodMod radar shows the time remaining and prompts you to destroy active Arcana.
- **Added a defense prompt in Rise of the Machinists.** GodMod reminds you to protect Tedalgrinche while enemies are targeting him.

## 3.2.10.62 - 2026-11-25 - Combat, rescue and refueling prompts

- **Added a Security Mammet reminder in Sweet Sorrows.** GodMod points out the Mammet priority during combat.
- **Added a rescue prompt in Stifled Screams.** GodMod reminds you to free prisoners when their bindings can be removed.
- **Added a refueling prompt in In from the Cold.** GodMod reminds you to return the ceruleum tank to the immobilized reaper while carrying it.

## 3.2.10.61 - 2026-11-25 - Quest item prompts

- **Added a rosary prompt in In the Eyes of Gods and Men.** GodMod reminds you to pick up Alderique's rosary when it can be collected.
- **Added a grimoire prompt in Pincer Maneuver.** GodMod reminds you to retrieve K'lyhia's grimoire when it can be collected.
- **Added a relics prompt in Forgotten but Not Gone.** GodMod reminds you to retrieve the stolen relics when the crate can be opened.

## 3.2.10.60 - 2026-11-25 - Matter relocation device markers

- **Added first-transfer markers in Return to the Rift and The Hunt for Omega.** GodMod radar labels the first matter relocation device during its quest assistance step.

## 3.2.10.59 - 2026-11-25 - Quest combat and rescue cues

- **Added a Planar Fissure reminder in The Defiant Ones.** GodMod prompts you to destroy an active fissure to stop its summons.
- **Added a rescue prompt in As Goes Light, So Goes Darkness.** GodMod shows it when the current native rescue objective has targetable Bonds.
- **Added a basement Destination label in At the End of Our Hope.** GodMod shows it in world space when the Destination is targetable and world radar labels are enabled.

## 3.2.10.58 - 2026-11-25 - Quest action prompts

- **Added a Hide reminder in Stray into the Shadows.** GodMod prompts you to use Hide before retrieving the stolen firearms.
- **Added an attunement prompt in I Could Have Tranced All Night.** GodMod prompts you when an aethertrail is available.
- **Added a finisher prompt in Our Compromise.** GodMod reminds you to use Souleater when the impenetrable veil becomes targetable.

## 3.2.10.57 - 2026-11-25 - Quest objective cues

- **Added a rescue prompt in Heroic Reprise.** GodMod hints remind you to free the captive pilgrims when the rescue is available.
- **Added a healing marker in Come Rain or Shrine.** GodMod radar marks the weakened bond that needs Aspected Benefic.

## 3.2.10.56 - 2026-11-25 - Nymian Plague radar

- **Added a Nymian Plague marker in Forward, the Royal Marines.** GodMod radar shows which marines need Esuna during the final fight.

## 3.2.10.55 - 2026-11-25 - Homing Lasers movement

- **Improved Homing Lasers movement in Cinder Drift (Normal).** BossModReborn now steers around marked players as they move and helps you spread when marked.

## 3.2.10.54 - 2026-11-25 - Broken Seal radar

- **Added a Broken Seal radar countdown in Containment Bay Z1T9 (Normal).** The radar reminds you to soak a tower that matches your color.

## 3.2.10.53 - 2026-11-25 - Meracydian Meteor radar

- **Added a Meracydian Meteor radar countdown in Containment Bay Z1T9 (Normal).** The radar marks each casting Execrated Wit, and DPS automation can prioritize the add.

## 3.2.10.52 - 2026-11-25 - Coronal Wind movement

- **Added Coronal Wind movement guidance in Containment Bay S1T7 (Normal).** Movement assistance heads toward the wind during Ascension to prepare for Sephirot's sweep.

## 3.2.10.51 - 2026-11-25 - Stranger Tides radar

- **Added a Stranger Tides countdown in Sastasha (Hard).** The Kraken radar prompts you to defeat surviving arms before they spawn whirlwinds.

## 3.2.10.50 - 2026-11-25 - Sephirot Revelation

- **Added a Revelation countdown in Containment Bay S1T7 (Normal).** The radar marks Storm of Words and shows how long you have to defeat it.
- **Added Storm of Words targeting in Containment Bay S1T7 (Normal).** DPS automation can prioritize the add while it casts Revelation.

## 3.2.10.49 - 2026-11-25 - Photon Laser avoidance

- **Improved Photon Laser avoidance in Castrum Marinum (Normal).** Movement assistance can step farther into the center after the first circle resolves, while continuing to avoid the outward rings and other attacks.

## 3.2.10.48 - 2026-11-25 - Auri Cyclone knockback immunity

- **Added Auri Cyclone knockback immunity in The Cloud Deck (Normal).** When both knockback casts are active, encounter AI can use Arm's Length or Surecast in time to cover both impacts.

## 3.2.10.47 - 2026-11-24 - Zurvan Ciclicle avoidance

- **Corrected Ciclicle avoidance in Containment Bay Z1T9 (Normal).** Movement assistance can use the safe center of Zurvan's ring attack.

## 3.2.10.46 - 2026-11-24 - Sophia Quasar knockback immunity

- **Added Quasar knockback immunity in Containment Bay P1T6 (Normal).** Encounter AI can use Arm's Length or Surecast before the platform tilts when the action is available.

## 3.2.10.45 - 2026-11-24 - The Cloud Deck Auri Arts warnings

- **Added Auri Arts warnings in The Cloud Deck (Normal).** The radar counts down the zigzag dashes and the separate line-and-jump sequence.

## 3.2.10.44 - 2026-11-24 - Sophia Thunder III avoidance

- **Corrected Thunder III in Containment Bay P1T6 (Normal).** The radar shows a ring around Sophia, and movement assistance can use a conservative safe area inside the ring.

## 3.2.10.43 - 2026-11-24 - Castrum Marinum Drop-Down positioning

- **Added Drop-Down movement guidance in Castrum Marinum (Normal).** While the knockback cast is active, encounter AI favors positions whose predicted landing stays on the central upper floor.

## 3.2.10.42 - 2026-11-24 - Zurvan cast warning expiry

- **Fixed lingering cast warnings in Containment Bay Z1T9 (Normal).** Radar warnings and GodMod Twin Spirit avoidance clear when the cast time runs out.

## 3.2.10.41 - 2026-11-24 - The Cloud Deck knockback and evacuation cues

- **Added advance warnings in The Cloud Deck (Normal).** Auri Cyclone warns of knockback, and Airship's Bane prompts players to leave the targeted deck. Both warnings count down the live boss cast.

## 3.2.10.40 - 2026-11-24 - The Cloud Deck cast countdowns

- **Added cast countdowns in The Cloud Deck (Normal).** The radar warns for Photon Burst, Articulated Bits, Diamond Shrapnel, Adamant Sphere, and the Adamant Purge variants that lead into Diamond Flash or Homing Laser.

## 3.2.10.39 - 2026-11-24 - Castrum Marinum Photon Laser rings

- **Added Photon Laser ring radar in Castrum Marinum (Normal).** The middle and outer telegraphs fade toward each ring's live cast deadline.

## 3.2.10.38 - 2026-11-24 - Castrum Marinum arena contractions

- **Added movement assistance for arena contractions in Castrum Marinum (Normal).** The radar prompts you to move inward, and movement assistance favors the center while the edge is about to collapse.

## 3.2.10.37 - 2026-11-24 - Castrum Marinum firing line radar

- **Added Black Wolf's Image countdowns in Castrum Marinum (Normal).** The radar shows Rank and File and Fire Away as the soldiers form up and prepare to fire.

## 3.2.10.36 - 2026-11-24 - Cinder Drift raidwide and add radar

- **Added raidwide countdowns in Cinder Drift (Normal).** The radar shows Optimized Ultima, its enrage, and Outrage as Ruby Weapon casts them.
- **Added a Raven's Image cue for tanks.** The radar marks both adds and reminds tanks to keep them apart.

## 3.2.10.35 - 2026-11-24 - Cinder Drift Ruby Claw

- **Added Ruby Claw radar in Cinder Drift (Normal).** The radar marks each party member targeted by a Raven’s Image and counts down the tankbuster.

## 3.2.10.34 - 2026-11-24 - Cinder Drift comet Landing

- **Added Landing radar and positioning in Cinder Drift (Normal).** The radar counts down the comet impacts, and movement assistance favors the center of Ruby Weapon's hitbox.

## 3.2.10.33 - 2026-11-24 - Cinder Drift phase-two radar

- **Added phase-two countdowns in Cinder Drift (Normal).** The radar shows Meteor Project, Negative Personae, Meteor Stream, and Magitek Comet as Ruby Weapon casts them.

## 3.2.10.32 - 2026-11-24 - Cinder Drift meteor cover

- **Added Magitek Meteor cover guidance in Cinder Drift (Normal).** The radar marks landed comets and prompts you to take cover behind one until Meteor hits.

## 3.2.10.31 - 2026-11-24 - Cinder Drift comet rescue

- **Added Mark II Magitek Comet rescue guidance in Cinder Drift (Normal).** The radar marks caught comets, and DPS automation prioritizes breaking them to free allies.

## 3.2.10.30 - 2026-11-24 - Cinder Drift Ruby Dynamics positioning

- **Fixed Ruby Dynamics positioning in Cinder Drift (Normal).** The radar and movement hints use the Ruby Weapon hitbox as the safe area.

## 3.2.10.29 - 2026-11-24 - Castrum Marinum mechanic countdowns

- **Added Castrum Marinum (Normal) radar countdowns.** Watch for magnetic mines, Divide et Impera, and the incoming soldiers.

## 3.2.10.28 - 2026-11-24 - Castrum Marinum Terminus Est radar

- **Added Terminus Est countdowns in Castrum Marinum (Normal).** The radar flags knockback arrows, sword markers, and the order in which swords appear.

## 3.2.10.27 - 2026-11-24 - Castrum Marinum tankbuster and raidwide radar

- **Added Castrum Marinum (Normal) radar warnings.** See who Emerald Shot targets and when Optimized Ultima hits.

## 3.2.10.26 - 2026-11-24 - Castrum Marinum arena warnings

- **Added Castrum Marinum (Normal) radar warnings.** Fading countdowns show when the arena edge collapses and when Disruption Field starts the phase transition.

## 3.2.10.25 - 2026-11-24 - Vertical Cleave knockback immunity

- **Added Vertical Cleave knockback immunity.** In The Cloud Deck (Normal), encounter AI can use Arm's Length or Surecast when available.

## 3.2.10.24 - 2026-11-24 - Auri Doomstead radar and avoidance

- **Added Auri Doomstead radar.** In The Cloud Deck (Normal), a fading circle follows the tankbuster target. GodMod AI helps nearby party members avoid the splash.

## 3.2.10.23 - 2026-11-24 - Cinder Drift stack movement on BossModReborn

- **Added High-powered Homing Lasers movement on BossModReborn.** In Cinder Drift (Normal), encounter AI helps split the party into two stack groups while still avoiding ordinary Homing Lasers spreads.

## 3.2.10.22 - 2026-11-24 - Cinder Drift stack movement

- **Added High-powered Homing Lasers movement on GodMod.** In Cinder Drift (Normal), encounter AI helps split the party between the two stack markers.

## 3.2.10.21 - 2026-11-24 - Castrum Marinum knockback immunity

- **Added Drop-Down knockback immunity.** In Castrum Marinum (Normal), encounter AI can use Arm's Length or Surecast when available.

## 3.2.10.20 - 2026-11-24 - Cinder Drift spread movement

- **Added Homing Lasers spread movement on GodMod.** In Cinder Drift (Normal), movement AI separates players during Ruby Weapon's Homing Lasers spreads.

## 3.2.10.19 - 2026-11-24 - The Cloud Deck deck cue

- **Added Claw Swipe deck guidance.** The Cloud Deck (Normal) radar names the safe deck during Adamant Purge.

## 3.2.10.18 - 2026-11-24 - The Cloud Deck countdowns

- **Added Diamond Weapon countdowns.** The Cloud Deck (Normal) radar warns for Diamond Rain, Outrage, and the Code Chi-Xi-Stigma intermission cast.

## 3.2.10.17 - 2026-11-24 - Weapon trial countdowns

- **Added a Stamp tankbuster marker.** Cinder Drift (Normal) marks Ruby Weapon’s target and shows the remaining cast time.
- **Updated the Emerald Beam countdown.** Castrum Marinum (Normal) now shows it on both phase-one casts.

## 3.2.10.16 - 2026-11-24 - Lakhamu and Tokkapchi radar

- **Added Lakhamu’s Earthquake radar.** The inner blast and outer ring preview follow their own casts.
- **Added Tokkapchi’s Feculent Flood countdown.** The radar reminds players to push the mud slime away.

## 3.2.10.15 - 2026-11-24 - Nullchu radar warnings

- **Added Nullchu radar warnings.** Saint Mocianne’s Arboretum (Hard) shows a fading Devour countdown and Odious Atmosphere cone.
- **Updated dungeon radar countdowns.** Odious Air, Empty Gaze, and Mudsling now show their remaining cast time.

## 3.2.10.14 - 2026-11-24 - Sophia radar warnings

- **Updated Normal Sophia radar.** The platform tilt Quasar, Thunder III, Cloudy Heavens, and Divine Spark warnings now appear as fading countdowns in the radar.

## 3.2.10.13 - 2026-11-24 - Zurvan Ciclicle preview

- **Added a Ciclicle radar preview.** Zurvan’s radar shows a fading ring outline and countdown in Containment Bay Z1T9 (Normal).

## 3.2.10.12 - 2026-11-24 - Sephirot Da’at countdown

- **Added a personal Da’at countdown.** Sephirot’s radar shows the remaining cast time when Da’at targets you in Containment Bay S1T7 (Normal).

## 3.2.10.11 - 2026-11-24 - Sephirot cast countdowns

- **Added personal Sephirot countdowns.** Containment Bay S1T7 (Normal) shows a fading countdown when Chesed or Chesed Gevurah targets you.

## 3.2.10.10 - 2026-11-24 - And My Axe radar

- **Added Inner Fury radar in And My Axe.** The radar marks Inner Fury during the finale and reminds you that touching it restores HP.

## 3.2.10.9 - 2026-11-24 - Spirit Pulse and Sylviel radar

- **Added Spirit Pulse radar in Against the Shadow.** Active orbs are marked during combat.
- **Added Sylviel rescue radar in When Gnaths Cry.** The radar marks the rescue object while it is targetable.

## 3.2.10.8 - 2026-11-24 - Sephirot radar reminders

- **Added Sephirot radar reminders.** Containment Bay S1T7 (Normal) shows fading countdowns at Fiendish Wail towers and Coronal Wind on BossModReborn and GodMod.

## 3.2.10.7 - 2026-11-24 - GodMod quest countdowns

- **Added Fortune Favors the Bole radar.** GodMod shows a fading Summoning Rite countdown over the Bandit Leader.
- **Added Ishgardian Justice radar.** GodMod shows a fading Cure countdown over each casting Temple Chirurgeon.

## 3.2.10.6 - 2026-11-24 - Quest target markers

- **Added Planar Fissure markers in Destruction in the Name of Justice.** The radar marks active fissures during combat so you can destroy them to stop reinforcements.
- **Added healer markers in Sounding Out the Amphitheatre.** The radar marks active Cane-waving Heretics during combat so you can defeat them before they heal their allies.

## 3.2.10.5 - 2026-11-24 - Duty and the Beast warning

- **Added Duty and the Beast radar.** BossModReborn and GodMod warn you to avoid contact with Inner Rage during the Curious Gorge duel.

## 3.2.10.4 - 2026-11-24 - Feather in the Cap radar

- **Added Feather in the Cap radar.** Celie the Pursuant's Summoning Rite shows a fading countdown on BossModReborn and GodMod.
- **Updated the duty coverage table.** Curious Gorge Meets His Match now credits BossModReborn's existing Rive avoidance.

## 3.2.10.3 - 2026-11-24 - Quest radar updates

- **Added Return of the Holyfist radar.** On BossModReborn, Hamon Holyfist's Hundred Fists shows a fading countdown.
- **Added How to Quit You radar.** Cliffdivers' Wing Cutter shows a fading cone alongside native avoidance.

## 3.2.10.2 - 2026-11-24 - Quest radar updates

- **Added A Test of Courage radar.** Shaugi Greatshell's Curse of the Tides shows a fading countdown.
- **Added Requiem for the Fallen radar and avoidance coverage.** Ixali Swiftbeaks' Heartstopper shows a fading line using the live cast timing.

## 3.2.10.1 - 2026-11-23 - BossModReborn compatibility

- **Fixed module loading.** GMC modules load again on BossModReborn 7.5.8.10.

## 3.2.10.0 - 2026-11-23 - Austerities of Flame radar

- **Fixed encounter browser categories.** Quest and Coil entries keep their categories when duty sheets are unavailable.
- **Added Austerities of Flame radar and avoidance.** Ifrit-Egi's Flaming Crush shows a fading circle.

## 3.2.9.9 - 2026-11-23 - Jackal and Scout Wolf quest radar

- **Added The Mountain That Strides radar and avoidance.** Pack Jackals' Sanguine Bite and the Scarred Jackal's Nerve Sever show fading lines.
- **Added Doing It the Bard Way radar and avoidance.** Scout Wolves' Neck Rip shows a fading line.

## 3.2.9.8 - 2026-11-23 - In Thal's Name tournament radar

- **Updated In Thal's Name radar and avoidance.** Sultan's Brand shows a fading cone and Brightburn shows a fading circle, both with timed avoidance.

## 3.2.9.7 - 2026-11-23 - Marauder and machinist quest radar

- **Added Axe in the Stone radar.** Molting Megalocrabs' Bubble Shower shows a fading cone.
- **Added Bleeder of the Pack radar.** Moraby Hedgemoles' Spine Stream shows a fading line.
- **Added Blood on the Sands radar.** Each Peckish Bell's Irritating Tendrils line fades on its own cast timer.

## 3.2.9.6 - 2026-11-23 - Paladin quest battle radar

- **Added This Little Sword of Mine radar.** Solkzagyl's Bloodstain shows a fading circle at the cast location.
- **Added In Thal's Name radar.** Handeloup's Crushing Blow shows a fading countdown and prompts players to destroy the godssphere.

## 3.2.9.5 - 2026-11-23 - Quest battle radar

- **Added Generational Bonding radar.** Suprae-Lugae's Magitek Shock cone fades as the cast approaches completion.
- **Added When Clans Collide radar.** Each Raiton circle shows its own ground position and fades on its own timer.

## 3.2.9.4 - 2026-11-23 - Keeping the Flame Alive radar

- **Added Keeping the Flame Alive radar.** Ilberd's Sanguine Blade shows a countdown and prompts players to get behind him.

## 3.2.9.3 - 2026-11-23 - Marauder and summoner quest battle radar

- **Added Bringing Down the Mountain radar and avoidance.** Kujata's Pulverizing Pound shows a fading cone with movement hints to avoid it.
- **Added An Egi-stential Crisis radar.** The Artificial Trance countdown tells players to use a lit pillar for Allagan Megaflare.

## 3.2.9.2 - 2026-11-23 - Heavensward quest battle radar

- **Added The Flame in the Abyss radar and avoidance.** Pom Flare and Moogle-Go-Round show fading circles with movement hints to avoid them.
- **Added An Illuminati Incident guidance.** A countdown marks Y'shtola's Spiritual Ray cast and enemies attacking her gain targeting priority.

## 3.2.9.1 - 2026-11-23 - Shadowbringers quest battle radar

- **Added A-Digging We Will Go radar.** Tender Love and Tail Swing show fading circles at their live cast locations.
- **Added Legend of the Not-so-hidden Temple radar.** Embroiling Flame shows a stack marker and countdown on its current target.
- **Fixed BossModReborn stack movement in the Temple.** When GMC can identify Embroiling Flame's avoidance circle, it guides the player to the stack target.

## 3.2.9.0 - 2026-11-23 - Alexander Savage and quest battle radar

- **Added Alexander Savage radar.** Eight duties now show fading cast cues, including Blitzstrahl, Protean Wave, Hidden Minefield, Mega Beam, and Spin Crusher.
- **Added Second Coil Turn 3 warnings.** Normal marks the Allagan Field cast target. Both difficulties mark active debuffs and help DPS prioritize the Clockwork Dreadnaught.
- **Added Extreme trial radar.** Titania shows the Phantom Rune out cue, Rathalos shows both Rush lanes, and Shinryu shows Dragonfist on BossModReborn.
- **Updated Normal Weapon trial radar.** Cinder Drift shows Homing Lasers stack and spread targets and a Ruby Dynamics warning. Castrum Marinum and the Cloud Deck show opening Emerald Beam and Vertical Cleave countdowns.
- **Updated Normal Sephirot radar.** Malkuth and Pillar of Mercy have separate knockback countdowns, and the Pillar impact circle has its own timer.
- **Added A Realm Reborn quest radar.** See live cast cues in Facing Your Demons, Heart of the Forest, My First Mudra, Always Bet on Black, Parley in the Sagolii, both Proof of Might battles, The Company You Keep (Twin Adder), Slave to the Code, and Master and Student.
- **Added Estinien and Void Jumper warnings.** Into the Dragon's Maw shows Skydragon Dive, and The Hidden Chapter shows Thunderstrike. GodMod also avoids these casts when they target an ally.
- **Added Heavensward quest radar.** See live cast cues in A Flare for the Dramatic, In Her Defense, Appetite for Destruction, The Ballad of Oblivion, Fire and Blood, and Our Answer.
- **Added Stormblood quest radar.** See live cast cues in The Mongrel and the Knight, Release the Hounds, Matsuba Mayhem, Stained in Scarlet, Nightkin, and The Crimson Duelist.
- **Added Stormblood quest targeting.** Eligible Void Cracks, Old Guard bowmen, the Binding Chain, and the final-wave barber gain initial priority in their respective quests. Void Call, Earth Crusher, and Bronze Link also show timed warnings.
- **Added Endwalker quest radar.** Ever March Heavensward, The Gift of Mercy, Laid to Rest, and When It Rains show live cast cues. Forlorn Glory shows a shelter countdown.
- **Added A Path Unveiled radar and interrupt hints.** Mortal Crush shows a fading cone and interrupt guidance. GodMod also avoids the cone when it targets Kan-E-Senna.

## 3.2.8.3 - 2026-11-23 - Binding and Second Coil radar

- **Added Binding Coil Turn 3 radar.** Dreadguard's Gust shows a fading circle on the affected floor.
- **Added Second Coil Turn 4 radar.** Dalamud Spawn's Earthen Heart shows fading circles in Normal and Savage.

## 3.2.8.2 - 2026-11-23 - Coil of Bahamut radar

- **Added Second Coil Turn 2 radar.** Melusine's Circle Blade shows a fading circle.
- **Added Final Coil Turn 1 radar.** Imdugud's Spike Flail shows a fading cone.
- **Added Final Coil Turn 2 radar.** Security Nodes show fading warnings for Auto-cannons and Self-detonate.
- **Added Final Coil Turn 3 radar.** Phoenix-Egi's Scorched Pinion shows a fading line to its cast destination.
- **Added Final Coil Turn 4 radar.** Bahamut Prime's Megaflare Dive shows a fading line.

## 3.2.8.1 - 2026-11-23 - Extreme Weapon trial radar

- **Added Cinder Drift (Extreme) radar.** Ruby Ray and the Ruby Bits' Magitek Rays show fading lines.
- **Added Castrum Marinum (Extreme) radar.** Both Expire casts show a fading circle at the live cast location.
- **Added The Cloud Deck (Extreme) radar.** The Articulated Bits' Aetherial Bullets show fading lines.

## 3.2.8.0 - 2026-11-23 - Shadowbringers Savage raid coverage

- **Added Eden's Verse: Iconoclasm (Savage) radar.** The circular Strength in Numbers cast shows a fading danger zone around Idolatry.
- **Added Eden's Promise: Umbra (Savage) radar.** Full-perimeter Particle Beam shows the donut and its safe center.
- **Added Eden's Promise: Anamorphosis (Savage) radar.** All three Fatebreaker Burnt Strike casts show fading lines from the live cast position and direction.

## 3.2.7.0 - 2026-11-22 - A Realm Reborn Extreme trial coverage

- **Added Thornmarch (Extreme) radar.** Good King Moggle Mog XII's Mog Creation shows a fading line.
- **Added The Whorleater (Extreme) radar.** Grand Fall shows fading circles at the live cast locations.
- **Added The Striking Tree (Extreme) radar.** Ramuh's Thunderspark shows a fading circle.
- **Added The Akh Afah Amphitheatre (Extreme) radar.** Glacier Bash shows Shiva's facing and a fading countdown.

## 3.2.6.0 - 2026-11-22 - Dawntrail quest battle coverage

- **Added Dawntrail quest battle radar.** A Rush of Cold Wind shows Harping Aether lines, and Clotted Crime shows Bilateral Ray lines. Where We Call Home shows Greater Behemoth's Electrostatic Trouncing cone on BossModReborn.
- **Added Heavensward dungeon radar.** Neverreap shows Vanu Stripe, Hullbreaker Isle (Hard) shows Overpower and Dead or Alive, and Sohm Al (Hard) shows Tail Swing and Fireball.

## 3.2.5.0 - 2026-11-22 - Heavensward treasure hunt coverage

- **Added The Aquapolis radar.** Arges's 100-tonze Swing shows a circle that fades toward the live cast deadline.
- **Added The Final Day (Normal) radar.** The Endsinger's center Elenchos line and Epigonoi circles fade toward impact.

## 3.2.4.0 - 2026-11-22 - ARR dungeon coverage

- **Added Halatali (Hard) radar.** On BossModReborn, Pyracmon's 100-tonze Swing shows a fading circle at the live cast location. GodMod uses its native cast radar.
- **Added The Stone Vigil (Hard) radar.** Gorynich's Swinge shows its cast facing and a fading countdown. This completes the ARR dungeon coverage rows.

## 3.2.3.0 - 2026-11-22 - Stormblood dungeon coverage

- **Added The Fractal Continuum (Hard) radar.** Shows The Ultima Warrior's Citadel Buster line and the Servomechanical Minotaur's 128-tonze Swing circle.
- **Added The Swallow's Compass radar.** Shows both of Daidarabotchi's Greater Palm casts at their live positions and angles.
- **Added The Temple of the Fist radar.** Shows Coeurl Sruti's Radial Blaster circle and fills the last Stormblood dungeon radar gap.
- **Added Eden's Promise: Litany (Savage) radar.** Shows the 16-yalm Throne of Shadow circle as Shadowkeeper's cast approaches impact.

## 3.2.2.0 - 2026-11-22 - Endwalker Variant and Criterion coverage

- **Added Aloalo Island radar.** On BossModReborn, Quaqua's Violet Storm shows its cone and fades toward impact. This fills the last radar gap in the Endwalker Variant and Criterion coverage list.
- **Added Anabaseios Normal radar.** The Tenth Circle shows Pandaemoniac Ray, the Eleventh Circle shows Divisive Ruling, and the Twelfth Circle shows Ray of Light and Parthenos.
- **Added Normal Weapon trial radar.** Cinder Drift shows Ruby Ray, Spike of Flame, Ravensflight, Bradamante, Ravensclaw, and Burst. Castrum Marinum shows beam and blade attacks, plus a Drop-Down countdown and knockback arrow that accounts for immunity. The Cloud Deck shows six cast warnings, including both Auri Cyclone variants.
- **Added Innocence and Hades Extreme radar.** Shadowreaver shows a raidwide circle and countdown. Shadow Stream shows its line at the live cast position and facing.
- **Added Savage raid warnings.** Deltascape V1.0 shows Clamp and two knockback countdowns. Deltascape V2.0 warns for Death's Gaze, Earthquake, Gravitational Wave, and Evilsphere. Eden's Verse: Furor shows Meteor Strike, and Eden's Promise: Eternity shows Maleficium.
- **Added Great Hunt Normal guidance.** Rathalos and the Steppe Yamaa show timed cast and rush warnings. The radar also shows Garula cover, Fireball stacks, and lingering fire.
- **Added quest battle radar.** Twenty-two A Realm Reborn quest battles show timed warnings, including True Grit in Spirithold Broken, Blizzard II in Nouveau Riche, and Tortoise Stomp in Pride and Duty.
- **Added Blighted Bouquet radar.** Both Second Coil Turn 1 difficulties mark Rafflesia and show a countdown alongside the existing stillness warning.

## 3.2.1.0 - 2026-11-22 - ARR guildhest coverage

- **Added timed radar for eleven ARR guildhests.** Cast warnings fade toward the live deadline in Basic Training: Enemy Parties, Under the Armor, Basic Training: Enemy Strongholds, Hero on the Half Shell, Stinging Back, All's Well that Ends in the Well, Flicking Sticks and Taking Names, More than a Feeler, Shadow and Claw, Ward Up, and Solemn Trinity.
- **Added objective guidance** for All's Well that Ends in the Well, Flicking Sticks and Taking Names, More than a Feeler, Shadow and Claw, Stinging Back, Ward Up, and Solemn Trinity.
- **Updated initial target priorities.** Stinging Back prioritizes nearby healers already fighting the party, Ward Up prioritizes the engaged Hollow Gargoyle, and Solemn Trinity prioritizes nearby enemies attacking the Allagan artifacts.

## 3.2.0.114 - 2026-11-22 - Startup font fix

- **Fixed GMC startup.** The encounter browser no longer fails over an unused font character on Linux and Wine.

## 3.2.0.113 - 2026-11-22 - Linux UI fonts

- **Fixed encounter browser fonts on Linux and Wine.** GMC loads its bundled fonts from the installed plugin directory.

## 3.2.0.112 - 2026-11-22 - Amdapor Keep (Hard) radar

- **Added Hall of Sorrow radar in Amdapor Keep (Hard).** Anchag's ground circle fades toward the live cast deadline on BossModReborn and GodMod.

## 3.2.0.111 - 2026-11-22 - Copperbell Mines and Qarn (Hard) radar

- **Added Power Attack radar in Copperbell Mines (Hard).** Ouranos's ground circle fades toward its live cast deadline on both backends.
- **Added 3,000 Needles radar in The Sunken Temple of Qarn (Hard).** Sabotender Emperatriz's ground circle follows the live cast location and deadline on both backends.

## 3.2.0.110 - 2026-11-22 - Wanderer's Palace (Hard) radar

- **Added Tyrannic Blare radar in The Wanderer's Palace (Hard).** Manxome Molaa Ja Ja's cone fades toward its live cast deadline on BossModReborn and GodMod.

## 3.2.0.109 - 2026-11-22 - Normal Sephirot radar

- **Added Yesod radar in Containment Bay S1T7 (Normal).** Each late-phase circle fades toward its live cast deadline on BossModReborn and GodMod.

## 3.2.0.108 - 2026-11-22 - Pharos Sirius (Hard) radar

- **Added 10-tonze Swing radar in Pharos Sirius (Hard).** Construct 8's circle fades toward the live cast deadline on both backends.

## 3.2.0.107 - 2026-11-22 - Blighted Bouquet stillness

- **Added Blighted Bouquet handling in Second Coil of Bahamut Turn 1 (Normal and Savage).** A live countdown warns players to stop moving and attacking, and supported native AI holds still through the cast.

## 3.2.0.106 - 2026-11-22 - Savage Second Coil radar

- **Added Circle Blade radar in Second Coil of Bahamut (Savage) Turn 2.** Lamia Deathdancer's circle fades toward the cast deadline on both backends.

## 3.2.0.105 - 2026-11-22 - Lightless World cover

- **Fixed Lightless World in The Unmaking (Normal).** On BossModReborn, Zero's cover stays visible and guides movement through the final hit.

## 3.2.0.104 - 2026-11-22 - Tyrant Explosion lines

- **Added fading radar and avoidance in AAC Heavyweight M3 (Normal).** Sword Quiver's orthogonal lines and the Great Wall of Fire follow-up use their live cast timings on both backends.

## 3.2.0.103 - 2026-11-22 - Cuff of the Father radar

- **Added radar in Alexander - The Cuff of the Father (Normal).** See live bomb blast areas and fading Blitzstrahl circles on both backends.

## 3.2.0.102 - 2026-11-22 - Phantom Train Savage radar

- **Added Phantom Train radar in Sigmascape V1.0 (Savage).** All in the Mind shows its knockback area. Diabolic Light marks each drop point with its own countdown.

## 3.2.0.101 - 2026-11-22 - Ribbit in Deltascape V3.0 Savage

- **Added Ribbit radar in Deltascape V3.0 (Savage).** The frontal cone uses Halicarnassus's live cast timer and facing on both backends.
- **Fixed Ribbit avoidance on GodMod.** Movement uses the same 150-degree cone as the radar.

## 3.2.0.100 - 2026-11-22 - Demonic Stone in Sigmascape V2.0 Savage

- **Added Demonic Stone radar in Sigmascape V2.0 (Savage).** Each ground circle fades using its own cast timer on BossModReborn and GodMod.

## 3.2.0.99 - 2026-11-22 - Shock Strike in Fulmination Savage

- **Added Shock Strike radar in Eden's Verse: Fulmination (Savage).** Each active ground circle fades using its own cast timer on BossModReborn and GodMod.

## 3.2.0.98 - 2026-11-22 - Eden's Flare in Resurrection Savage

- **Added Eden's Flare radar in Eden's Gate: Resurrection (Savage).** The donut shows its five-yalm safe center and fades using the live cast timer.
- **Fixed Eden's Flare avoidance on GodMod.** Movement hints use the five-yalm safe center.

## 3.2.0.97 - 2026-11-22 - Sophia Normal Quasar warning

- **Added a Quasar tilt warning in Containment Bay P1T6 (Normal).** The off-platform Quasar cast shows a countdown on both backends.

## 3.2.0.96 - 2026-11-22 - Annoy the Void radar timing

- **Added timed radar outlines in Annoy the Void on GodMod.** Condemnation and Overtone Shriek brighten as their casts resolve.

## 3.2.0.95 - 2026-11-22 - Bozja Hard Beak warning

- **Added a personal Hard Beak countdown in The Shadow of Death's Hand.** It appears when a Tamed Carrion Crow targets you, on both backends.

## 3.2.0.94 - 2026-11-22 - The Rematch Fire II warning

- **Added a personal Fire II countdown in The Rematch on GodMod.** The warning appears while Gigirya or Humility of the Alacran casts Fire II on you.

## 3.2.0.93 - 2026-11-22 - Refurbisher 0 Savage radar

- **Added Scrapline radar for Refurbisher 0 (Savage).** The full 270-degree outline fades in as the cast resolves.

## 3.2.0.92 - 2026-11-22 - Zurvan Normal radar and platform guidance

- **Added Zurvan Normal radar.** Shows fading telegraphs for Flare Star, Southern Cross, Wave Cannon, Comet, and both Twin Spirit charges.
- **Added falling-platform guidance.** Warns when a quarter is about to fall and routes around known collapsed quarters during the opening.
- **Added live Ciclicle and Meteor callouts.** Shows the donut warning and tells you when to destroy Execrated Wit.

## 3.2.0.91 - 2026-11-21 - Sophia Normal radar

- **Added Sophia Normal radar.** Shows fading telegraphs for Quasar, Thunder II, Aero III, Onrush, and Barbelo Light Dew.
- **Added Sophia Normal cast warnings.** Shows live countdowns for Thunder III, Divine Spark, and Cloudy Heavens.

## 3.2.0.90 - 2026-11-21 - Omega Savage guidance

- **Updated Exdeath (Savage).** Grand Cross Alpha tells you to move to the center before Hysteria.
- **Updated Chaos (Savage).** Knock Down marks your pair's clock position for Fire or north-row spot for Earth.

## 3.2.0.89 - 2026-11-21 - Guardian (Savage)

- **Updated Guardian (Savage).** When you carry Aether Rot, hints name the selected recipient and the radar marks their position.

## 3.2.0.88 - 2026-11-21 - Encounter source maintenance

- **Updated Omega Savage source organization.** Halicarnassus, Chadarnook, and Guardian now use encounter-named source files.

## 3.2.0.87 - 2026-11-21 - Encounter source maintenance

- **Updated encounter source organization.** Pandaemonium (Savage) and Voidwalker (Savage) now use encounter-named source files.

## 3.2.0.86 - 2026-11-21 - Encounter source maintenance

- **Updated encounter source organization.** Knave of Hearts, False Idol, Necron (Extreme), and Doomtrain (Extreme) each use one encounter-named source file.

## 3.2.0.85 - 2026-11-21 - Sephirot opening phase

- **Added Sephirot's opening phase in Containment Bay S1T7 (Normal).** Ein appears on the radar, fades on the live cast clock, and supplies movement hints. The encounter stays active through the add intermission until the opening actor leaves.

### Upcoming

- The later Sephirot phase, the other Normal Containment Bay trials, and the opening Gilgamesh duel remain under review.

## 3.2.0.84 - 2026-11-21 - Trial and alliance encounter updates

- **Added The Chrysalis.** Shows timed attacks and orb guidance, and switches to the Aetherial Tear during the meteor phase.
- **Added The Dragon's Neck.** Shows timed attacks, Severe Snort landing guidance, and Snortsault countdown and pulse warnings.
- **Added final Gilgamesh in Battle on the Big Bridge.** Shows timed warnings and movement hints for Whirlwind Slash, Bitter End, and Pradamante on the final platform.
- **Fixed Phlegethon's Abyssal Slash avoidance.** Movement hints now follow the same live attack shapes and timing as the radar.
- **Fixed Cloud of Darkness's Feint Particle Beam on BossModReborn.** Corrected the opening and follow-up circles, hit timing, and chase length.
- **Updated Phlegethon, Amon, and the Five-headed Dragon.** Their source filenames now match the encounters they support.

### Upcoming

- Additional trial coverage is under review for the opening Gilgamesh duel and the Normal Containment Bay fights.

## 3.2.0.83 - 2026-11-21 - Encounter maintenance

- **Updated Savage Phantom Train.** Its deck geometry and mechanic logic now share the encounter file.
- **Updated Ifrit Normal.** Its existing source file now uses the encounter name.

## 3.2.0.82 - 2026-11-21 - Trial encounter maintenance

- **Updated Ifrit Hard, Garuda Normal, Titan Hard, and Tsukuyomi Normal.** Their source filenames now match the encounters they support.

## 3.2.0.81 - 2026-11-21 - Encounter maintenance

- **Updated Themis (Savage), Hesperos phase one (Savage), Guardian of Eorzea, and Tactical Planning.** Their existing source files now use the encounter names.

## 3.2.0.80 - 2026-11-21 - Alliance raid maintenance

- **Updated Cuchulainn and Xun Zi and Meng Zi.** The existing source files now use their encounter names.

## 3.2.0.79 - 2026-11-21 - Alliance raid maintenance

- **Updated Aglaia and the Puppets' Bunker.** The existing mechanics files use the names of their six encounters.

## 3.2.0.78 - 2026-11-21 - Raid encounter maintenance

- **Updated Normal Omega, Savage Chaos, Savage Midgardsormr, The Cuff of the Father, and Living Liquid.** Each fight keeps its existing mechanics together in one encounter file.
- **Updated Savage Kefka.** Kefka and God Kefka now have separate encounter files, with Celestriad grouped under God Kefka.

## 3.2.0.77 - 2026-11-21 - Normal raid maintenance

- **Updated Catastrophe, Midgardsormr, and Omega-M and Omega-F in Normal raids.** Each fight keeps its existing mechanics together in one encounter file.

## 3.2.0.76 - 2026-11-21 - Trial encounter maintenance

- **Updated Zodiark Extreme, Barbariccia Extreme, Zeromus Extreme, and Memoria Misera (Extreme).** Each fight keeps its existing mechanics together in one encounter file.

## 3.2.0.75 - 2026-11-21 - Encounter maintenance

- **Updated Seiryu Extreme and Cloud of Darkness (Chaotic).** Each encounter keeps its existing mechanics together in one source file.

## 3.2.0.74 - 2026-11-21 - Encounter maintenance

- **Updated Omega-M and Omega-F, Final Omega, Hydaelyn Extreme, and Endsinger Extreme.** The existing mechanics are grouped by encounter, with separate files for the two Omega fights.

## 3.2.0.73 - 2026-11-21 - Encounter maintenance

- **Updated Hephaistos phase two, Pallas Athena phase two, Innocence Extreme, and Sugar Riot.** Each encounter keeps its existing mechanics together in one source file.

## 3.2.0.72 - 2026-11-21 - Raid encounter maintenance

- **Updated Hippokampos, Proto-Carbuncle, Hephaistos phase one, Savage Titan, and Heavy Artillery Unit.** Each encounter keeps its existing mechanics together in one source file.

## 3.2.0.71 - 2026-11-21 - Raid encounter maintenance

- **Updated Erichthonios, Phoinix, Hesperos phase two, and Savage Voidwalker.** The existing mechanics for each encounter now share one encounter file.

## 3.2.0.70 - 2026-11-21 - Encounter maintenance

- **Updated Hegemone, Agdistis, and Walking Fortress.** Each fight keeps its existing mechanics together in one encounter file.

## 3.2.0.69 - 2026-11-21 - Alliance encounter maintenance

- **Updated Oschon, Althyk and Nymeia, and Red Girl.** Each fight keeps its existing mechanics together in its own encounter file.

## 3.2.0.68 - 2026-11-21 - Thaleia encounter maintenance

- **Updated Thaliak, Llymlaen, and Eulogia.** Each fight keeps its existing mechanics together in its own encounter file.

## 3.2.0.67 - 2026-11-21 - Alliance encounter maintenance

- **Updated Byregot, Halone, and Menphina.** Each fight keeps its existing mechanics together in its own encounter file.

## 3.2.0.66 - 2026-11-21 - Nophica maintenance

- **Updated Nophica in Euphrosyne.** The existing encounter mechanics now share one source file.

## 3.2.0.65 - 2026-11-21 - Encounter maintenance

- **Updated encounter maintenance for Kokytos, Belias, and Yiazmat.** Each fight now keeps its existing mechanics together in its encounter file.

## 3.2.0.64 - 2026-11-21 - Flameviper radar

- **Updated Flameviper in Abyssos: The Eighth Circle (Normal).** The line fill for nearby players becomes clearer as the cast approaches resolution.

## 3.2.0.63 - 2026-11-21 - Heaven-on-High Tornado

- **Updated Heaven-on-High on GodMod.** On floors 21-25, Tornado shows a knockback countdown when you are inside its circle.

## 3.2.0.62 - 2026-11-21 - Heaven-on-High Helm Crack

- **Updated Heaven-on-High on GodMod.** Helm Crack shows a fading stack outline around the marked player. The hit can still be taken solo.

## 3.2.0.61 - 2026-11-21 - Heaven-on-High Water III

- **Updated Heaven-on-High on GodMod.** Water III's fading circle follows the marked player, and AI steers nearby party members clear.

## 3.2.0.60 - 2026-11-21 - Palace of the Dead Chirp avoidance

- **Updated Palace of the Dead on GodMod.** On floors 21–29, Chirp's radar circle becomes clearer as the cast nears resolution, and AI avoids it on the cast's floor.

## 3.2.0.59 - 2026-11-20 - Angra Mainyu gaze avoidance

- **Fixed automated gaze avoidance in The World of Darkness.** BossModReborn AI now turns away from Angra Mainyu's helper during Mortal Gaze.

## 3.2.0.58 - 2026-11-20 - Automatic target handoff

- **Fixed automatic target handoff on BossModReborn.** Active AI can select the next eligible enemy and restore its assigned rotation after its previous target dies.
- **Updated targeting compatibility.** GMC checks the loaded action dispatch and auto-attack paths for compatibility.

## 3.2.0.57 - 2026-11-20 - Battle in the Big Keep radar

- **Updated the Battle in the Big Keep radar.** Missile spread outlines become more visible as the cast approaches resolution.

## 3.2.0.56 - 2026-11-20 - Backend compatibility

- **Updated BossModReborn targeting compatibility.** GMC checks the native targeting and action methods it uses so compatible updates can keep automatic target handoff.
- **Updated alliance raid compatibility.** The Byregot, Azeyma and Nophica continuations use the loaded encounter graph and callbacks to check compatibility.

## 3.2.0.55 - 2026-11-20 - Company of Stone radar

- **Updated the Company of Stone radar.** Knuckle Crusher telegraphs become more visible as each cast approaches resolution.

## 3.2.0.54 - 2026-11-20 - Illuminati Commander radar

- **Updated the Illuminati Commander radar.** Bomb Toss and Hot Cross Burst become more visible as their casts approach resolution.

## 3.2.0.53 - 2026-11-20 - Liquid Flame and Magitek Vangob radar

- **Updated Liquid Flame’s radar.** Sea of Flames fades with its cast timing, and nearby players can see the Slosh lane.
- **Updated Magitek Vangob’s radar.** Drill Cannons and Oversurge stand out as their casts approach resolution.

## 3.2.0.52 - 2026-11-20 - Hells’ Lid radar fades

- **Updated Otake-maru and Kamaitachi’s radars.** Eight cast telegraphs become more visible as the attacks approach resolution.

## 3.2.0.51 - 2026-11-20 - Kugane Castle radar fades

- **Updated Zuiko-maru and Dojun-maru’s radars.** Clearout, Harakiri, Juji Shuriken, the clone’s Juji Shuriken, and Tatami Gaeshi become more visible as their casts approach resolution.

## 3.2.0.50 - 2026-11-20 - Yojimbo radar fades

- **Updated Yojimbo’s radar in Kugane Castle.** Iai-Giri, Daigoro’s charge, Fragility, and Dragonfire become more visible as their casts approach resolution.

## 3.2.0.49 - 2026-11-20 - Altar Manticore radar fades

- **Updated Altar Manticore radar.** Fireball, Wild Charge, Tail Smash, and Searing Sigh are emphasized as their casts approach resolution.

## 3.2.0.48 - 2026-11-20 - Palace of the Dead

- **Fixed Sucker avoidance on GodMod.** The Palace of the Dead movement hint uses the cast's floor, so a cast on another level no longer blocks the player's floor.

## 3.2.0.47 - 2026-11-20 - Radar fades and Hermes movement

- **Updated radar fades.** Heavenly Strike in Byakko Unreal and the Gale Sphere, side Flamerake, and Chasmic Nails waves in the normal Golbez, Rubicante, and Zeromus trials now fade based on cast timing.
- **Fixed Hermes movement in Ktisis Hyperboreia.** True Aero IV keeps the later lane previews on radar while movement follows the native wave order.
- **Added a public duty coverage list.** Browse module, radar, and movement-hint availability by duty. [Duty coverage](https://github.com/McVaxius/BMRVariantLoader-Public/blob/main/DUTY-COVERAGE.md)

## 3.2.0.46 - 2026-11-20 - Encounter movement coverage

- **Added automated avoidance to recent encounter radars.** AI now uses the hazards shown by GMC when the native tracker misses them, including extra True Aero IV lanes, overlapping Burst and Void Matter circles, and Altar Chimera’s Pluck and Prune.
- **Added Tsukuyomi bait movement on BossModReborn.** The marked player aims Torment Unto Death away from the party while other players avoid the cone.
- **Added fading radar circles and avoidance on GodMod.** See Sucker in Palace of the Dead and Bombination in Eureka Orthos. Seiryu Unreal also avoids other players’ Serpent Descending spreads.

## 3.2.0.45 - 2026-11-20 - Altar Manticore and Daring Devils

- **Added Altar Manticore coverage in the Shifting Altars of Uznair.** The radar tracks Fireball, Wild Charge, Tail Smash and the Syrictas’ Searing Sigh, with cast warnings for Deadly Hold and Volcanic Howl.
- **Added raidwide warnings in AAC Heavyweight M2 (Normal).** Firesnaking and Watersnaking show a countdown while either cast is active.

## 3.2.0.44 - 2026-11-20 - Hermes and Fire II warnings

- **Added True Aero IV previews in Ktisis Hyperboreia.** Hermes’s radar outlines the later active lanes while the native radar shows the current wave.
- **Added a personal Fire II warning on GodMod.** In Oh Captain, My Captain, the targeted player sees a countdown during Ser Baron’s cast.

## 3.2.0.43 - 2026-11-20 - Xelphatol

- **Added Nuzal Hueloc’s Long Burst warning in Xelphatol.** The targeted player sees a countdown during the cast.

## 3.2.0.42 - 2026-11-20 - Void Ark and Castrum Meridianum

- **Added Sawtooth’s Mucus Spray warning in the Void Ark.** The countdown warns players to avoid the ring around Sawtooth.
- **Added Livia’s boosted Artificial Plasma warning in Castrum Meridianum.** The raidwide countdown follows the live cast.

## 3.2.0.41 - 2026-11-20 - Aiatar and Wicked Thunder

- **Fixed Burst coverage in Brayflox’s Longstop.** Aiatar’s radar shows all active Burst circles when the native display would hide some.
- **Added a Sunrise tower failure warning.** In AAC Light-heavyweight M4 (Savage), the raidwide countdown appears when a missed tower starts its explosion cast.

## 3.2.0.40 - 2026-11-20 - Encounter warnings

- **Fixed Void Matter coverage in Dzemael Darkhold.** The All-seeing Eye radar shows the seventh Void Matter circle when all seven are casting.
- **Added Angra Mainyu’s helper gaze warning on BossModReborn.** The World of Darkness radar marks the Mortal Gaze source so players know what to look away from.
- **Added Innocence’s Realmrazer warning on BossModReborn.** The Crown of the Immaculate shows a raidwide countdown during the cast.

## 3.2.0.39 - 2026-11-20 - Kugane Castle

- **Added Yojimbo coverage in Kugane Castle.** The encounter radar shows Iai-Giri, Daigoro’s charge, Fragility, and Dragonfire. It warns for Metta-Giri and reminds players to collect gold before Zanmato.

## 3.2.0.38 - 2026-11-20 - Snowcloak Elbow Drop radar

- **Fixed Snowcloak Elbow Drop placement on BossModReborn.** Bateleur’s radar shows casts it owns. The zone radar keeps the warnings for separate trash.
- **Organized two dungeon approach files.** Carpet Bomb and Aether Detonation are in the Baelsar’s Wall approach and Pharos Sirius crystal traversal files.

## 3.2.0.37 - 2026-11-20 - Encounter source organization

- **Organized replay-backed encounter files.** Moved warnings into encounter-named files and combined the Snowcloak trash code for both backends.

## 3.2.0.36 - 2026-11-20 - Guildhest radar coverage

- **Added Annoy the Void coverage.** Follow the blue-flame objective and watch for Buso’s Condemnation and the Void Hounds’ Overtone Shriek.
- **Fixed the Long Live the Queen radar on BossModReborn.** It displays Detonator and Self-destruct, including bombs still casting after the Queen dies.

## 3.2.0.35 - 2026-11-20 - Guildhest radar and Garuda Hard

- **Added a Long Live the Queen radar.** Follow the guildhest from its opening enemies through the Bomb Queen and the remaining Self-destruct casts.
- **Fixed Garuda Hard’s module rating.** The monolith warning preserves the native Verified rating.

## 3.2.0.34 - 2026-11-20 - Encounter browser names

- **Fixed encounter names when duty data is unavailable.** Warnings attached to native bosses show the owning encounter in the module browser.

## 3.2.0.33 - 2026-11-20 - Savage add countdowns

- **Added a Forlorn Stone countdown.** AAC Cruiserweight M4 (Savage) warns while the Wolf of Stone casts during Tactical Pack.
- **Added a Barbed Burst countdown.** AAC Heavyweight M1 (Savage) warns while a Fatal Flail casts its raidwide.

## 3.2.0.32 - 2026-11-20 - Mouser landing radar

- **Fixed the final Mouser landing warning.** In AAC Light-heavyweight M1 (Savage), the radar keeps the last landing tile visible until the impact.

## 3.2.0.31 - 2026-11-20 - Raid, trial and dungeon countdowns

- **Added an Explosive Rain countdown.** AAC Light-heavyweight M3 warns of the outer ring when the live outer cast follows the inner ring without a matching middle cast.
- **Added a Splattershed countdown.** AAC Heavyweight M4 warns during Lindwurm's previously uncovered Splattershed cast.
- **Added a Mortal Flame countdown.** The Grand Cosmos warns when a Mortal Flame cast targets you, before the existing furniture guidance applies.
- **Added an Explosion countdown.** The Porta Decumana warns of incoming Explosion damage during Ultima Weapon's phase.
- **Added a Self-destruct countdown.** The Unmaking (Extreme) warns when an Aggressive Shadow starts its raidwide cast.

## 3.2.0.30 - 2026-11-20 - Arcadion raid warnings

- **Fixed the Heart Struck radar.** AAC Light-heavyweight M2 shows every active Heart Struck circle, including casts beyond the original eight-circle limit.
- **Added a Wicked Hypercannon countdown.** AAC Light-heavyweight M4 warns before the repeated party damage starts.

## 3.2.0.29 - 2026-11-20 - Eureka Orthos and trial warnings

- **Added a Wild Horn countdown on GodMod.** It appears when Wild Horn targets you on floors 1–9 and the native Eureka Orthos floor module is active.
- **Added a Soul Overflow countdown.** Everkeep warns before Zoraal Ja's first-phase raidwide.
- **Added an Aethertithe warning.** The Minstrel's Ballad: Sphene's Burden warns until the first raidwide pulse lands.
- **Fixed Steeltail Thrust's radar timing.** The Windward Wilds (Extreme) keeps the line visible until the matching follow-up cast resolves.

## 3.2.0.28 - 2026-11-20 - Strayborough, Troia and Interphos warnings

- **Added a Terrifying Glance warning.** The Strayborough Deadwalk radar shows the Stray Dolls' cone before the final boss.
- **Added an Evil Phlegm countdown on GodMod.** Troia warns within range when its native zone is active and has no radar arena.
- **Added a Royal Banishment warning on BossModReborn.** The Interphos shows the multi-hit raidwide and updates as the hits land.

## 3.2.0.27 - 2026-11-20 - Tender Valley and Orthos floor 60 warnings

- **Added a Tectonic Shift warning.** The Tender Valley radar shows the altar cast area before Yok Huy Attestant enters combat.
- **Added a Thundercall countdown.** Eureka Orthos warns for the Servomechanical Minotaur 16 raidwide on floor 60.
- **Added a Deep Dungeons browser category.** The new Orthos entry is grouped by its native content type.

## 3.2.0.26 - 2026-11-20 - Vanguard, Cenote and Eureka Orthos warnings

- **Added an Electrobeam warning on BossModReborn.** Vanguard shows the early turret beams before Protector.
- **Added a Pyreburst impact warning.** Cenote Ja Ja Gural shows when the raidwide has finished casting and its impact is still pending.
- **Added Headspin and Bombination countdowns on GodMod.** They appear within range when the corresponding native Eureka Orthos floor module is active. Headspin uses text when the native radar arena is unavailable.

## 3.2.0.25 - 2026-11-20 - Dungeon and treasure duty warnings

- **Added an Electromagnetism countdown.** The Burn warns when the cast targets you.
- **Added a Magitek Claw countdown.** Paglth'an warns when a Telotek Predator targets you during Magitek Fortress.
- **Added a No Future approach warning.** The Dead Ends radar marks the cast area before the Peacekeeper fight.
- **Added a Brewing Storm countdown.** The Dungeons of Lyhe Ghiah warns when the cast targets a party member.
- **Added an Orogenic Storm warning.** The Excitatron 6000 radar marks the cast area before Lucky Face.

## 3.2.0.24 - 2026-11-20 - Uznair canal radars

- **Added a Raucous Scritch warning.** The Lost Canals of Uznair shows Abharamu's cast cone on both backends.
- **Added a Double Smash warning.** The Hidden Canals of Uznair shows Canal Dhara's cast cone on both backends.

## 3.2.0.23 - 2026-11-20 - Encounter categories and Palace of the Dead warnings

- **Fixed encounter browser categories.** Shifting Altars of Uznair appears under Treasure Hunt, and raid zones appear under their proper series on both backends.
- **Added Palace of the Dead warnings on GodMod.** Chirp, Sucker, and Paralyze III show countdowns when the corresponding native floor module is active.

## 3.2.0.22 - 2026-11-20 - Holminster Switch radar

- **Added a Saintscreen warning.** Holminster Switch now draws Forgiven Folly's cast area on both backends.

## 3.2.0.21 - 2026-11-20 - Seiryu knockback warning

- **Added a Strength of Spirit countdown.** The Wreath of Snakes now warns before Seiryu's knockback on both backends.

## 3.2.0.20 - 2026-11-20 - Suzaku Extreme and Heaven-on-High warnings

- **Added an Ashes to Ashes countdown.** Hells' Kier (Extreme) now warns when a Scarlet Lady begins the cast on either backend.
- **Added a Water III countdown on GodMod.** The targeted player sees the warning when the native Heaven-on-High floors 11–20 module is active.

## 3.2.0.19 - 2026-11-20 - Hells' Kier plume warning

- **Added a Wing and a Prayer warning.** When native Suzaku is active in Hells' Kier normal, the radar draws the Scarlet Plumes' cast areas on both backends.

## 3.2.0.18 - 2026-11-20 - Shifting Altars of Uznair radar

- **Added a Pluck and Prune warning.** The Shifting Altars of Uznair radar draws the altar egg's area during the Chimera encounter on both backends.

## 3.2.0.17 - 2026-11-20 - Helm Crack warning on GodMod

- **Added a Helm Crack warning on GodMod.** When the native Heaven-on-High floors 31–40 module is active, the player targeted by Helm Crack sees a countdown.

## 3.2.0.16 - 2026-11-20 - Plasma Release warning on GodMod

- **Added a Plasma Release warning on GodMod.** Securing the Locks shows a countdown when Svara is casting and you are in range.

## 3.2.0.15 - 2026-11-19 - Snowcloak warning on GodMod

- **Added a Strident Scream warning on GodMod.** Snowcloak shows a countdown when a Dove Aevis is casting and you are in range.

## 3.2.0.14 - 2026-11-19 - Encounter browser categories

- **Fixed encounter browser categories.** Duties use their correct categories when BossModReborn or GodMod uses shared game data.

## 3.2.0.13 - 2026-11-19 - Garuda Hard and Immortal Flame radar cues

- **Added an Immortal Flame warning.** A Spectacle for the Ages now shows a raidwide cast countdown on both backends.
- **Added pillar spacing guidance in The Howling Eye (Hard).** The radar outlines the space to leave around Garuda's surviving monoliths on both backends.

## 3.2.0.12 - 2026-11-19 - Whorleater Darkness radar

- **Added a Whorleater (Hard) radar cue.** Wavetooth Sahagin’s Darkness cone now appears during the cast on both backends.

## 3.2.0.11 - 2026-11-19 - Snowcloak radar cues

- **Added a Snowcloak Yeti warning.** Updrift now shows a raidwide cast countdown on both backends.
- **Added Snowcloak trash radar cues on BossModReborn.** See selected cast areas and an in-range countdown for Strident Scream.

## 3.2.0.10 - 2026-11-19 - The Sunken Temple of Qarn radar

- **Added Qarn trash radar cues on BossModReborn.** See Darkness, Caudal Swipe and Malice in the Sunken Temple of Qarn.

## 3.2.0.9 - 2026-11-19 - Xelphatol and Labyrinth radar cues

- **Added a Xelphatol radar cue on BossModReborn.** Falling Rock now appears when the native Harpeia display is inactive.
- **Added Labyrinth of the Ancients radar cues on BossModReborn.** Dira’s Void Fire II and Vassago’s Desolation show their cast areas.

## 3.2.0.8 - 2026-11-19 - Encounter browser categories and radar cues

- **Fixed encounter browser categories.** Cast-only quest radars now appear under Solo Duties, and retired Unreal radars appear under Trials.
- **Added dungeon radar cues.** See selected casts in Ihuykatumu, Alexandria and Worqor Zormor, plus Glower in Origenics on BossModReborn.
- **Added a Skydeep Cenote warning.** Feather Ray’s Troublesome Tail now shows a raidwide countdown.
- **Added trial cues.** Guardian Resonance shows its ground circles in The Windward Wilds. BossModReborn adds a personal Holy Sword countdown in The Crown of the Immaculate.
- **Added BossModReborn raid warnings.** See The Parting Clouds in Eden’s Verse: Fulmination, Brutal Impact in Cruiserweight M3 and Ravenous Saber in Cruiserweight M4.

## 3.2.0.7 - 2026-11-19 - Replay-backed encounter warnings

- **Added alliance raid cues.** See Discordance in World of Darkness on BossModReborn, Bile Bombardment in Void Ark, and Cleansing Strike in Orbonne Monastery.
- **Added dungeon radar coverage.** Selected casts in Baelsar's Wall, Bardam's Mettle, Doma Castle, Sirensong Sea, The Qitana Ravel, Amaurot, Mt. Gulg, Anamnesis Anyder, and The Clyteum now have radar cues.
- **Added dungeon countdowns.** See Lionshead on BossModReborn in Baelsar's Wall, Homing Missile on BossModReborn in The Ghimlyt Dark, and the targeted Torpedo in The Drowned City of Skalla.
- **Added BossModReborn trial warnings.** See Titania's targeted Hard Swipe and Pummel and the alternate Torment unto Death cast in Castrum Fluminis.
- **Added a forced-movement countdown.** Mindjack: Right Face in Deltascape V3.0 now shows a preparation cue.

## 3.2.0.6 - 2026-11-19 - Quest and retired Unreal radars

- **Added solo quest battle radar cues.** Way Down in the Hole, The Face of Thal, On Holy Ground, Duty, Honor, Country, The Company You Keep, Tactical Planning, Over the Rails, Sinking Doesmaga, and Guardian of Eorzea.
- **Added four retired Unreal cast radars.** The Jade Stoa, Hells' Kier, The Wreath of Snakes, and Tsukuyomi's Pain.
- **Added BossModReborn dungeon cues.** See selected casts in Tam-Tara, Sastasha, Brayflox's Longstop, The Aurum Vale, Amdapor Keep, Castrum Meridianum, and Pharos Sirius.
- **Added dungeon warnings.** See Mythril Verge rescue timing, Batraal's Damage Up countdown, Kraken's Ink Blot and Ink Jet, and Mini Cannon falloff guidance.
- **Added trial and alliance raid cues.** See Garuda's Aerial Blast countdown and two of Phlegethon's Abyssal Slash sectors.
- **Removed duplicate quest radar overlays.** The native warnings cover Coming Clean, The Hunter's Legacy, Memory of Embers, and Dreams of a New Day.

## 3.2.0.5 - 2026-11-19 - Replay-backed encounter radars

- **Fixed Austerities of Flame targeting.** Autorotation prioritizes eligible Crimson Nails while they are active.
- **Added ARR trial radar coverage.** A Relic Reborn: The Chimera, The Striking Tree (Hard), The Akh Afah Amphitheatre (Hard), and Battle in the Big Keep.
- **Added Endwalker encounter radar coverage.** Abyssos: The Eighth Circle, Mount Ordeals, The Voidcast Dais, and The Abyssal Fracture.
- **Added BossModReborn dungeon radar cues.** See Blazing Trail in The Stone Vigil and traps and selected boss casts in Hullbreaker Isle.
- **Added Saint Mocianne's Arboretum (Hard) warnings.** The radar and text show selected active casts.
- **Improved existing duty cues.** See Graffias pollen, additional Firemane fireflow casts, Ifrit's Hellfire countdown, and Titan's attackable Granite Gaols.
- **Added Dawntrail dungeon cues.** See targeted spreads in The Underkeep and The Mistwake and a raidwide countdown in The Meso Terminal.
- **Added solo and guildhest radar coverage.** Coming Clean, The Hunter's Legacy, Memory of Embers, Dreams of a New Day, and Pulling Poison Posies.

## 3.2.0.4 - 2026-11-19 - BossModReborn compatibility

- **Fixed 1 HP targeting.** GMC's Finish low HP targets option now supports BossModReborn 7.5.8.6.

## 3.2.0.3 - 2026-11-19 - Maintenance

- **Maintenance release.** This update covers the existing Altius guidance in Memoria Misera.

## 3.2.0.2 - 2026-11-19 - GodMod shared presets

- **Updated shared presets.** When GMC is loaded with GodMod, GMC supplies the current suite defaults. Existing user presets keep priority.

## 3.2.0.1 - 2026-11-19 - Beastmaster saved presets

- **Fixed Beastmaster familiar setup.** Starting BossModReborn Follow uses the latest saved preset after a same-name edit, including when preparation began before Follow.

**In progress**

- Live verification of familiar selection, equipping and summoning.

## 3.2.0.0 - 2026-11-19 - Beastmaster Follow and Praetorium timing

- **Fixed Beastmaster familiar setup.** Starting Follow again checks familiar setup after any ongoing familiar combat ends.
- **Simplified Praetorium timing.** Gaius uses the standard cast counter for Veni Vidi Vici. Simultaneous hits still count as one wave where cooldown timing depends on it.

**In progress**

- Live verification of familiar selection, equipping and summoning.

## 3.1.5.44 - 2026-11-19 - Solo Beastmaster familiar selection

- **Fixed solo Beastmaster familiar selection.** Automatic selection now prioritizes unlocked Geshunpest for Life Siphon when Tempered Release is learned and enabled.

**In progress**

- Live verification of familiar selection, equipping and summoning.

## 3.1.5.43 - 2026-11-18 - Saved Beastmaster preset switching

- **Fixed regular Beastmaster familiar preparation.** Switching to a compatible saved stock Beastmaster preset during BossModReborn Follow now starts familiar preparation.

**In progress**

- Live verification of familiar selection, equipping and summoning.

## 3.1.5.42 - 2026-11-18 - Beastmaster notebook handoff

- **Fixed regular Beastmaster familiar preparation.** BossModReborn Follow can close its previous familiar notebook when switching to a compatible preset or cooldown plan while the player and familiar are out of combat.

**In progress**

- Live verification of familiar selection, equipping and summoning.

## 3.1.5.41 - 2026-11-18 - Beastmaster cooldown plan handoff

- **Fixed regular Beastmaster familiar preparation** when a compatible cooldown plan becomes active after BossModReborn Follow starts. Preparation waits until both the player and their familiar are out of combat.

**In progress**

- Live verification of familiar selection, equipping and summoning.

## 3.1.5.40 - 2026-11-18 - Saved Beastmaster presets

- **Fixed regular Beastmaster familiar preparation** when BossModReborn Follow restores a saved preset using its stock Beastmaster rotation.

**In progress**

- Live verification of familiar selection, equipping and summoning.
- Further encounter warning coverage and live visual checks.

## 3.1.5.39 - 2026-11-18 - Beastmaster preset changes during Follow

- **Fixed regular Beastmaster familiar preparation** when BossModReborn Follow adopts a different compatible preset outside combat.

**In progress**

- Further encounter warning coverage and live visual checks.
- Pangenesis assignment and fusion confirmation.

## 3.1.5.38 - 2026-11-17 - Beastmaster preparation between pulls

- **Fixed Beastmaster preparation** for plugins that select the same combat preset before starting BossModReborn AI. Setup can begin before the pull and resume between pulls.
- **Fixed Beastmaster notebook cleanup** when stopping preparation outside combat while GMC still owns the open notebook.

## 3.1.5.37 - 2026-11-17 - Regular Beastmaster familiars

- **Fixed regular Beastmaster familiar selection** so automatic area mode uses pack rankings for grouped pulls.
- **Fixed familiar preparation on AI startup** when BossModReborn restores a saved regular Beastmaster preset.

## 3.1.5.36 - 2026-11-17 - Shared combat presets

- **Added shared combat presets** for BossModReborn alongside GMC's bundled cooldown plans. Compatible plugins can select the presets directly from BossModReborn.
- **Fixed automatic healer preset selection** with a dedicated GMC ranged preset that keeps saved ranged presets intact.

## 3.1.5.35 - 2026-11-17 - Encounter warning visibility

- Updated the first **Hemitheos’s Glare** warning with an outline based on its existing cast timing.
- Updated **Kuribu’s Glory** warning with a cast-timed outline.
- Updated **Arioch’s Plague Swipe and Corrosive Gale** warnings with cast-timed outlines.
- Updated **Furor’s Instant Incineration and Hands of Flame** warnings with outlines and extra emphasis when another player’s bait overlaps you.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.34 - 2026-11-17 - Encounter warning visibility

- Updated **Parted Plumes** in Pandæmonium with cast-timed outlines on its existing cones.
- Updated **Achamoth** Psycho Squama and Enthrallment warnings with outlines based on their existing cast timing.
- Updated **Cloud of Darkness** tank beam warnings with outlines and extra emphasis when the beam overlaps you.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.33 - 2026-11-17 - Encounter warning visibility

- Updated **Agdistis** Blades of Attis and terrain warnings to emphasize their existing cast and forecast timing.
- Updated **Winged Lion** Ancient Aero and Ancient Stone warnings with cast-timed outlines.
- Updated **Iconoclasm** Unshadowed Stake warnings with outlines and extra emphasis when another player’s bait overlaps you.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.32 - 2026-11-17 - Intemperance and Demon of the Tome warnings

- Updated **Erichthonios’s Intemperance** cross and quadrant warnings to emphasize their existing timing.
- Updated **Demon of the Tome** cast warnings in Great Gubal Library (Hard) with clearer outlines and cast-timed emphasis.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.31 - 2026-11-17 - Encounter warning visibility

- Updated **Gladiator** safe cells with outlines that become clearer as the flames finish casting.
- Updated **Erichthonios** Aetherchain warnings to emphasize the existing sector timing.
- Updated **Great Gubal Library (Hard)** meteor warnings to emphasize the existing impact forecast.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.30 - 2026-11-17 - Moko warning visibility

- Updated **Iron Rain and Iron Storm** warnings to emphasize the existing cast and second-wave timing.
- Updated **Iai Giri** cleave warnings to emphasize each active cast using its existing timing.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.29 - 2026-11-17 - Memoria Misera staged cones

- **Updated Memoria Misera:** Show retained front and rear Alea Iacta Est warnings together, with visual emphasis based on their existing activation times.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.28 - 2026-11-17 - Memoria Misera hazard visibility

- **Updated Memoria Misera warnings:** Give the existing Terminus Est, Ignis, Ventus and Assault Cannon hazards lighter fills, clearer outlines and stronger emphasis as their activation approaches.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.27 - 2026-11-17 - Regular Beastmaster

- **Added regular Beastmaster:** Use the Dhog Beastmaster rotation for ordinary PvE, including GMC's Praetorium job plans.
- **Added familiar preferences:** Choose a familiar for each battlehorn or select unlocked familiars automatically, with an available replacement when a saved choice cannot be used.
- **Added Beastmaster preparation:** Check and prepare familiar loadouts when AI activates, confirm the selected loadout and active familiar, and defer setup actions until combat ends.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.26 - 2026-11-16 - Praetorium Sage healing

- **Fixed Praetorium Sage plans:** Use the Dhog Sage rotation for healing alongside damage and targeting, preserving cooldown plans and other jobs.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.25 - 2026-11-16

- **Updated Acid Mekhane spread backgrounds:** Supported Acid Mekhane areas in Asphodelos: The Fourth Circle (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Freak Wave spread backgrounds:** Supported Freak Wave areas in Eden's Gate: Inundation (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Silver Shot spread backgrounds:** Supported Silver Shot areas in Eden's Verse: Iconoclasm (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Optimized Fire III spread backgrounds:** Supported Optimized Fire III areas in Alphascape V4.0 (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Fire spread backgrounds:** Supported Fire areas in Deltascape V4.0 (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Thunderstorm spread backgrounds:** Supported Thunderstorm areas in Alphascape V2.0 (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Tainted Flood spread backgrounds:** Supported Tainted Flood areas in Asphodelos: The Second Circle (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Short-Range Missile spread backgrounds:** Supported Short-Range Missile areas in the Hobbes encounter in The Copied Factory use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Eden's Fire III spread backgrounds:** Supported Eden's Fire III spread areas during Delta Attack in Eden's Gate: Resurrection (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.

Existing mechanics and forecasts remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.24 - 2026-11-16

- **Updated Freak Wave spread backgrounds:** Supported Freak Wave areas in Eden's Gate: Inundation (Savage) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.
- **Updated Hair Spray spread backgrounds:** Supported Hair Spray areas in Storm's Crown (Normal) use light local fills based on their existing cast-linked activation times; native foreground markers remain unchanged.

Existing mechanics and forecasts remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.23 - 2026-11-16

- **Updated Sculptures and Ice spread backgrounds:** Supported spread areas in Eden's Promise: Eternity use light local fills.
- **Updated Diamond marker spread backgrounds:** Supported spread areas in Eden's Verse: Refulgence (Savage) use light local fills with the existing authored forecasts.
- **Updated Banish spread backgrounds:** Spread areas from actual Banish casts in Eden's Verse: Refulgence (Savage) use light local fills.

Untimed spread areas use steady fills. Native foreground markers and stack rules remain unchanged.

Existing mechanics and forecasts remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.22 - 2026-11-16

- **Updated Powder Mark backgrounds:** Supported Powder Mark areas in Eden's Promise: Anamorphosis use light local fills as their stored expiry approaches; existing native foreground markers remain unchanged.

Existing mechanics and forecasts remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.21 - 2026-11-16

- **Updated Zoomdoom bait backgrounds:** Other-player Zoomdoom areas in Alexander: The Arm of the Son use light local fills; existing native foreground markers and follow-up lifetimes are preserved.

Existing mechanics and forecasts remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.20 - 2026-11-16

- **Updated Boulder Break bait backgrounds:** Other-player Boulder Break areas in Storm's Crown use light local fills; existing native foreground markers are preserved.
- **Updated Ania bait backgrounds:** Other-player Ania areas in The Dark Inside use light local fills; existing native foreground markers are preserved.
- **Updated Stonecrusher bait backgrounds:** Other-player Stonecrusher areas in Eden's Gate: Sepulture use light local fills; existing native foreground markers are preserved.
- **Updated Mustard Bomb bait backgrounds:** Other-player Mustard Bomb areas in Alphascape V3.0 use light local fills; existing native foreground markers are preserved.

Existing mechanics and forecasts remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.19 - 2026-11-16

- **Updated Charybdis puddle backgrounds:** Charybdis areas in Anabaseios: The Ninth Circle use GMC's existing local fading and outlines.
- **Updated selected cone bait backgrounds:** Other-player cone bait areas in Eden's Gate: Inundation (Savage) use light local fills; existing native foreground markers are preserved. Untimed baits remain persistent.

Existing mechanics and forecasts remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.18 - 2026-11-16

- **Updated Swirling Tsunami bait backgrounds:** Other-player Swirling Tsunami areas in Eden's Gate: Inundation use local fill fading; existing native foreground markers are preserved.
- **Updated Earth Shaker bait backgrounds:** Other-player Earth Shaker cone areas in Alphascape V2.0 use local fill fading; existing native foreground markers are preserved.
- **Updated Vice of Apathy puddle backgrounds:** Puddle areas in Eden's Gate: Resurrection use GMC's existing local fading and outlines.
- **Updated Vice of Vanity bait backgrounds:** Other-player Vice of Vanity bait areas in Eden's Gate: Resurrection use local fill fading; existing native foreground markers are preserved.

Existing mechanics and forecasts remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.17 - 2026-11-16

- **Updated selected Shiva cone bait backgrounds:** Other-player cone bait areas in Eden's Verse: Refulgence (Savage) use GMC's local fill fading; existing native foreground markers are preserved.
- **Updated Rip Current bait backgrounds:** Other-player Rip Current bait areas in Eden's Gate: Inundation (Savage) use GMC's local fill fading; existing native foreground markers are preserved.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.16 - 2026-11-16

- **Updated Dry Ice bait backgrounds:** Other-player Dry Ice bait areas in Alphascape V2.0 use GMC's local fill fading; existing native foreground markers are preserved.
- **Updated Rip Current bait backgrounds:** Other-player Rip Current bait areas in Eden's Gate: Inundation (Normal) use GMC's local fill fading; existing native foreground markers are preserved.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.15 - 2026-11-16

- **Updated selected Leviathan backgrounds:** Supported attack areas in Eden's Gate: Inundation (Savage) use GMC's existing local fading and outlines.
- **Updated selected Shiva backgrounds:** Supported attack areas in Eden's Verse: Refulgence (Savage) use GMC's existing local fading and outlines.
- **Updated selected Shadow's Edge backgrounds:** Other-player Shadow's Edge bait areas in Eden's Promise: Litany use local fill fading; existing native foreground markers are preserved.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.14 - 2026-11-16

- **Updated selected Hobbes and Walking Fortress backgrounds:** Supported areas use GMC's existing local fading and outlines. Existing floor views, active casts, group selection and event-based visibility remain unchanged.
- **Updated Engels backgrounds:** Local background emphasis respects the existing green safe corridor and native foreground tower markers. Geometry, timing, lifetimes and AI remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.13 - 2026-11-16

- **Updated selected Nophica backgrounds:** Supported areas use GMC's existing local fading and outlines. Existing native mechanics and the nine-line limit for Reaper's Gale remain unchanged.
- **Updated Halone Cheimon backgrounds:** Current real-cast areas use the same local presentation; existing geometry, timing, lifetimes, AI and markers remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.12 - 2026-11-16

- **Updated selected P3N and P6N drawings:** Area attacks use GMC's existing local AOE fading and outlines; geometry, timing, lifetimes and AI remain unchanged.
- **Updated selected Copied Factory backgrounds:** Command Model hazards and Walking Fortress Ballistic Floor now style their currently returned areas, preserving risk, colors, current-cast selection and first-group/preparation behavior.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.11 - 2026-11-16

- **Updated selected P5N, P7N and P9N drawings:** Area attacks use GMC's existing local fade and outlines, with urgency based on their existing timing. Geometry, lifetimes, AI and special mechanics remain unchanged.
- **Updated O11N Ballistic Impact drawing:** Existing bait backgrounds now use activation-time fill emphasis; foreground markers, geometry, timing, lifetime and AI remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.10 - 2026-11-16

- **Updated selected E1N and P4N drawings:** Area attacks now use GMC's existing local AOE fade and outlines.
- **Updated P2N Hippokampos drawings:** Cataract body and head, Sewage Eruption and Dissociation use the same local presentation, preserving their received origins, geometry, timing, lifetimes and AI.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.9 - 2026-11-16

- **Updated E10N Litany cleave drawings:** Selected cleaves now use GMC's existing local AOE fade and outlines.
- **Updated E11N Anamorphosis drawings:** Burnt Strikes, Burnouts, Shining Blade, small and large Brightfire, Resounding Crack and Blasting Zones use the same local presentation. Shapes, positions, timing, lifetimes, AI and events remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.8 - 2026-11-16

- **Updated E10N Litany drawings:** Throne of Shadow, Eruption and Cloak now use GMC's existing local AOE fade and outlines. Geometry, timing, AI, lifetimes and special mechanics remain unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.7 - 2026-11-16

- **Updated O11N Omega moving-fist drawings:** The existing 2.5y body circles and 2y forward capsule previews now use GMC's local AOE fade and outlines. Preview timing still rolls one second ahead; geometry, AI and retirement are unchanged.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.6 - 2026-11-16

- **Updated A12N Alexander Prime drawings:** Sacrament and Gravity now use GMC's existing local AOE fade and outlines.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.5 - 2026-11-16

- **Updated A11N Cruise Chaser drawings:** Perfect Landing, Hawk Blaster, Large Hawk Blaster, Assault Cannon and Blassty Charge now use GMC's existing local AOE fade and outlines.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.4 - 2026-11-16

- **Updated A1S Oppressor drawings:** Photon Spaser, Resin Bomb, Particle Collision and airborne Resin Bomb now use GMC's existing local AOE fade and outlines.
- **Updated A4S Manipulator drawings:** Seed of the Sky uses the same local presentation while keeping its existing lower-floor visibility filter.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.3 - 2026-11-16

- **Updated selected encounter drawings:** Clearer AOE fills and outlines, with stronger emphasis on hazards that currently affect you and on mechanics approaching their known resolution.
- **Updated local drawing coverage:** Applies to reviewed components across selected raids, trials and Beastmaster encounters while preserving their mechanic colors, assignments and movement rules.

**In progress**

- Further encounter drawing coverage and live visual checks.
- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.2 - 2026-11-15

- **Added automatic reload recovery:** GMC retries reload errors every 60 seconds by default, including errors with no pending request. Change the interval or turn recovery off in Settings; cancel a scheduled retry from the status controls.
- **Updated recovery controls:** Recovery continues until success, cancellation, disabling, unload or replacement. Existing combat and between-pulls safety checks remain in effect, and plan-installation failures stay distinct from pack-load errors.
- **Fixed replaced download cleanup:** Cancelling or replacing a download cancels its request and body copy. Late results cannot replace newer work, and cleanup preserves active packs, saved selections and user-supplied files.
- **Updated shared UI packaging:** Includes the current shared UI and its bundled Selawik fonts and license.

**In progress**

- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.1 - 2026-11-15

- **Updated Deathgaze Hollow guidance:** Pending marked corpses now show their danger area and a warning when you are inside it.
- **Updated Scathach guidance:** Shadethrust shows its cast area and warning; Thirty Cries highlights its marked target and gives grouping advice; linked Connla targets receive separation advice; Pitfall gives a move-away instruction.

**In progress**

- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.5.0 - 2026-11-14

- **Fixed BMR automatic combat:** With GMC engagement enabled, queued automatic actions and automatic attacks against hostile enemies now respect BMR's native visibility result.
- **Updated BMR engagement defaults:** New GMC configurations use Engaged by default. Explicit saved engagement choices stay selected.

**In progress**

- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.12 - 2026-11-14

- **Updated BossModReborn AI mitigation defaults:** GMC adjusts existing forecast-based mitigation defaults for the built-in VBM AI preset in memory. Saved copies and preset selection are preserved; on unload, GMC restores its changes without overwriting later user edits.
- **Added initial Barbariccia (Normal) mechanic hints and movement guidance:** Arena-edge handling still needs live validation.

**In progress**

- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.11 - 2026-11-14

- **Updated GMC Dhog healers:** Selected WHM, SCH, AST and SGE rotations aim to keep eligible party members above 95% HP in recognized Extreme trials and Savage raids.
- **Improved top-ups and protection:** Accounts for pending heals and existing effects before adding healing or missing useful protection, while retaining legal-action, resource, range, line-of-sight and movement checks.

The HP target remains subject to incoming damage, available resources and safe action windows.

**In progress**

- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.10 - 2026-11-14

- **Updated backend compatibility:** Requires the current native release: BossModReborn 7.5.8.5 or GodMod 7.5.8.3. Enable only one backend.
- **Fixed GMC targeting integration:** Corrected targeting integration with current BossModReborn.
- **Fixed current API integration:** Corrected existing arena bounds, dash restrictions and damage forecasts after native API changes.

**In progress**

- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.9 - 2026-11-14

- **Added P12S2 Pangenesis Waiting Guidance:** Personal advice and a line identify the existing selected waiting point.
- **Added Memoria Misera (Extreme) Guidance:** Shows Altius advice to stack 7 yalms south of center and face north.
- **Added Beastmaster Second Board Positioning:** A personal line highlights the existing selected setup or gathering point.

**In progress**

- Pangenesis same-lane staging when no new aspect follows the second tower, pending a confirmed cue that the player's own assignment is complete.
- Confirmation and correlation of Pangenesis fusion participants and results.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.8 - 2026-11-13

- **Added P12S2 Pangenesis preparation guidance:** Show personal preparation text and a direction line to the existing selected opposite-lane destination.
- **Fixed Hades Extreme warnings:** Keep warnings for real pending casts past their predicted finish, until the cast resolves or becomes invalid.

**In progress**

- Live route and clear validation for Victory in Peril.
- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.7 - 2026-11-13

- **Added Highlight contrast:** Adjust controls and selection states from 0–100% in GMC's Settings and titlebar colour editor, defaulting to 50%.
- **Translated the new control and help:** Available in all fifteen GMC interface languages.

**In progress**

- Live route and clear validation for Victory in Peril.
- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.6 - 2026-11-12

- **Fixed BossModReborn targeting:** Refresh eligible automatic targets while navigation is busy.
- **Fixed Victory in Peril map continuity:** Keep the terrain map available during combat between targets and while firing-position recovery is paused for casting.

**In progress**

- Live route and clear validation for Victory in Peril.
- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.5 - 2026-11-12

- **Victory in Peril (BossModReborn):** Keep using its completed terrain map when global obstacle maps are disabled, without changing that setting.
- **Victory firing positions:** Continue sampling as enemies move and check visibility again before moving. vnavmesh must be ready.

**In progress**

- Live route and clear validation for Victory in Peril.
- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.4 - 2026-11-12

- **Added UWU 8th-man controls:** Hold a saved local Bard's automatic damage by phase, preserving manual actions, utility and limit breaks.
- **UWU availability:** Requires a compatible GodMod selector and a WAR/PLD/SCH/SGE/NIN/DNC/SMN/BRD party; other carry setups remain unavailable.

**In progress**

- Live route and clear validation for Victory in Peril.
- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.3 - 2026-11-12

- **Added Victory in Peril recovery for BossModReborn:** Use local obstacle maps to seek visible, in-range firing positions for ranged and caster jobs. Requires vnavmesh to be ready and BMR obstacle maps to be enabled.

**In progress**

- Live route and clear validation for Victory in Peril.
- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.2 - 2026-11-12

- **Fixed P6S Unholy Darkness:** Correct stack movement for GodMod and BossModReborn while preserving the eight-player requirement.

**In progress**

- Victory in Peril navigation for ranged and caster jobs.
- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.1 - 2026-11-11

- **Added UWU carry-member preferences:** Compatible GodMod selectors can save or clear a current party member; carry behavior remains unavailable.
- **Fixed UWU Follow global:** Remove the encounter override reliably when using the native provider.
- **Fixed UWU availability:** Show the active provider's distribution and availability accurately.

**In progress**

- Victory in Peril navigation for ranged and caster jobs.
- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.4.0 - 2026-11-11

- **Added Summoner duty targeting:** Support enemy selection and interrupt hints in Austerities of Earth, Austerities of Wind and Primal Burdens, excluding allies.
- **Updated Finish low-HP targets:** Respect GodMod's native setting when available, including Off, and hide GMC's duplicate control.
- **Preserved finisher preferences:** Keep GMC's saved setting for BossModReborn and GodMod builds without the native option.

**In progress**

- Further Summoner duty support for Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.3.70 - 2026-11-11

- **Fixed Menphina:** Restore Thin Ice warnings and slide projections while the current effect applies.
- **Fixed Thaliak and Oschon:** Restore current knockback warnings and landing projections without stale or duplicate guidance.
- **Fixed E12 Normal:** Allow intentional statue-stack overlap while retaining the real stack requirements.
- **Fixed First Master Strix:** Show redirect advice for redirected plumes and retain kill advice for ordinary plumes.
- **Updated GMC targeting controls:** Give Mode, Engage and Order their full label and dropdown widths, wrapping when needed.

**In progress**

- Summoner quest duties: Austerities of Earth, Austerities of Wind and Primal Burdens.
- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.


## 3.1.3.69 - 2026-11-11

- **Added P12S2 Pangenesis third-wave preparation:** After a second-wave soak and a new tilt, prepare toward the observed opposite lane on the same side.
- **Updated Pangenesis tower priority:** Complete tower assignments take priority over preparation.
- **Updated Pangenesis hint lifetime:** End each player's preparation after their third-wave soak or when their assignment becomes invalid.

**In progress**

- Further Pangenesis preparation, fusion and route guidance.
- P12S1 Palladion positioning, P5S safe entry, Rubicante Claw and Hydaelyn Conviction.
- The approved Shadowbringers Extreme foundations for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon.

## 3.1.3.68 - 2026-11-11

- **Added Finish low-HP targets:** Keep living, targetable enemies eligible when predicted incoming damage would stop automatic attacks.
- **Updated GMC > Modules:** Enable finishing by default on GodMod and BossModReborn; turn it off to restore native behavior.
- **Preserved encounter targeting:** Existing invulnerability, death and encounter restrictions still apply.

**In progress**

- Further Pangenesis fusion, staging and route guidance.
- The approved Shadowbringers Extremes for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon, plus remaining Endwalker Extreme and Savage encounters.

## 3.1.3.67 - 2026-11-10

- **Added P12S2 Pangenesis 2+1 waiting guidance** Guide original zero-factor players and partners carrying two factors with long colour debuffs toward a shared waiting position.
- **Updated 2+1 waiting assignments** Keep assigned sides stable and require the witnessed initial role distribution and both first-tower casts before showing guidance.
- **Updated protection handling** Clear affected 2+1 waiting hints when protection is reapplied, and respect the selected tower strategy.

**In progress**

- Further Pangenesis fusion, staging and route guidance.
- The approved Shadowbringers Extremes for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon, plus remaining Endwalker Extreme and Savage encounters.

## 3.1.3.66 - 2026-11-10

- **Updated encounter browser** Fit each encounter into one compact row, with plan lists and Advanced controls in popups.
- **Fixed encounter names** Use native GodMod duty, boss and phase labels, including The Voidcast Dais (Extreme) for Golbez.
- **Updated raid groups** Give Coils of Bahamut, The Arcadion and each alliance-raid series their named encounter groups.
- **Added P12S2 Pangenesis waiting guidance** Guide original waiting partners toward a shared position after both first towers appear in the 2+0 strategy, keeping assignments stable.

**In progress**

- Further Pangenesis guidance and the approved Shadowbringers Extremes for Titania, Innocence, Hades, Ruby Weapon, Warrior of Light, Emerald Weapon and Diamond Weapon, plus remaining Endwalker Extreme and Savage encounters.

## 3.1.3.65 - 2026-11-10

- P12S2 Pangenesis: add free-side preferences for interchangeable zero/one-factor players using the existing party ordering.
- Guide eligible players toward complete current two-person towers while respecting actual colors, native exclusions, occupants and soak history.
- Retire stale preferences after actor, party, tower or phase changes while preserving native hazards, timing and tower capacity.

**In progress**

- Remaining Pangenesis waiting-pair, fusion, staging and route guidance.

**Queued (approved; specific evidence gaps remain)**

- Seven Shadowbringers Extreme boss foundations and the other named Endwalker mechanics.


## 3.1.3.64 - 2026-11-10

- Chaotic Cloud of Darkness: stop creating second-wave Diffusive Force avoidance around zero-HP players whose dead flag has not arrived.
- Fix both affected cases: other spread targets and unmarked bystanders seen by a player carrying a spread. Keep living one-HP targets eligible and allow genuine new waves after revival.
- Preserve first-wave behavior, existing timing, native spread padding, damage prediction and unrelated hazards.

**In progress**

- Current-GodMod developer compatibility validation for this correction.

**Queued (approved; specific evidence gaps remain)**

- Seven Shadowbringers Extreme boss foundations and the remaining named Endwalker mechanics.

## 3.1.3.63 - 2026-11-10

- P6S Agonies: avoid the six-to-fifteen-yalm donuts around actual Dark Perimeter targets.
- Follow each target as it moves, use the real cast timing, and keep independent donuts active after native stacks and spreads finish.
- Preserve native stack/spread guidance and other hazards; retire stale fields after cast, actor or phase changes. Players remain exempt from their own moving donut.

**In progress**

- Current-GodMod developer compatibility validation for this Agonies addition.

**Queued (approved; specific evidence gaps remain)**

- Seven Shadowbringers Extreme boss foundations and the remaining named Endwalker mechanics.


## 3.1.3.62 - 2026-11-10

- P8S1 Snake2: guide players into their native assigned Gorgon's two-yalm positioning region for the late Breath stack.
- Follow configured native party/group assignments. Keep the guide active after Crown progress until Breath resolves, including through additional Crown effects, status loss and effect-helper despawns.
- Retire stale destinations after viewer, Gorgon, party-slot or mechanic ownership changes while preserving native gaze, Gorgospit and other hazards.

**In progress**

- Current-GodMod developer compatibility validation for the Snake2 addition.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss foundations and the recorded unfinished Endwalker mechanics.


## 3.1.3.61 - 2026-11-10

- P6S Pathogenic Cells: avoid the current numbered cone and guide its recipient toward an aim that hits fewer teammates.
- Add east/west staging for waiting players while preserving native numbers, impact progression, the arena and other hazards.
- Retire stale movement hints on death, recovery, party changes and mechanic ownership loss. Incomplete evidence keeps bounded partial guidance without claiming a clear cone.

**In progress**

- Current-GodMod developer compatibility validation for the Cells addition.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss foundations and first mechanic slices.
- The recorded unfinished Endwalker Savage and Extreme mechanic gaps.


## 3.1.3.60 - 2026-11-10

- P6S Cachexia 1: add fixed west/east movement and nearest-player bait guidance in the observed 20/8/12/16 timer order.
- Keep wing and snake bait progress independent, including when their hits resolve in different orders, while retaining eight-yalm explosion and five-yalm splash avoidance.
- Preserve initial bait order after timers expire, retire stale movement after death or party changes, and keep supported danger zones when late entry or incomplete observations cannot establish an assignment.

**In progress**

- Current-GodMod developer compatibility validation for the Cachexia addition.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss foundations and first mechanic slices.
- The recorded unfinished Endwalker Savage and Extreme mechanic gaps.


## 3.1.3.59 - 2026-11-10

- P9S: guide the assigned Levinstrike tower recipient toward the native future explosion location before it resolves, while preserving the six-yalm danger area and existing tower-soak handling.
- Keep the approach useful alongside normal melee range/positional preferences, with reduced-party and native assignment ownership preserved.
- Retire already-published approach goals immediately when their recipient or boss dies, reaches zero HP or is removed. Fresh valid guidance can recover after revival.
- Preserve existing Thunderbolt, comet aiming and Beastly Bile behavior.

**In progress**

- Current-GodMod developer compatibility refresh for the P9S addition.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme foundations and first mechanic slices.
- The recorded unfinished Endwalker Savage and Extreme mechanic gaps.


## 3.1.3.58 - 2026-11-10

- P8S1: after four observed Manifold Flare recipients, guide unmarked players toward the nearest-four Nest baits and marked players farther out.
- Avoid other players' actual Nest rays while preserving native hazards and useful safe movement before the desired ordering is reachable.
- Clear stale observations on impact, actor/life changes, duty changes and phase exit. Reduced groups retain supported ray avoidance without invented participants.

**In progress**

- P9S pre-explosion tower-approach preparation from the retained draft, preserving existing Thunderbolt and comet behavior.
- Current-GodMod developer compatibility refresh for the new P8S1 guidance.

**Queued (approved; evidence gaps remain)**

- Seven approved Shadowbringers Extreme foundations and first mechanic slices.
- The recorded unfinished Endwalker Savage and Extreme mechanic gaps.


## 3.1.3.57 - 2026-11-10

- P5S: add five-yalm party separation during the native Venom Rain spread window, including the reverse sequence.
- P2S: avoid the actual Dissociated Head strike rectangle; follow its current position/rotation and retire avoidance when the native mechanic ends.
- Preserve existing floor hazards and movement, with living one-HP players and valid untargetable head emitters supported.

**In progress**

- P8S1 post-Manifold nearest-player baiting and actual Nest ray avoidance.
- Current-GodMod developer compatibility refresh for these additions.

**Queued (approved; evidence gaps remain)**

- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.
- Seven approved Shadowbringers Extreme foundations and first mechanic slices.

## 3.1.3.56 - 2026-11-10

- P9S: correct Thunderbolt warnings to check the actual other comet, preserving existing comet aiming and placement.
- Zeromus EX: include the fourth and eighth meteor recipients in the appropriate warnings, drawing inputs and target priority.
- Preserve existing charge avoidance, Sable Thread/Bonds guidance, native timing and independent hazards.

**In progress**

- Current-GodMod developer compatibility refresh for the newly migrated encounter work.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.55 - 2026-11-10

- P12S2: add first/mirrored Classical movement and refresh Caloric markers without duplicate entries.
- P8S2: preserve marked-player exclusions throughout Natural Alignment's stack/spread sequence.
- P2S: keep Mark of Tides recipients ten yalms from teammates during Predatory Avarice.
- P3S: add Trail of Condemnation spread/pair guidance while retaining charge avoidance.
- Normal Criterion Moko: correct short-cone reach and first Iron-wave side selection; retain living one-HP participants and reject zero-HP assignment targets.

**In progress**

- Remaining P9S warning and Zeromus meteor display corrections.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.54 - 2026-11-10

- P4S2: avoid Hells' Sting cones using the observed native waves and current cast deadlines.
- P4S2: keep non-soakers clear of Act 2 and Act 3 tower damage using the native dark pair and role windows.
- Preserve Act 4/Finale guidance and independent hazards; stale casts, replaced actors and retired mechanics cannot reuse old observations.

**In progress**

- P12S2 and Natural Alignment improvements moving into GMC.
- P2S/P3S positioning and Public Moko corrections.
- Remaining P9S warning and Zeromus meteor display corrections.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.53 - 2026-11-10

- P4S2: add encounter-owned Act 4 water/dark movement, tower selection, warnings and drawing inputs.
- P4S2: guide Finale recipients using their observed impulse order, native tower order and each current cast deadline.
- Keep living one-HP players eligible; retire stale actor/mechanic assignments and preserve native and foreign hazards.

**In progress**

- P4S2 Sting/Acts 2–3, P12S2 and Natural Alignment improvements moving into GMC.
- P2S/P3S positioning and Public Moko corrections.
- Remaining P9S warning and Zeromus meteor display corrections.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.52 - 2026-11-10

- Normal Criterion Gladiator: move to cells matching the current Golden/Silver Flame counts and Fate effects.
- Retain the actual cast deadlines, native warnings and adjacent mechanics, including living players at one HP.
- Validate both Wrath sequences before replacing their mechanic callbacks.

**In progress**

- P4S2, P12S2 and Natural Alignment improvements moving into GMC.
- P2S/P3S positioning and Public Moko corrections.
- Remaining P9S warning and Zeromus meteor display corrections.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.51 - 2026-11-10

- Zeromus EX: retain observed Sable Thread participants and keep participating tanks ahead of non-tanks in the charge.
- Reject stale actor identities and preserve later changes made by another mechanic owner.

**In progress**

- P4S2, P12S2 and Natural Alignment improvements moving into GMC.
- P2S/P3S positioning and Public Criterion corrections.
- Remaining P9S warning and Zeromus meteor display corrections.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.50 - 2026-11-10

- P8S2: guide eligible players into their second High Concept towers using the observed tower colors and encounter strategy.
- Preserve first-tower guidance, native assignments and other hazards; stale roles and replacement actors cannot reuse an earlier assignment.

**In progress**

- Remaining P4S2, P12S2, Natural Alignment and Zeromus encounter improvements moving into GMC.
- P2S/P3S positioning and Public Criterion corrections.
- Remaining P9S warning and Zeromus meteor display corrections.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.49 - 2026-11-10

- P8S2: guide eligible players into their first High Concept tower after the matching merge.
- Preserve native tower assignments and other hazards; stale role information and replacement actors cannot reuse an earlier assignment.

**In progress**

- P8S2 High Concept second-tower guidance.
- Remaining P4S2, P12S2 and Zeromus encounter improvements moving into GMC.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.48 - 2026-11-09

- P8S1: face the encounter-assigned snake for Eye of the Gorgon after the enemy gaze wave ends.
- Follow the current debuff timing and native assignments; replacement actors cannot inherit an earlier assignment.
- Preserve Footprint, Crush and other encounter guidance, and defer to newer native implementations.

**In progress**

- P8S2 High Concept: first-tower entry after an observed merge.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Later P8S1 snake movement still needs an established Crown-resolution cue.
- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.47 - 2026-11-09

- P4S1: avoid lethal Belone orbs using native role, acting-role and ruin rules.
- P4S1: avoid late Periaktoi danger squares with real cast deadlines and fixed cast-start origins, including repeated notifications after helper movement.
- Preserve existing Pinax and other encounter guidance; defer to newer native implementations.

Orb collection and pair planning remain open.

**In progress**

- P8S1 petrification facing toward the snake already assigned by the encounter.
- Further unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.46 - 2026-11-09

- P7S: avoid other players' observed bird-tether charge paths while preserving existing encounter guidance.
- Retain pending paths through early tether removal; retire them on confirmed impacts, conflicts, death or replacement.
- Handle target death and revival between updates, and release tracking on encounter reset or unload.
- Defer to newer native implementations when they already provide this guidance.

This release covers peer-path avoidance.

**In progress**

- Reviewing remaining unfinished Endwalker Savage, Endwalker Extreme and Shadowbringers Extreme automation; mechanics with unresolved cues or geometry remain held.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.45 - 2026-11-09

- P6S: guide players away from other Synergy splash recipients, preserving each cast's timing.
- P8S: avoid observed Crush damage circles during Blazing Footfalls.
- Zeromus EX: avoid other players' meteor charge paths, including the fourth and eighth recipients.
- Preserve existing encounter guidance and defer to newer native implementations.

Older host text and priority markers retain their native behavior. These changes do not add tank swapping, knockback routing or a whole-duty clear claim.

**In progress**

- P7S bird-tether avoidance, followed by further unfinished Endwalker and Shadowbringers encounter automation.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.44 - 2026-11-09

- P9S: Beastly Bile recipients gain guidance toward a single glowing comet while clearing ordinary comets.
- Preserve native target selection, timing and existing hazards; newer native implementations stay in charge.
- Ambiguous or absent glowing comets do not select a guessed destination.

**In progress**

- Zeromus EX charge-path avoidance and further unfinished Endwalker and Shadowbringers encounter automation.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.43 - 2026-11-09

- P9S: Thunderbolt baiters gain guidance to keep cones away from comets.
- P11S: Dark and Light adds preparation movement toward the native tether safespots.
- Zodiark EX: Ania splash isolation follows the helper's locked target and timing.
- Keep newer native implementations in charge and preserve existing encounter guidance.

The older native P9S text-warning error still requires a native plugin fix; this companion update adds AI guidance.

**In progress**

- P9S Beastly Bile comet positioning across supported host versions, followed by further unfinished Endwalker and Shadowbringers encounters.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.42 - 2026-11-09

- P10S Silkspit: marked players now clear nearby pillars while retaining player-spread avoidance and native floor hazards.
- Preserve the mechanic's existing timing and avoid duplicate guidance on newer native hosts.

**In progress**

- P9S comet protection, P11S tether preparation and Zodiark EX splash isolation across supported host versions.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.41 - 2026-11-09

- Yiazmat's held-add target preference now follows the active encounter provider and Current/Old selection.
- Preserve manual/support targeting, forced targets and native encounter priorities when providers change.
- Added reviewer explanations for scripted-quest pull safeguards and False Idol phase compatibility; their behavior is unchanged.

**In progress**

- Further Endwalker and Shadowbringers encounter guidance.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.


## 3.1.3.40 - 2026-11-09

- Updated shared text controls and glass rendering to the reviewed AethertekUI 0.3.1 baseline.

**In progress**

- Reviewing encounter-specific targeting ownership.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.39 - 2026-11-08

- Removed GMC's legacy combined mini window and drawing callback, avoiding theme-scope errors in native GodMod.
- Added module state and selection actions for GodMod's updated native mini while preserving saved choices and between-pull safeguards.
- Preserve native BMR windows and GMC's encounter browser and module settings.

**In progress (unreleased, partial)**

- Native GodMod mini integration and Crewcible shared-state support.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.38 - 2026-11-08

- Crewcible: recover with the best remaining eligible team across all five boards while retaining available planned familiars.
- Preserve battle progress through team recovery and refreshed plans; use each encounter's own cooldown plan.
- Correct recovery setup for Siren and Guttler encounters.

**In progress (unreleased, partial)**

- Move all compact-mini controls into native GodMod, with module state and selection actions supplied by GMC.
- Native GodMod Crewcible shared-state integration.

**Queued (approved; evidence gaps remain)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.37 - 2026-11-08

- Improved native PvP control for MOM during busy AI frames, reloads and manual preset changes.
- Crewcible: needed scripted familiar heals can proceed through burst and affinity holds while preserving command checks.
- Preserve GodMod's native Crewcible rotation registrations instead of creating duplicate entries.
- Release uploads now contain only the runtime ZIP and plugin manifest.

**In progress (unreleased, partial)**

- Native GodMod Crewcible shared-state binding and lifecycle handling.

**Queued (approved)**

- Seven Shadowbringers Extreme boss/arena foundations and first mechanic slices.

## 3.1.3.36 - 2026-11-08

- P6S: added Transmission cone avoidance and facing guidance, with clean recovery after death and combat reset.
- P8S phase 2: added movement into the native-assigned active Limitless Desolation tower while preserving spread handling.

**In progress (unreleased, partial)**

- Native GodMod compact controls and rotation integration.
- MOM native PvP ownership handoff and Crewcible difficulty-3 resource/recovery improvements.

## 3.1.3.35 - 2026-11-08

- Improved GodMod/BMR selection and cleanup while preserving the chosen backend when AI is stopped.
- Added Current/Old labels and shared module selection for the native GodMod mini.
- Preserve native Dhog healer/PvP rotations and MOM state when available.
- Native-capable GodMod handles engagement; older hosts retain GMC targeting.

**In progress (unreleased, partial)**

- Native GodMod compact controls and rotation integration.
- Remaining approved DevHub fixes before encounter work resumes.

## 3.1.3.34 - 2026-11-07

- Shiva Savage: improved Reflections light-orb assignments and Thin Ice movement guidance.
- Barbariccia Extreme: added guidance around other players' Secret Breeze cones.
- Eden's Gate: Descent (Savage): added Empty Hate knockback-resistance support.

**Further work paused**

Public encounter support remains partial. Further encounter automation is paused.

## 3.1.3.33 - 2026-11-07

- Added Pandaemonium Savage Meltdown positioning guidance using the observed stack and spread targets.

**In progress (unreleased, partial)**

- Barbariccia Extreme: Secret Breeze movement guidance.
- Further Public Savage encounter automation.

## 3.1.3.32 - 2026-11-07

- Added Zeromus Extreme Bonds of Darkness separation guidance for current tether pairs.

**In progress (unreleased, partial)**

- Barbariccia Extreme: Secret Breeze movement guidance.
- Further Public Savage encounter automation.

## 3.1.3.31 - 2026-11-07

- P8S Footprint positioning now considers projected knockback landings against current arena bounds, including any holes.

**In progress (unreleased, partial)**

- Zeromus Extreme: Bonds of Darkness guidance.
- Barbariccia Extreme: Secret Breeze movement guidance.
- Shiva Savage: Reflections light-orb ownership.

## 3.1.3.30 - 2026-11-07

- Retired stale Her Inflorescence Energy warnings when their source disappears or is replaced.
- Added Menphina Thin Ice guidance from current statuses.
- Improved Compound 2P phase handoff when its second actor has not arrived yet.
- Added guidance to separate a currently linked Connla from Scathach.

**In progress (unreleased, partial)**

- Hephaistos Savage: Footprint knockback landing guidance.
- Zeromus Extreme: Bonds of Darkness guidance.
- Barbariccia Extreme: Secret Breeze guidance.
- Shiva Savage: Reflections light-orb ownership.

## 3.1.3.29 - 2026-11-07

- Added guidance for Scathach's current Shadethrust casts.

**In progress (unreleased, partial)**

- Scathach: Connla separation.
- Hephaistos Savage: Footprint knockback landing guidance.
- Zeromus Extreme: Bonds of Darkness guidance.

## 3.1.3.28 - 2026-11-07

- Added Agdistis Savage Minotaur tether bait guidance for observed targets.
- Added Red Girl Shock positioning in phase two near walls of the opposite colour.
- Added a preference to move farther from the arena center during Construct 7's current Lithobrake cast.

**In progress (unreleased, partial)**

- Scathach: Shadethrust guidance and Connla separation.
- Her Inflorescence: Energy warning cleanup.
- Menphina: Thin Ice movement guidance.
- Compound 2P: phase handoff handling.

## 3.1.3.27 - 2026-11-07

- Added Construct 7 Ignite cast guidance for the current frontal attack.

**In progress (unreleased, partial)**

- Agdistis (P7S): Minotaur tether bait guidance.
- Red Girl: Shock hazard guidance.
- Construct 7: Lithobrake guidance.
- Further Scathach, Compound 2P and Her Inflorescence coverage.

## 3.1.3.26 - 2026-11-07

- Improved Red Girl intermission arena and wall mapping for participants in their current rooms.
- Added repeated Scathach Thirty Cries stack guidance, including updates as the marked target moves.

**In progress (unreleased, partial)**

- Agdistis (P7S): Minotaur tether bait guidance validation.
- Construct 7: Ignite cast guidance.
- Further Scathach and Red Girl encounter coverage under review.

## 3.1.3.25 - 2026-11-07

- Added Themis (P11S) Dismissal knockback landing guidance using current arena bounds, hazards due by impact and current knockback immunity.

**In progress (unreleased, partial)**

- Scathach: observed Thirty Cries shared-stack assistance.
- Agdistis (P7S): Minotaur tether bait guidance.
- Red Girl: intermission arena and wall mapping.
- Construct 7: Ignite lifecycle cleanup.

## 3.1.3.24 - 2026-11-07

- Improved Explosion timing and cleanup for observed Magic Bullets in Hansel and Gretel.
- Preserved existing separation, shield and tank guidance.

**In progress (unreleased, partial)**

- Scathach: observed Thirty Cries shared-stack assistance.
- Themis (P11S): Dismissal knockback landing guidance.
- Agdistis (P7S): Minotaur tether bait guidance.
- Red Girl: intermission arena and wall mapping.

## 3.1.3.23 - 2026-11-07

- Restored Nophica March guidance when directional statuses are already present at phase activation.
- Added Barbariccia Extreme partner allocation for current Upbraid stacks, preserving containment and landing guidance.

**In progress (unreleased, partial)**

- Hansel and Gretel: Explosion lifecycle cleanup.
- Scathach: observed Thirty Cries shared-stack assistance.
- Themis (P11S): Dismissal knockback landing guidance.

## 3.1.3.22 - 2026-11-07

- Added ordinary tower pair assignments, personal highlighting and text guidance for Proto-Carbuncle Savage.
- Added Ramuh Savage ground AoE guidance for current Shock Strike casts.

**In progress (unreleased, partial)**

- Nophica: March recovery after late activation.
- Barbariccia Extreme: partner guidance.
- Proto-Carbuncle Savage: further tower execution.
- Ramuh Savage: further Thunderstorm execution.

## 3.1.3.21 - 2026-11-06

- Adjusted Rubicante Extreme Total Immolation stack guidance for the eligible party members present.
- Preserved the forced stack target, spread exclusions, mechanic areas and cast timing.

**In progress (unreleased, partial)**

- Nophica: March recovery after late activation.
- Barbariccia Extreme: partner guidance.
- Proto-Carbuncle Savage: tower pairing.
- Ramuh Savage: ground AoE handling.

## 3.1.3.20 - 2026-11-06

- E4S Titan now stops adding legacy tile assignments after a confirmed blue marker and shows a manual-handling notice until reset.
- Preserved other mechanic hints; blue tile allocation remains manual.

**In progress (unreleased, partial)**

- Nophica: March recovery after late activation.
- Barbariccia Extreme: partner guidance.
- Proto-Carbuncle Savage: tower pairing.
- Ramuh Savage: ground AoE handling.

## 3.1.3.19 - 2026-11-06

- Added Hydaelyn Extreme guidance for Lightwave, Parhelion, Crystallize and Spectrum/Arc, with stack guidance based on the current party.
- Added P4S Pinax current-cast hazard guidance and water-knockback preparation.

**In progress (unreleased)**

- Further Public Extreme, Savage and alliance automation.

## 3.1.3.18 - 2026-11-06

- Added Zodiark Extreme movement guidance for Adikia, Algedon, Exoterikos, Paradeigma and Astral Eclipse, plus reduced-party Styx participation.
- Added Innocence Extreme current-cast warnings, add priorities and party-damage forecasts.

**In progress (unreleased)**

- Further Public Extreme, Savage and alliance automation.

## 3.1.3.17 - 2026-11-06

- Improved Auto targeting during Yiazmat's add phase to prefer the Archaeodemon currently held by the player when the adds have distinct observed holders.
- Preserved existing objective priorities and target restrictions.

**In progress (unreleased)**

- Further encounter movement and Extreme trial support.

## 3.1.3.16 - 2026-11-06

- Added Endsinger Extreme Twinsong guidance for cone, circle and donut hazards.
- Added rewind preparation from observed head casts and ring markers, with cleanup as casts resolve or change.

**In progress (unreleased)**

- Further encounter movement and Extreme trial support.

## 3.1.3.15 - 2026-11-06

- Removed stale Rhalgr Shock forecasts when the current Lightning Orb is destroyed, including before its cast starts.
- Preserved replacement-orb hazards and unrelated warning fields during cleanup.

**In progress (unreleased)**

- Further encounter movement and Extreme trial support.

## 3.1.3.14 - 2026-11-06

- Revised difficulty 3 beast teams and cooldown plans across all five Crewcible boards.
- Improved add burst, beast retention and protection, and Geshunpest sustain decisions.
- Added ready-beast continuation and refined Pas mage targeting and bomb delivery.

**In progress (unreleased)**

- Further encounter movement and assignments.

## 3.1.3.13 - 2026-11-06

- Prioritized Yiazmat's Archaeodemons and Heart during intermission while preserving mechanic target restrictions.

**In progress (unreleased)**

- Crewcible difficulty 3: beast retention, sustain and five-board cooldown-plan verification.
- Further alliance mechanics and GodMod PvP/MOM lifecycle verification.

## 3.1.3.12 - 2026-11-06

- Added Dhog PvP rotations for all 21 jobs and GMC-side support for MOM's native rotation handoff.
- Improved Golbez Extreme's Double Meteor tower assignments and knockback launch positioning.
- Kept Yiazmat's Dust Storm warnings active until the damage arrives.
- Added matching Public module-pack source and licence files to the release.

**In progress (unreleased)**

- Yiazmat heart and required-add targeting.
- Crewcible difficulty 3: five-board beast teams, sustain, handoffs and cooldown-plan verification.
- Further alliance mechanics and cross-host PvP/MOM verification.

## 3.1.3.11 - 2026-11-06

- Dhog healer rotations now consider eligible Duty Support and Trust NPC allies for healing and game-permitted raising.
- One GMC package now supports active GodMod or BossModReborn, with a matching bundled module pack for each host.
- Improved backend reload cleanup, cooldown-plan discovery and zone-module replacement while preserving provider ownership.

**In progress (unreleased)**

- Further Copied Factory mechanic and recovery improvements.
- Crewcible difficulty 3: five-board beast teams, sustain, handoffs and cooldown-plan verification.
- PvP rotations for all 21 jobs and MOM integration, including source and licence packaging.

## 3.1.3.10 - 2026-11-05

- Auto targeting now acquires eligible enemies when an autorotation preset is active without movement AI.
- Improved switching to priority adds and reacquiring enemies after temporary untargetability while preserving encounter and manual targeting rules.

**In progress (unreleased)**

- Dhog healer rotations: healing and raise eligibility for duty NPC allies.
- Crewcible difficulty 3: five-board beast teams, sustain, handoffs and cooldown-plan verification.
- PvP rotations for all 21 jobs, including integrated source and licence packaging.

## 3.1.3.9 - 2026-11-05

- Added configurable Auto, Manual and Support targeting, engagement rules and target ordering in GMC.
- Improved target reacquisition after resurrection when enemies in a duty remain in combat without player aggro.

**In progress (unreleased)**

- Crewcible difficulty 3: five-board beast teams, sustain, handoffs and cooldown-plan verification.
- PvP rotations for all 21 jobs, including integrated source and licence packaging.

## 3.1.3.8 - 2026-11-05

- Preserved assigned targets during Red Girl's intermission instead of switching to a nearer enemy.
- Restored BMR's native settings, autorotation and AI presentation. GMC retains its own appearance controls and encounter browser.

**In progress (unreleased)**

- Crewcible difficulty 3: five-board beast teams, sustain, handoffs and cooldown-plan verification.
- PvP rotations for all 21 jobs, including integrated source and licence packaging.
- RSR-style GMC targeting controls with Auto as the default.

## 3.1.3.7 - 2026-11-05

- Improved Hansel and Gretel separation when one boss loses Stronger Together before the other.

**In progress (unreleased)**

- Crewcible difficulty 3: implementing the approved five-board beast teams, sustain, handoffs and cooldown-plan updates.
- PvP rotations: settings/editor integration for all 21 jobs, plus source and licence packaging within the GMC release.
- Further alliance encounter improvements.

## 3.1.3.6 - 2026-11-05

- Added `/gmc` to open GMC, sharing the existing module-window commands.
- Improved Knave of Hearts knockback landing safety when several current Colossal Impact areas overlap the landing route.

**In progress (unreleased)**

- PvP rotations: native action registration, settings and editor integration for all 21 jobs.
- Crewcible difficulty 3: concrete board strategies, beast handoffs and repeatable sustain without required random loot.
- Further alliance and Endsinger mechanic improvements.

## 3.1.3.5 - 2026-11-05

- Added optional duty enemy engagement with an on/off control, availability/error status, and protection for scripted stealth and encounter target restrictions.
- Improved Endsinger Extreme positioning for paired tankbusters, stacks, Grip, Endsong and planet mechanics.
- Added Endsinger damage forecasts and personal Despair guidance. Full encounter automation and live-clear validation remain incomplete.

**In progress (unreleased)**

- PvP rotations: all 21 job policy ports are written; native action, targeting and settings integration is being verified.
- Crewcible difficulty 3: comparing documented clears, beast teams and sustain plans, with random-loot dependencies called out.
- Further Endsinger tower/rewind work and end-to-end encounter validation.

## 3.1.3.4 - 2026-11-05

- Improved Amon's ice shelter, required-add targeting and bomb-cleanse guidance. Broader encounter automation remains incomplete.

## 3.1.3.3 - 2026-11-05

- Added compact combined AI and autorotation controls with preset and cooldown-plan drawers.
- Added global and per-encounter Current/Previous module selection, applied between pulls while preserving existing plans and provider ownership.
- Added a GMC-only filter to encounter browsing.
- Improved Halone add-phase safe areas, Hansel/Gretel shield-front movement and Hashmal Towerfall warning cleanup.

## 3.1.3.2 - 2026-11-04

- Made all five Crewcible boards Public, including both master boards and their BST strategies, cooldown plans and virtual plans.
- Improved Tower encounter continuation while Meng Zi remains alive.
- Added Elenchos avoidance guidance for Endsinger Extreme. Broader encounter support remains incomplete.

## 3.1.3.1 - 2026-11-04

- Added initial tankbuster and raidwide cast warnings for Hades Extreme. Automated movement and other mechanics remain incomplete.

## 3.1.3.0 - 2026-11-04

- Added Dhog WHM/CNJ, SCH, AST and SGE rotations with automatic healing, cleansing and raising.
- Added recipient and raise strategy options, including assistance outside combat.
- Grouped public custom rotations under Dhog and improved preset-editor reload handling.

## 3.1.2.9 - 2026-11-04

- Added Dust Storm damage preparation for Yiazmat.
- Improved Tower wall assignments, tank selection at arena boundaries and level-80 cooldown-plan support.

## 3.1.2.8 - 2026-11-04

- Added movement guidance for Belias's hand tethers.

## 3.1.2.7 - 2026-11-04

- Added Rake tankbuster warnings for Yiazmat in Ridorana.
- Added party-damage preparation for Engels during Demolish.

## 3.1.2.6 — 2026-11-04

- Added first-Glare warnings for Agdistis Savage.
- Added physical-ranged interrupt hints for Shadowcourt Hound in Dun Scaith.

## 3.1.2.5 — 2026-11-04

- Added Dominion tower assignments in phase two of Hephaistos Savage.
- Added polarity-aware Death Strike stack positioning for Yiazmat.

## 3.1.2.4 — 2026-11-04

- Improved party-damage preparation for Construct 7, Hashmal and Engels.
- Improved required-add targeting in Dun Scaith.
- Added Venomous Mass tankbuster avoidance in Proto-Carbuncle Savage, including pending attacks after the marked target dies.

## 3.1.2.3 — 2026-11-03

- Improved Ridorana Lighthouse polarity positioning, spread-then-stack handling and tankbuster warnings.
- Added Towerfall warnings in Rabanastre and current Pitfall positioning in Dun Scaith.
- Improved Engels add pickup and tank positioning in the Copied Factory.
- Corrected Hydaelyn tankbuster warnings and added current Levinstrike tower guidance in Kokytos Savage.

## 3.1.2.2 — 2026-11-03

- Improved Ashplume positioning in Phoinix Savage and Act 1 tower movement in Hesperos Savage.
- Added resistance-side movement guidance for Hegemone Savage.
- Corrected Pandaemonium Savage stack sizes, plume warnings and encounter startup.
- Improved Barbariccia knockback landings and tether safety.
- Added close Pulverize warnings for Construct 7 and hand targeting in Dun Scaith.

## 3.1.2.1 — 2026-11-03

- Hobbes is now offline-ready for normal combat entry.
- Added phase-two discovery and retry recovery for False Idol and Her Inflorescence.
- Improved early Pyretic preparation for Althyk and Nymeia.
- Corrected Halone tower groups to use players inside the arena.
- Added Construct 7 arithmetic positioning.
- Added initial Ferdiad Hollow mechanic support. Additional mechanics remain incomplete.

## 3.1.2.0 — 2026-11-03

- Completed this round of Puppets' Bunker improvements, including alphabetical Compound 2P tower assignments and tower-failure warnings.
- Improved movement through ordinary Hydrostasis knockbacks.
- Added missing Void Aero III warnings for Deathgaze Hollow.
- Improved Hobbes's remaining laser-hit forecasts.
- Improved positioning for Rofocale's Pomp and Circumstance.

## 3.1.1.7 — 2026-11-03

- Heavy Artillery Unit is now offline-ready for normal combat entry, with improved tower-failure warnings and cleanup.
- Expanded Walking Fortress guidance for tile waves, marked lasers and tank explosions.
- Improved Rofocale positioning after charges.
- Added Deathgaze Hollow spread, Doom and missing Bolt warnings. Additional mechanics remain incomplete.

## 3.1.1.6 — 2026-11-03

- Serial-jointed Command Model is now offline-ready for normal combat entry.
- Added earlier Marx warnings and continuing fire guidance for Engels.
- Improved movement through Hydrostasis knockbacks and continuation after Althyk dies.
- Added initial Rofocale arena and mechanic support. Later mechanics remain incomplete.

## 3.1.1.5 — 2026-11-03

- Improved Superior Flight Units' line stacks, missile warnings and activation during a cast.
- Improved Hobbes's missile-spread positioning during cargo knockbacks while preserving damage and spread warnings.
- Added Engels tower assignments and continuing head-laser guidance.
- Made Althyk and Nymeia's accelerated line warnings more preemptive.

## 3.1.1.4 — 2026-11-03

- Improved Aegis damage warnings for Flight Unit explosions.
- Added earlier positioning for Walking Fortress's opening carpet attacks.
- Improved healing preparation for Nald'thal's marked cone targets.

## 3.1.1.3 — 2026-11-03

- Kept Nophica's active tankbuster guidance through marked-player deaths or untargetability.
- Added Red Girl wall, meteor and forced-movement guidance, including alphabetical assignment when two wall choices remain.
- Corrected movement to transferred towers in Compound 2P.

## 3.1.1.2 — 2026-11-03

- Improved Azeyma's later mechanics and repeat handling.
- Expanded movement and assignment guidance across Myths of the Realm and NieR alliance encounters; several encounters still have incomplete mechanics.
- Added Shinryu Unreal mechanic and NPC-healing assistance. Automated bridge traversal remains incomplete.
- Improved direct approach to the Infernal Nail and living-player selection in supported Eden, Omega and chaotic-raid mechanics.
- Improved Memoria Misera timeline support and recovery between attempts.

## 3.1.1.1 — 2026-11-03

- Improved Byregot's hammer-floor movement, later mechanic coverage and recovery between attempts.

## 3.1.1.0 — 2026-11-03

- Completed this round of Thaleia improvements, adding Angelos interrupt guidance and continued handling of surviving enemies.

## 3.1.0.7 — 2026-11-03

- Improved Llymlaen's corridor transitions, continuing hazards, knockback guidance and recovery.

## 3.1.0.6 — 2026-11-03

- Improved Eulogia's tile safety, knockback movement, damage warnings and recovery between attempts.

## 3.1.0.5 — 2026-11-03

- Improved Thaliak's tile positioning, knockback landings and continued mechanic guidance later in the fight.

## 3.1.0.4 — 2026-11-03

- Corrected Rhalgr's safe-finger selection during Beacon knockbacks and improved damage warnings.

## 3.1.0.3 — 2026-11-03

- Improved Oschon's phase transitions, later mechanic coverage, knockback landings and recovery.

## 3.1.0.2 — 2026-11-02

- Improved movement and automatic assignments across supported Eden, Omega, Alexander and Pandaemonium Savage encounters.
- Improved selected Extreme-trial mechanics and dungeon encounters.

## 3.1.0.1 — 2026-11-02

- Improved add targeting in Deltascape V3.0 (Savage), recovery in Sigmascape V2.0 (Savage), Rot handling in Sigmascape V3.0 (Savage), and Storms positioning in Asphodelos: The Third Circle (Savage).

## 3.0.0.1 — 2026-11-01

- Improved automatic tank assignments and movement in supported Extreme trials, Savage raids and the Cloud of Darkness chaotic raid.
- Improved mechanic handling in Alexander, Omega and Eden encounters.

## 3.0.0.0 — 2026-11-01

- Expanded encounter coverage and automatic party assignments, including support for smaller groups where the mechanics permit it.

## 2.1.0.7 — 2026-10-31

- Improved Pas des Seul positioning and survival when continuing with remaining beasts.

## 2.1.0.6 — 2026-10-31

- Added visibility into virtual cooldown plans and Difficulty 3 strategies for the public Crewcible boards.
- Added Pas des Seul backup-team plans and clearer recorded progress indicators.
- Made encounter additions available under BMR's default Contributed filter.

## 2.1.0.5 — 2026-10-30

- Refreshed the public Crewcible package following beast-management and fight-continuation improvements.

## 2.1.0.4 — 2026-10-30

- Corrected beast handling in standard Crewcible runs and improved continuation after revival or rotation changes.

## 2.1.0.3 — 2026-10-30

- Updated the companion window's appearance and presentation.

## 2.1.0.2 — 2026-10-29

- Improved Crewcible mechanic handling, beast handoffs and continuation after revival or lost beasts.

## 2.1.0.1 — 2026-10-29

- Corrected repeated beast preparation and improved Sands revival and tank handoffs.

## 2.1.0.0 — 2026-10-28

- Expanded encounter corrections and BST support for the public Crewcible boards.

## Earlier public releases — 2026-10-24 to 2026-10-26

Versions 0.1.0.0 through 2.0.0.0 established the companion window, encounter controls, translations, public encounter additions, Praetorium timelines and bundled cooldown plans. Individual packages remain available in [Releases](https://github.com/McVaxius/BMRVariantLoader-Public/releases).
