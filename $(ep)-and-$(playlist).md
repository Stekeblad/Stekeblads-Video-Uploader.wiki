# Tags
$(ep) and $(playlist) is called tags and is used for automatic replacement.

If $(ep) is used in a preset title (not upload) the videos using this preset can
be automatially numbered using the automatic numbering feature. This replaces 
$(ep) with the number.

If $(playlist) is used in a preset description (not upload) and the preset has a 
playlist specified then $(playlist) will be replaced by a link to that playlist.
if no playlist is selected for the preset then $(playlist) will be replaced with 
a empty string like it never existed in the description.