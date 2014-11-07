release-20140722 to release-20141029
------------------------------------

*Note:* The last parameter (20140722 in this case) is the old version you want to upgrade **from**. It can be any date in between, but not earlier than 20131226.

*Upgrading a mod:*

1. Edit your mod.yaml to match the base cnc or ra mods. *TODO: list the actual changes*
2. Run `OpenRA.Utility.exe <your mod id> --upgrade-mod 20140722` to automatically apply the majority of the rule changes you will need. Any maps in the directories referenced by your mod.yaml will also be converted.
3. Apply the manual changes described below to your mod and any included maps.

*Upgrading a map:*

1. Run `OpenRA.Utility.exe <mod id for map> --upgrade-map <path/to/map> 20140722` to automatically apply the majority of the rule changes.
2. Apply the manual changed described below.

*Manual changes:*

* `Owner: none` is no longer supported for making actors unbuildable.  Use `Prerequisites: ~disabled` instead.
* The `RequiresTech` tag for hospital healing is no longer supported, and must be changed to using `RequiresUpgrade`.  Refer to the ra and cnc mods to see how this is now done.