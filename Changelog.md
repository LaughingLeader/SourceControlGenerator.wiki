# 1.6.1.0

## Text Generator

* Fixed relative file paths not loading.
* Fixed bug with deleting presets.

## Misc

* Added a new menu item: Help => Check for Updates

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

### Misc Editor Tweaks

* Huge performance gain by disabling TabControl virtualization. The "All" tab in particular now loads super fast after initial creation, when dealing with large amounts of data.
* Fixed keybindings not working in some circumstances.
* Select All / Deselect All now modifies its behavior when focused in a text box.
* Added right click -> Generate New Handle to the handle textbox.
* Added "Replace ResStr Handles" button to "Generate Handles". This is for replacing default unset handles created in lsf files.
* Tweaked XML export entry sorting, based on exported extras like key/source.
* Rows can now be sorted by column.
* `ls::TranslatedStringRepository::s_HandleUnknown` handles are gray now, to distinguish handles that should be generated.

## Text Generator

* Fixed relative files not loading (pathing bug).
* Fixed a crash when adding a new keyword.
* Presets can now be renamed in the combobox.
* Padding is now 0 for single digits / no padding, 1 for an extra zero (01), and so on.

## Main Program

* Added a "Release" button for packaging + zipping up projects. Appends the project's version to the zip file. Nexus releases just became a little bit easier.
* Auto-updating is now a thing. You'll still need to download this version, if you used SCG previously.
* Updated internal libraries.
* Tweaked column sorting so it's more coherent (sorting by Modified Date initially sorts it by test first for instance).