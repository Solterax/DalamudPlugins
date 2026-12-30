# Solterax's Dalamud plugins

Add this one URL to Dalamud to browse and install plugins from this catalogue:

```text
https://raw.githubusercontent.com/Solterax/DalamudPlugins/main/pluginmaster.json
```

In game, open `/xlsettings`, go to **Experimental → Custom Plugin Repositories**, add the URL and enable it, then save. Open `/xlplugins` to install plugins or check for updates.

| Plugin | Description | Source and releases |
| --- | --- | --- |
| CC Daily Goal | Track daily Crystalline Conflict matches against a personal target. | [CC Daily Goal](https://github.com/Solterax/CCDailyGoal) |
| Craft Pivot | Plan each step with live conditions or enable Auto for one craft. | [Craft Pivot](https://github.com/Solterax/CraftPivot) |
| Duty Picker | Queue a duty for a set number of runs and stop after the current run. | [Duty Picker](https://github.com/Solterax/DutyPicker) |
| Utility Belt | Configure command tweaks, enter up to 999 in gil shop rows, flag traders and manage plugins and Free Company membership. Use only one XL Update provider. | [Utility Belt](https://github.com/Solterax/FCCommands) |
| GearScout | Build gear and glam lists, track owned and missing pieces, and highlight missing loot. | [GearScout](https://github.com/Solterax/GearScout) |
| Retainer Outfitter | Collect or recall ventures and equip saved retainer gear. | [Retainer Outfitter](https://github.com/Solterax/RetainerOutfitter) |
| Retainer Transfer | Deposit and withdraw items in bulk between your inventory and the open retainer. | [Retainer Transfer](https://github.com/Solterax/RetainerTransfer) |
| Saddlebag Manager | Deposit and withdraw items in bulk between inventory and the Chocobo Saddlebag. | [Saddlebag Manager](https://github.com/Solterax/SaddlebagManager) |
| Workshoppa | Manage company workshop projects and turn in materials. | [Workshoppa](https://github.com/Solterax/DalamudPlugins/releases/tag/Workshoppa-v9.17.19) |
| XL Update | Check and install plugin updates with /xlcheck and /xlupdate. | [XL Update](https://github.com/Solterax/XLUpdate) |

If you already use the GearScout-specific feed, replace that URL with the shared URL. GearScout keeps its existing internal name, releases and local configuration. The old feed remains available for existing users.

## Add a plugin

Keep each plugin's source and releases in its own repository. Publish its Dalamud index as a public HTTPS JSON array, including a unique `InternalName`, version and install/update ZIP links. Add that index URL to `sources.json`, update the table above and push. One feed can also contain multiple plugins.

The refresh workflow runs on source-list changes, manual dispatch, and a schedule every 30 minutes (GitHub may delay scheduled runs). It merges entries by `InternalName` and preserves other plugins. Duplicate names across incoming feeds or invalid entries fail the refresh and leave the published catalogue intact. Entries absent from feeds are kept; to retire a plugin, remove its source and remove or hide its entry explicitly.

After publishing a plugin release, refresh immediately with:

```powershell
gh workflow run refresh.yml --repo Solterax/DalamudPlugins
```

Or choose **Actions → Refresh plugin catalogue → Run workflow** on GitHub. A feed must point to an uploaded, published release before refreshing it here.

To check or refresh locally, use PowerShell 7:

```powershell
./Test-Catalogue.ps1
./Refresh-Catalogue.ps1
```

The catalogue contains public plugin metadata and download links. Character settings and inventories stay in each plugin's local configuration.
