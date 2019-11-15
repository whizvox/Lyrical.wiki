# The Editor

The editor has many features to make editing karaoke charts easy and intuitive.

## Accessing the Editor

The editor can be accessed one of two ways: [[importing a new song|importing]] or pressing `F1` when selecting a song in the [[song selection menu|song-selection]]. Gaining access to the editor will create a temporary `.wav` file in the `/cache` directory of wherever your Lyrical jar file is located. This is used because skipping through `.ogg` and `.mp3` files (at least, as of the current version) can be both slow and extremely imprecise. This wav file is generated via ffmpeg, so you'll experience a bit of lag when this happens.

## Saving

Any changes made in the editor can be written to the disk by pressing `[Ctrl]`+`[S]`. This will use the song's artist, title, and charter to create a directory name in which to store the song's contents in the format of `<artist> - <title> (<charter>)`. If the directory that the song is currently stored in doesn't match, the directory is renamed. It's usually a good idea to immediately set the appropriate metadata when starting a new project.

Making any sort of changes in the editor will "dirty" the project. This can be alleviated by saving the project. However, when attempting to exit the project via `[Esc]`, a project marked as "dirty" will bring up a special menu that notifies the user that the project has unsaved changes.

The three options presented are pretty self-explanatory. `Cancel` will back to the Browsing screen and won't save the project. `Save and exit` will close out of the editor and save the chart. `Exit without saving` will void all changes made in the editor and quit out of it.

## The Timeline

The timeline is the default view of the editor and is the one that lies between exiting the editor and entering many other menus and editing modes. The timeline in its default mode, *Browsing*, 

more info later im tired