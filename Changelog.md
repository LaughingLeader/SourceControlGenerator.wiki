# 1.6.0.0

## Localization Editor

### LSF Support

The localization editor can now parse LSF files in Public/../RootTemplates, Mods/../Globals, and Mods/../Levels. 
All three of these can be enabled/disabled in the localization editor settings (Note: Restart the Localization Editor to make it load the other data).

*Levels/ data is disabled by default since loading data from certain adventure mods could potentially take a significant amount of time.*

* LSF translated string keys can now be edited.
* Handles can be generated.

#### Limitations

##### Can't add entries to LSF files

This requires more work since the type of root template / object dictates what's available (items get UseDescription / GM Spawn Section for instance).

##### Can't Link to an External File

This will take additional work as well, since the format of the tsv may need to be more specific than Key/Content (something like File/Attribute/Value).

### Misc

* Huge performance gain by disabling TabControl virtualization. The "All" tab in particular now loads super fast after initial creation, when dealing with large amounts of data.
* Fixed keybindings not working in some circumstances.
* Select All / Deselect All now modifies its behavior when focused in a text box.
* Added right click -> Generate New Handle to the handle textbox.
* Added "Replace ResStr Handles" button to "Generate Handles". This is for replacing default unset handles created in lsf files.