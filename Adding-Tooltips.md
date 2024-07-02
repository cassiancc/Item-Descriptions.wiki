By default, the mod provides descriptions for all Vanilla Minecraft items - including supported April Fools versions, but it has been designed in a way that makes it extensible for use in modpacks. To add a tooltip to a block, just add the following entry to your mod or resource pack's language file.

`"lore.<namespace>:<youritemhere>": "A mysterious modded block."`

When adding new tooltips, its recommended to keep them two sentences or less to match the ones present in the original mod.

Some blocks and items have default translations (planks, slabs, stairs, etc.) to prevent you from having to create a basic description for every wood type in your mod. This translation is used when no tooltip is registered for the block, and can be overriden by having a more specific tooltip registered.