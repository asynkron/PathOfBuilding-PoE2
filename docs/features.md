# What Path of Building for PoE 2 does

Path of Building lets players **try a character change before spending points or buying gear**.
Start with an imported character, a saved build or a blank plan. Choose the conditions of a fight and see what changes.
The same calculation rules explain the current build and score alternatives.

Planning and calculations run locally. Importing an account character, sharing through a website and fetching trade listings use online services.

| Player question | Feature area |
| --- | --- |
| How do I start, keep or share a plan? | [Manage and share builds](#manage-and-share-builds) |
| What can I put on this character? | [Plan a character](#plan-a-character) |
| What happens against this enemy, with these allies? | [Model a fight](#model-a-fight) |
| How much damage can I deal or take, and why? | [Understand results](#understand-results) |
| Which change is worth making? | [Choose upgrades](#choose-upgrades) |

These are player goals. A feature can span several tabs, and a single tab can serve several goals.
Use the source links to trace each feature. See the [codebase rundown](rundown.md) for the file layout.
The [vertical slice migration plan](slices.md) maps these features to proposed owners and describes how to move one action at a time.

## Manage and share builds

| Feature | What the player can do | Start tracing |
| --- | --- | --- |
| Build library | Create, save, copy and organize local XML builds. Search by name or class, sort and reopen a build with its notes. | [Build list](../src/Modules/BuildList.lua), [SaveDB](../src/Modules/Build.lua#L2749), [Notes](../src/Classes/NotesTab.lua#L75) |
| Character import | Authorize account access. Import or refresh the passive tree and jewels separately from items and skills. Tree import also reads quest rewards. | [DownloadPassiveTree and DownloadItems](../src/Classes/ImportTab.lua#L817), [PoE API](../src/Classes/PoEAPI.lua) |
| PoB build sharing | Generate a code from the saved build format or upload it for a link. Open a shared plan as a new build, replace the current one or use it for comparison. | [Build Sharing controls](../src/Classes/ImportTab.lua#L132), [build sites](../src/Modules/BuildSiteTools.lua) |
| In-game guides | Annotate passives, gems and item slots. Export selected sets or one `.build` file per loadout for the game's BuildPlanner. This JSON carries slot guidance and omits the PoB combat configuration. Keep the XML or share code for further editing. | [BuildTable and WriteAllLoadouts](../src/Modules/BuildExportPoE2.lua#L286), [export examples](../spec/System/TestBuildExportPoE2_spec.lua) |

## Plan a character

| Feature | What the player can do | Start tracing |
| --- | --- | --- |
| Progression and passives | Choose class and ascendancy. Search the tree, allocate paths, choose node variants and socket jewels. Estimate the required level, check point budgets and preview refund costs. Copy or convert older trees. | [PassiveSpec](../src/Classes/PassiveSpec.lua#L1096), [Tree](../src/Classes/TreeTab.lua#L69), [EstimatePlayerProgress](../src/Modules/Build.lua#L1025) |
| Equipment and crafting | Paste an item, browse uniques and rare templates, or craft from a base. Adjust modifiers, rolls, quality, runes and anoints. Equip gear, charms and flasks, or keep items and sets for reuse across builds. | [Items](../src/Classes/ItemsTab.lua#L414), [item parsing](../src/Classes/Item.lua), [shared items](../src/Modules/Main.lua#L794) |
| Skills and minions | Combine skills with supports, change gem level and quality, enable groups and select a main skill. Choose spectres, beasts and minion skills. Gear and passives can grant additional skills. | [Skills](../src/Classes/SkillsTab.lua#L215), [OpenSpectreLibrary](../src/Modules/Build.lua#L1665), [granted skills](../src/Modules/CalcSetup.lua#L1886) |
| Weapon sets | Plan weapon swaps within a character. Assign passives and skills to sets and check which skills work with each weapon. | [GetEffectiveAllocationPath](../src/Classes/PassiveSpec.lua#L1067), [ReconcileSocketGroupWeaponSets](../src/Classes/SkillsTab.lua#L1555) |
| Loadouts | Keep several versions of a plan, such as leveling and endgame. Switch the tree, item set, skill set and configuration together. Names or tags link the sets. A single item, skill or configuration set can serve multiple trees. | [SyncLoadouts and SetActiveLoadout](../src/Modules/Build.lua#L637), [loadout examples](../spec/System/TestLoadouts_spec.lua) |

## Model a fight

| Feature | What the player can do | Start tracing |
| --- | --- | --- |
| Player conditions | Set quest rewards, skill behavior, buffs and charges. Try groups of custom modifiers. Keep alternative assumptions in configuration sets. | [Options](../src/Modules/ConfigOptions.lua), [BuildModList](../src/Classes/ConfigTab.lua#L1229) |
| Enemy settings | Choose enemy level and boss type. Adjust resistances, debuffs and incoming damage. These affect different sides of the calculation. | [Enemy Stats](../src/Modules/ConfigOptions.lua#L2017), [initEnv](../src/Modules/CalcSetup.lua#L849) |
| Party support | Generate a support build’s code with **Export Support** enabled. Import its effects in Party to model allied auras, curses and enemy modifiers. This works from a snapshot. | [Party](../src/Classes/PartyTab.lua), [application of effects](../src/Modules/CalcPerform.lua#L2267) |

## Understand results

| Feature | What the player can do | Start tracing |
| --- | --- | --- |
| Damage | Inspect hits, triggers, ailments and damage over time for the player or a minion. Select which skill groups contribute to **Full DPS**. The main skill has its own result. | [Offence](../src/Modules/CalcOffence.lua#L670), [triggers](../src/Modules/CalcTriggers.lua), [calcFullDPS](../src/Modules/Calcs.lua#L271) |
| Survival and resources | Estimate the largest hit the character can take by damage type, effective hit pool and recovery. Check costs, reservations and remaining resources such as Spirit. | [Defence](../src/Modules/CalcDefence.lua#L2188), [sidebar stats](../src/Modules/BuildDisplayStats.lua#L140) |
| Stat breakdowns and warnings | Trace a value to its sources, pin details while editing and spot exceeded limits. The sidebar uses Effective DPS. Calcs can show another skill, actor or mode, including unbuffed and in-combat estimates. | [Calcs](../src/Classes/CalcsTab.lua#L166), [breakdowns](../src/Classes/CalcBreakdownControl.lua), [InsertItemWarnings](../src/Modules/Build.lua#L2516) |

## Choose upgrades

| Feature | What the player can do | Start tracing |
| --- | --- | --- |
| Preview and rank changes | Hover to see stat differences. Rank items and gems for this build. Use the tree heatmap for individual nodes and the Power Report for the cost and benefit of reaching them. | [PowerBuilder](../src/Classes/CalcsTab.lua#L570), [gem ranking](../src/Classes/GemSelectControl.lua#L393), [item ranking](../src/Classes/ItemDBControl.lua#L252) |
| Build comparison | Load a reference and compare its stats, tree, items, skills, calculations and settings. Estimate individual changes on the primary build. Bring items, passive trees or configuration values into the primary build. Tree copies from a reference omit jewels. | [Compare](../src/Classes/CompareTab.lua#L185), [reference loader](../src/Classes/CompareEntry.lua#L64) |
| Trade search | Find items similar to one in either build or weight a search by desired stats. Signed-out players can generate search links. With authorization, fetch listings, rank them by impact and price, and import candidates. | [Buy Similar](../src/Classes/CompareBuySimilar.lua#L294), [query generation](../src/Classes/TradeQueryGenerator.lua#L874), [result scoring](../src/Classes/TradeQuery.lua#L887) |

## Where the features meet

**What belongs to a build?** [Build](../src/Modules/Build.lua#L519-L605) coordinates the editor and delegates XML sections to the tabs in `self.savers`.
[Shared gear and preferences](../src/Modules/Main.lua#L794) live in application settings. Comparison references are temporary.
[CompareEntry](../src/Classes/CompareEntry.lua#L107-L127) creates an empty party and skips the reference's saved Party section.
That can explain a different result when opening the same reference as a regular build.

**Why do jewels behave differently when copying a tree?** Each socket refers to an item ID in its own build.
This is why the editor loads items before trees.
[Copying within a build](../src/Classes/TreeTab.lua#L653-L663) preserves those IDs.
[Copying from a comparison](../src/Classes/CompareTab.lua#L1385-L1403) leaves them behind because the destination has its own item list.

**Why can equipping an item change the skill list?** [CalcSetup](../src/Modules/CalcSetup.lua#L1886-L1906) collects skills granted by items and passives.
During the main calculation it can create groups in the Skills editor.
[CalcsTab](../src/Classes/CalcsTab.lua#L509-L516) checks weapon-set assignments and can run the main calculation again if they change.
When replacing skills on [character reimport](../src/Classes/ImportTab.lua#L1365-L1398), matching groups can retain choices such as Full DPS inclusion.
Default skills follow their current equipment. The [Parry examples](../spec/System/TestImportReimport_spec.lua#L390) show why the weapon set matters.

**How do stat changes reach different screens?** [Build](../src/Modules/Build.lua#L1396-L1410) responds to `buildFlag` by refreshing results.
[CalcsTab](../src/Classes/CalcsTab.lua#L491-L531) requests separate outputs for the sidebar (`MAIN`) and detailed view (`CALCS`).
For example, the [Rattling Sceptre case](../spec/System/TestBuildDisplayStats_spec.lua#L49) traces 100 additional Spirit back to the equipped weapon.

**What makes a preview useful?** [getMiscCalculator](../src/Modules/Calcs.lua#L91) supplies a baseline and a function for trying changes (`CALCULATOR`).
Tree, gem, equipment, comparison and trade tools use that same mechanism.
For example, [previewing a bow](../spec/System/TestMiscCalculator_spec.lua#L83-L96) removes an incompatible off-hand focus from the calculation but keeps a compatible quiver.
That distinction can change the defensive value of an upgrade.

## What supports the planner

- [Data](../src/Modules/Data.lua) loads skill, gem and item definitions. [GameVersions](../src/GameVersions.lua) identifies tree versions. The [developer exporter](../src/Export/Main.lua) builds game data for the planner. For example, [this script](../src/Export/Scripts/buildplanner.lua) supplies the slot mapping used by in-game guide export.
- [ModParser](../src/Modules/ModParser.lua) translates modifier text into rules. [ModDB](../src/Classes/ModDB.lua) groups them by stat. [CalcPerform](../src/Modules/CalcPerform.lua) applies effects and runs the offence and defence calculations.
- [Launch](../src/Launch.lua) handles startup and update checks. [HeadlessWrapper](../src/HeadlessWrapper.lua) runs the application with graphics stubs for [system tests](../spec/System/).

## Refining this map

First pass against `dev` at `187195393`. When tracing a change, find the action a player can take, the state it affects and a visible result.
Update the matching row and link a source or example. Split a row when the player can make two independent decisions.

Check reachability before adding a feature. The [public build browser](../src/Modules/BuildList.lua#L100) is disabled.
The [Tree tab](../src/Classes/TreeTab.lua#L640) disables standalone tree import and export buttons. The [Timeless Jewel finder button](../src/Classes/TreeTab.lua#L191-L195) is commented out.
Character import and PoB build sharing have separate entry points.

One question to revisit is when a preview should match the result after applying a change.
For a passive, distinguish the [single node from its whole path](../spec/System/TestPowerReport_spec.lua#L41).
For a support gem, check whether [other skills also change](../spec/System/TestFullDPSCache_spec.lua#L92-L111).
