# Video and preset details
There is a lot of different bits of information related to videos and presets.
[Tags like $(ep) and $(playlist)](https://github.com/Stekeblad/Stekeblads-Video-Uploader/wiki/%24(ep)-and-%24(playlist))
 is used in presets.

(required for videos) **Video Title**: A video title

(optional) **Description**: A video description

(required) **Category**: The video category to sort the video in, what type of video is this?
Avoid changing category localization when one or more videos/presets is
in edit mode or when any upload is active!

(optional) **Tags**: additional keywords used for finding the video, words in the title
do not need to be here. Needs to be separated by a comma followed by a space. (", ")

**Do (not) notify subscribers**: Notifies your subscribers that a new video is up.
Not recommended then uploading a lot of videos. Suggesting to have it disabled in
presets and enable it for only the first one in the uploads as no one loves being attacked
by notifications. Its up to Youtube if a notification is sent or not, there is probably a lot
of factors affecting this (for example the notification bell) and Stekeblads Video Uploader
can not promise that this option have any effect at all.

(optional) **Playlist**: Select one of your playlists to add this video to

(optional) **Thumbnail**: If not changed then Youtube will create one from a point in the video.
If editing is enabled you can click on the thumbnail to change it.
(Version 1.2+): You can right click on a thumbnail for the option to
reset it to default if editing is enabled.

**public/unlisted/private**: Public means everyone will be able to find this
video by searching, recommended videos etc. Unlisted means you can only find this
video if you have the video url. private means only you can watch this video,
even with the link it is not watchable by anyone else.