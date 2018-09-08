# Preset Window
In the settings window you configure presets, retrieves your playlists and
retrieves the Youtube categories allowed to be used in your region. (More
details on the categories in the localize categories wiki page).

(Version 1.1+) If you attempt to close this window while one or more presets is in edit mode
you will get a warning dialog asking for confirmation. If you select yes to close the window all
unsaved changes to your presets will be lost. If you select no the window will remain open and you
can save the presets before clicking the close button again.

### Main UI Elements
The following buttons and fields are always visible in this window.

**Tips**: Opens a dialog explaining a few things you can do and things you
should not do.

**Localize Categories**: Needs to be done once before videos can be uploaded.
See the localize categories wiki page

**Refresh Playlists**: (Version 1.0)
Downloads a list of your playlists from Youtube
so they can be used in presets and uploads. (Limited to max 25, if
you have more then 25 some of them will not be included. For better playlist
support [please download a newer version of the program](https://github.com/Stekeblad/Stekeblads-Video-Uploader/releases).)
If you have not given the program permission to access your Youtube account yet
you will be asked to do so first.

**Manage Playlists**: (Version 1.1+) Replaces the refresh playlists button.
Opens the [Manage Playlists window](https://github.com/Stekeblad/Stekeblads-Video-Uploader/wiki/Manage-Playlists)
to allow you to get your playlists, create new and
change which of them to show in the playlist drop downs.

**New Preset Name**: If you want to create a new preset, write its name here
and click on the Add New Preset button to the right. (In version 1.2+ you
can also press enter to add a new preset instead of pressing the button)

**Add New Preset**: If the New Preset name field is not empty, and is not identical
to the name of a existing preset, a new preset will be created with that name with
editing enabled.

### Preset Buttons
The following buttons affect a single preset and are not visible all at the
same time on a single preset.

**Cancel**: Reverts the preset to the state it was in then the edit button was clicked
and disables editing.

**Clone** (version 1.2+): Creates a new preset identical of the clicked preset and
enables the copy for editing.

**Edit**: Makes, title, description etc. editable.

**Delete**: Shows a confirmation dialog and ask if you want to delete this preset.
If you select yes it will be deleted, otherwise it will not.

**Save**: Saves the changes made to a preset and disables editing.