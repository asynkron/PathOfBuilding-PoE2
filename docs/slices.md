# Vertical slice migration plan

Organize the [18 player features](features.md) into **14 folders under `src/Features/`**. Keep the nine editor tabs, one editable build and one calculation engine. Start with [exporting an in-game guide](#1-export-an-in-game-guide).

This is a proposal based on `dev` at `9c5e1907c`. The links point to current code. The folder names describe the intended destination. Create each folder when its first action moves.

[Feature owners](#where-each-feature-goes) · [Shared code](#what-stays-shared) · [Edits and documents](#how-slices-work-together) · [Migration order](#migration-order) · [Completion checks](#completion-checks)

## How to place a change

1. **Name the player action and its visible result.** Follow the button, shortcut or import through validation, decisions, state changes and feedback. Keep that behavior together even when several screens offer it.
2. **Find who owns each choice.** Only that slice edits it, handles its undo behavior and knows how to read and write its saved fields. Other slices request an edit or read the values they need.
3. **Separate coordination from ownership.** Loadouts selects four sets. Equipment still decides whether an item fits a slot. The build session schedules a refresh once the selections agree.
4. **Share a rule when callers need the same answer.** The engine calculates a stat change. Tree can divide it by path cost. Trade can weigh it against price. Keep those decisions with their callers.

For example, adding **Buy Similar** to another screen changes `Trade`. Applying a purchased item changes `Equipment`. Changing how the item affects armour belongs in the shared defence calculation.

## Where each feature goes

The five player goals below are navigation headings. Each folder sits directly under `src/Features/`. A source file can appear in several rows because different actions will move separately.

### Manage and share builds

| Feature | Folder | Code to extract and responsibility |
| --- | --- | --- |
| Build library | `BuildLibrary` | [BuildList](../src/Modules/BuildList.lua), `BuildListHelpers`, build and folder controls, [NotesTab](../src/Classes/NotesTab.lua) and [Build file operations](../src/Modules/Build.lua#L2694-L2805). Find, create, organize, save and reopen local builds. Coordinate XML sections and report file errors. |
| Character import | `CharacterImport` | [Character selection and downloads](../src/Classes/ImportTab.lua#L607), quest matching, item conversion and [reimport](../src/Classes/ImportTab.lua#L1118). Turn an account response into requested edits. Keep tree and jewels separate from items and skills. |
| PoB build sharing | `BuildSharing` | [Code and link controls](../src/Classes/ImportTab.lua#L132-L352) and [BuildSiteTools](../src/Modules/BuildSiteTools.lua). Encode the current XML, upload, download and decode. Hand the document to the chosen destination. |
| In-game guides | `GuideExport` | [BuildPlanner controls](../src/Classes/ImportTab.lua#L354-L531) and [BuildExportPoE2](../src/Modules/BuildExportPoE2.lua). Select sets, collect metadata, format game JSON, confirm overwrites and report each file result. Tree, Skills and Equipment retain the notes on their own entries. |

### Plan a character

| Feature | Folder | Code to extract and responsibility |
| --- | --- | --- |
| Progression and passives | `PassiveTree` | [TreeTab](../src/Classes/TreeTab.lua), [PassiveSpec](../src/Classes/PassiveSpec.lua), tree view, mastery and spec controls, [progress estimates](../src/Modules/Build.lua#L1025) and [power reports](../src/Classes/CalcsTab.lua#L570). Own class, level, ascendancy, allocations, paths, socket references, conversions and point costs. |
| Equipment and crafting | `Equipment` | [ItemsTab](../src/Classes/ItemsTab.lua), [Item](../src/Classes/Item.lua), item and shared-item controls, `ItemSetService`, `NotableDBControl` and item-specific parts of `ItemTools` and `ItemSlotHelper`. Parse, craft, store, equip and replace items. Own slot validity, item IDs, runes, anoints and the selected weapon pair. |
| Skills and minions | `Skills` | [SkillsTab](../src/Classes/SkillsTab.lua), `SkillsSetService`, skill, gem and minion controls, `GemTooltip` and [Build's minion selectors](../src/Modules/Build.lua#L1665). Own groups, supports, granted-skill matching, main skill, minion choices and Full DPS inclusion. |
| Weapon sets | `WeaponSets` | [Skill eligibility](../src/Classes/SkillsTab.lua#L1434-L1592), [available sets](../src/Classes/ItemsTab.lua#L1632) and the decision behind [reconciliation](../src/Classes/CalcsTab.lua#L509-L516). Resolve usable sets from equipped weapons, per-set passives and skill requirements. Return allowed choices to Skills. |
| Loadouts | `Loadouts` | [Build's loadout functions](../src/Modules/Build.lua#L637-L1022), [BuildSetService](../src/Classes/BuildSetService.lua), `BuildSetListControl` and the management popup. Match names and tags, list, activate, create, copy, rename, delete and reorder linked sets. |

**A loadout picks a tree, item set, skill set and configuration.** A weapon swap changes which weapons, passives and skills apply inside that plan. It does not activate a different loadout.

### Model a fight

| Feature | Folder | Code to extract and responsibility |
| --- | --- | --- |
| Player conditions and Enemy settings | `Encounter` | [ConfigTab](../src/Classes/ConfigTab.lua#L1229), [ConfigOptions](../src/Modules/ConfigOptions.lua), `ConfigModBrowser` and config set controls and service. Translate quest rewards, buffs, custom modifiers, boss settings and incoming hits into paired player and enemy inputs. |
| Party support | `Party` | [PartyTab](../src/Classes/PartyTab.lua) and the [Export Support choice](../src/Classes/ImportTab.lua#L556-L585). Publish a support snapshot or import selected ally effects. The engine applies them to the appropriate actors. |

### Understand results

| Feature | Folder | Code to extract and responsibility |
| --- | --- | --- |
| Damage, Survival and resources, Stat breakdowns and warnings | `StatInspector` | [CalcsTab](../src/Classes/CalcsTab.lua), [Build's sidebar](../src/Modules/Build.lua#L2206-L2587), `BuildDisplayStats`, `CalcSections`, section and breakdown controls. Select the displayed actor, skill and mode. Explain results, pin details and show warnings. |

### Choose upgrades

| Feature | Folder | Code to extract and responsibility |
| --- | --- | --- |
| Preview and rank changes | Each caller | [Tree paths](../src/Classes/CalcsTab.lua#L753) belong to `PassiveTree`, [items](../src/Classes/ItemDBControl.lua#L252) to `Equipment`, [gems](../src/Classes/GemSelectControl.lua#L393) to `Skills`. `Encounter`, `Compare` and `Trade` own their respective alternatives. All use the [same evaluator](../src/Modules/Calcs.lua#L91). |
| Build comparison | `Compare` | [CompareTab](../src/Classes/CompareTab.lua), [CompareEntry](../src/Classes/CompareEntry.lua), `CompareCalcsHelpers` and `ComparePowerReportListControl`. Load a temporary reference, show differences and request individual changes from the destination owner. |
| Trade search | `Trade` | [TradeQuery](../src/Classes/TradeQuery.lua), [query generation](../src/Classes/TradeQueryGenerator.lua), requests, rate limiting, weights, trade-specific helpers and [CompareBuySimilar](../src/Classes/CompareBuySimilar.lua). Generate links, fetch and rank listings, then send selected candidates to Equipment. |

## What stays shared

| Existing code | Keep here | Move out as callers migrate |
| --- | --- | --- |
| [Main](../src/Modules/Main.lua) and [Build](../src/Modules/Build.lua#L519-L605) | Startup, list and editor modes, screen layout, active session, settings storage, wiring and refresh scheduling. | Loadout matching, file decisions, sidebar rules and feature popups. Equipment manages the shared gear stored in application settings. |
| [Calcs](../src/Modules/Calcs.lua), `CalcBase`, `CalcSetup`, `CalcPerform`, skill, trigger, offence, defence and breakdown modules | Resolve game rules and return outputs, contributing sources, warnings and grants. Keep the same rules for the editor, comparisons and previews. | Edits to skill groups, calls into controls and decisions about how to rank or display results. |
| [Data](../src/Modules/Data.lua), `GameVersions`, `StatDescriber`, `ModParser`, `ModTools`, `ModStore`, `ModList`, `ModDB` | Versioned definitions, modifier parsing, storage and evaluation. Keep generated `Data/` and `TreeData/` in place. | Choices about which conditions to enable, items to keep or warnings to show. |
| [Common](../src/Modules/Common.lua), generic controls, tooltips, search and `UndoHandler` | Class loading, drawing, input handling, reusable formatting and undo machinery. | Labels, validation, undo boundaries and interactions specific to one action. |
| [Launch](../src/Launch.lua), update scripts, [PoEAPI](../src/Classes/PoEAPI.lua), `LaunchServer.lua` and runtime | Startup, updates, OAuth, transport and platform access. Supply file, clipboard and network operations to callers. | Decisions about a failed download, an overwrite, a trade query or a character refresh. |

Leave [developer data export](../src/Export/Main.lua), [headless startup](../src/HeadlessWrapper.lua), [system specs](../spec/System/) and release tooling in their existing locations. The developer exporter supplies game data. `GuideExport` writes player guides.

Preserve [disabled entry points](features.md#refining-this-map). Leave the public build browser with the library and the standalone tree exchange and Timeless Jewel finder with the tree. Keep [pasted character JSON](../src/Classes/ImportTab.lua#L242) restricted to development mode.

Check callers before moving a helper. For example, [quest matching](../src/Classes/ImportTab.lua#L829-L835) and [item comparison](../src/Classes/CompareTab.lua#L3636) both use modifier text functions from [TradeHelpers](../src/Classes/TradeHelpers.lua#L82). Extract those functions together if needed. Keep trade URL encoding and listing policy in Trade.

## How slices work together

### Edits and previews

The application wires ordinary Lua functions together. A control calls its slice with the selected values. The slice validates the action, asks other owners for any dependent edits and reports the result. A control must never update a different tab's widgets to communicate a choice.

When two slices appear to need each other, let the caller coordinate them. For example, the Import screen asks BuildSharing to decode a link. It passes the resulting XML to Compare when the player chooses comparison. BuildSharing has no reason to construct Compare or change the active tab.

For a committed edit, preserve [Build's invalidation and revision handling](../src/Modules/Build.lua#L1396-L1410). Keep [BuildOutput](../src/Classes/CalcsTab.lua#L491-L531) in charge of the refresh until its callers have migrated.

1. Evaluate `MAIN` for the sidebar. If skill assignments change, invalidate the old result and repeat the main pass. Publish the settled `mainEnv` before `CALCS` reads it.
2. Evaluate `CALCS` for the detailed view's actor, skill and mode. Keep the sidebar's Effective result distinct. Full DPS combines the groups the player included.
3. Obtain a fresh calculator and baseline from `getMiscCalculator` for `CALCULATOR` trials. Discard old baselines when their inputs change. Import and comparison also refresh outside the normal frame loop.

For a preview, evaluate a candidate against that baseline. Reuse unchanged inputs. Discard trial state on success, cancellation or error. Do not write to the editable build, undo history or saved selections. Applying the candidate goes through the normal edit function.

### Documents and saved choices

Keep the existing [XML envelope](../src/Modules/Build.lua#L2694-L2773). A folder change must leave existing builds and share codes readable.

| Stored data | Owner and compatibility rule |
| --- | --- |
| `PathOfBuilding2`, `Build`, `Notes` | BuildLibrary coordinates the document and notes. Read the header first. Keep level and class with PassiveTree, main group and minion lists with Skills. Preserve [saved MAIN stats and CALCS buff lists](../src/Modules/Build.lua#L1189-L1262). |
| `Items`, `Tree`, `TreeView`, legacy `Spec` | Equipment resolves item IDs. PassiveTree stores the node-to-item links. [Defer tree loading](../src/Modules/Build.lua#L564-L605) until items exist, then run `PostLoad` hooks and legacy settings conversion before calculating. |
| `Skills`, `Config`, `Party`, `Calcs` | Skills, Encounter, Party and StatInspector each handle their section. Retain the section names, IDs, defaults and set order. Resolve loadouts from the existing sets. |
| [`Import`](../src/Classes/ImportTab.lua#L556-L591) | Keep one XML section. CharacterImport supplies realm, league and account/character hashes. BuildSharing supplies the import link. Party supplies `exportParty`. GuideExport supplies `useGeneratedItemText`, which defaults to true when absent. |

Preserve the different ways of using a document. Saving writes a local file and clears modified flags on success. Sharing serializes unsaved changes in memory. Compare loads a separate reference [without its saved Party effects](../src/Classes/CompareEntry.lua#L107-L127). Guide export writes `.build` JSON without the combat configuration.

## Migration order

Take one action at a time within each step. Keep the existing screen usable. The linked specs are starting points for verification. The manual checks below also cover behavior outside those specs.

### 1. Export an in-game guide

Start here because both buttons produce inspectable files without changing combat formulas. Today [GetLoadouts](../src/Modules/BuildExportPoE2.lua#L264-L282) filters a formatted dropdown. The [overwrite prompt](../src/Classes/ImportTab.lua#L455-L471) and [writer](../src/Modules/BuildExportPoE2.lua#L330-L365) compute destinations separately.

1. Extract an ordered selection query alongside [SyncLoadouts](../src/Modules/Build.lua#L637-L776). Have the menu and exporter read the same list. Only the menu adds headings and commands. Preserve the plain name, tagged name, tree index and version, item, skill and config set IDs. The current `loadoutsList` omits tagged entries.
2. Add `src/Features/GuideExport/Export.lua`. Accept one selected combination or the ordered loadouts, their data, metadata and destination. Map `specId` to the exporter's `specIndex`. Keep tags in `fileName`. Preserve the exact user path for a single export.
3. Prepare the destinations once. For all loadouts, sanitize names, retain the tree version suffix and reject duplicate paths case-insensitively before writing. Use the same destinations for existence checks, confirmation and writes.
4. Keep both buttons on Import. Pass file operations into the export action. Cancellation must leave every file untouched. Report successful files and individual failures. Keep paths masked by default. Keep [slot text previews](../src/Classes/ItemSlotControl.lua#L43-L51) consistent with exported hints.
5. Move the control callbacks and JSON formatting into the folder as each becomes independent. Split out `View.lua` and `Format.lua` only if useful. Remove the old dropdown scan and duplicate path calculation.

The first change can stop after step 1. Update the [tagged loadout example](../spec/System/TestBuildExportPoE2_spec.lua#L343-L368) to exercise the selection query instead of constructing a fake menu. Preserve all assertions about names, paths and write results. Verify the dropdown order in PoB.

**Check** [guide export](../spec/System/TestBuildExportPoE2_spec.lua) and [option persistence](../spec/System/TestImportTab_spec.lua#L223). Export `Leveling {a}` and `Leveling {b}` to distinct files. Verify that `Boss/A` and `Boss:A` collide with zero writes. Cancel an overwrite. Check that explicit notes win over generated text.

### 2. Manage linked loadouts

Move the selection query into Loadouts along with name and tag matching. Migrate activation first, then copy, rename, reorder and deletion. Reuse the individual set operations. Defer synchronization until all four selections are applied. Remove forwarding methods in `BuildSetService` as callers switch.

**Check** [loadouts](../spec/System/TestLoadouts_spec.lua). Switch between linked trees. Delete one when both use the only item, skill and configuration sets. All three shared sets and their contents must survive.

### 3. Isolate previews one caller at a time

Start with one [trade listing](../src/Classes/TradeQuery.lua#L887) and compare its score with a fresh calculation. Then migrate item replacements, node and path estimates, configuration changes, gems and comparison candidates. Replace [temporary live gem edits](../src/Classes/GemSelectControl.lua#L61-L102) with trial inputs. Keep fast ranking separate from full hover details. The [Full DPS cache](../src/Modules/Calcs.lua#L105-L115) currently assumes in-place gem edits without overrides. Verify results against a fresh pass before reusing it for trial inputs.

**Check** [off-hand compatibility](../spec/System/TestMiscCalculator_spec.lua#L83-L96), [path cost](../spec/System/TestPowerReport_spec.lua#L41), [gem selection](../spec/System/TestGemSelectControl_spec.lua), [Full DPS](../spec/System/TestFullDPSCache_spec.lua) and [trade scoring](../spec/System/TestTradeQuery_spec.lua). Cancel a trial and exercise a failed calculation. Compare the saved choices and undo state before and after. Match preview and apply using the same actor, mode and inputs.

### 4. Separate tree, gear, skills and weapon eligibility

Start with one socket. Replace [TreeTab's writes to Items controls](../src/Classes/TreeTab.lua#L544-L582) with both screens reading the active tree and resolved item. Then migrate path allocation, gear edits and skill group edits independently. Keep path legality in [PassiveSpec](../src/Classes/PassiveSpec.lua#L1067).

Next, keep [grant discovery](../src/Modules/CalcSetup.lua#L1886-L1906) in the engine and move [group creation and restoration](../src/Modules/CalcSetup.lua#L2003-L2028) to Skills. Skills matches groups and preserves supports. WeaponSets resolves valid assignments. Only Skills commits a required correction after an edit.

**Check** [tree](../spec/System/TestTreeTab_spec.lua), [equipment](../spec/System/TestItemsTab_spec.lua), [skills](../spec/System/TestSkillsTab_spec.lua) and [weapon points](../spec/System/TestWeaponSetPoints_spec.lua). Repeat the [Falling Thunder swap](../spec/System/TestSkills_spec.lua#L1909-L1933). Move the quarterstaff from set 1 to set 2 and equip a bow in set 1. The skill and its result should follow the staff. Include a [third set](../spec/System/TestSkills_spec.lua#L2169).

### 5. Separate encounter inputs from result presentation

Move one configuration option through to its player and enemy modifiers. Preserve the engine's usage information for option visibility. Extend to custom modifiers, quest rewards and configuration sets. For StatInspector, start with [explaining one sidebar value](../src/Modules/Build.lua#L2235-L2382). Reuse the breakdown index. Then move pinned details, warnings and the detailed Calcs view. Keep the formula and source data in the engine.

**Check** [configuration](../spec/System/TestConfigTab_spec.lua), [custom modifiers](../spec/System/TestCustomModControl_spec.lua), [sidebar](../spec/System/TestBuildDisplayStats_spec.lua#L49) and [overlays](../spec/System/TestCalcSectionOverlay_spec.lua). Trace the Rattling Sceptre's additional 100 Spirit. Change the detailed view's actor or mode and verify the sidebar still explains its own value.

### 6. Separate local files, sharing, party and character import

Move local search and open first, then save and reopen with notes. Reuse the document reader for shared codes. Route decoded builds to open, confirmed replacement or comparison. Let Party read just the exported effects. Keep the desktop `pob2://` entry point working.

Move character downloads separately. For tree import, send jewel data to Equipment, allocations to PassiveTree and quest choices to Encounter. For items and skills, resolve gear before matching groups. Keep matching Full DPS and enabled choices while allowing default skills to follow current equipment.

**Check** [library](../spec/System/TestBuildListHelpers_spec.lua), [party stats](../spec/System/TestPartyTab_spec.lua), [quest import](../spec/System/TestImportTab_spec.lua#L282) and [character reimport](../spec/System/TestImportReimport_spec.lua#L390). Reopen a legacy build with a jewel. Share an unsaved change, cancel replacement, then open the code as a new build. Verify the original file stayed unchanged.

### 7. Finish comparison and trade

Reuse library reads and code decoding for references. Move each difference view and copy action separately. Keep [jewel IDs on a local tree copy](../src/Classes/TreeTab.lua#L653-L663) and [drop foreign IDs on a reference copy](../src/Classes/CompareTab.lua#L1385-L1403). Give Items and Compare one Buy Similar action that opens a search URL. Migrate weighted search separately, keeping authorized listing retrieval and ranking optional.

**Check** [comparison calculations](../spec/System/TestCompareCalcs_spec.lua), [item jewels](../spec/System/TestCompareItemJewels_spec.lua), [Buy Similar](../spec/System/TestCompareBuySimilar_spec.lua), [query generation](../spec/System/TestTradeQueryGenerator_spec.lua) and [requests](../spec/System/TestTradeQueryRequests_spec.lua). Compare a build with saved Party effects. Generate a signed-out search link. Use a recorded listing to verify ranking before applying it through Equipment.

## Completion checks

- The original control calls the new behavior. No other tab needs to inspect its dropdown text, write its controls or duplicate its decision. Remove temporary forwarding code after migrating the final caller.
- Both desktop and headless startup load the same implementation. [The class loader](../src/Modules/Common.lua#L69-L85) expects `new("Foo")` to find `Classes/Foo.lua`. Keep those entry points initially. Load ordinary modules explicitly, for example `require("Features.GuideExport.Export")`. Check [release packaging](../manifest.cfg) when paths change.
- Run the closest existing spec from the repository root and repeat the player action plus a nearby unaffected case in PoB. For shared changes run the full suite. Follow [AGENTS.md](../AGENTS.md) before adding any test cases and [CONTRIBUTING.md](../CONTRIBUTING.md) for development setup. Never hand-edit generated data.
- For hot paths, measure a representative build before and after. Keep calculations out of per-frame labels and avoid copying a whole build per hover.
- Update the relevant [feature map](features.md) links and this plan as ownership moves. Record any remaining callers and the next action to migrate.

For the guide pilot, run the focused spec first. The second command covers shared changes.

```sh
docker compose run --rm busted-tests busted --lua=luajit ../spec/System/TestBuildExportPoE2_spec.lua
docker compose run --rm busted-tests
```
