The settings window was added in version 1.2 but does not currently have
many options. Here you can:

- Change the **language** of the program, initially there is support for Swedish
and English. Users can contribute with translations to other languages. Open
an issue and tell what language you want to help adding for more information
about how.

- **Meta Data Tool** was added in version 1.3 together with the [$(metadata) tag](https://github.com/Stekeblad/Stekeblads-Video-Uploader/wiki/%24(ep)-and-%24(playlist)) that allows you to use metadata from video files in presets. This tool allows you to select a video file and get a list of all meta data found in it. Read more: [Meta Data Tool Window](https://github.com/Stekeblad/Stekeblads-Video-Uploader/wiki/Meta-Data-Tool-Window)

- Find **links** to the wiki start page, the releases page and start page (all here on GitHub)

- An option to **clear stored data**: This option schedules a deletion of
all files the program created to be executed when the program exits. This
operation deletes all presets, local information about categories and playlists,
settings, the Youtube auth token for your account*. Basically, the next
time you run the program it will be like you run the program for the first time.
After pressing this button and confirming in the warning dialog there is
no abort option, but it is not the end either. As long as you not close
the program there is a chance to save all your data! Just copy the directory
"VideoUploader data" located in the same directory as the program .jar file
to another directory, close the program and copy it back.

\*The token is deleted from your computer but YouTube will still consider
a copy of the token as valid. Read more here:
[Revoking YouTube Permission](https://github.com/Stekeblad/Stekeblads-Video-Uploader/wiki/Revoking-Youtube-Permission)
