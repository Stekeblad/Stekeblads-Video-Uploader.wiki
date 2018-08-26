# Tags
Tags is used for automatic replacement of text and is used in preset titles and descriptions.

### $(ep)
If $(ep) is used in a preset title, the videos using this preset can
be automatially numbered using the automatic numbering feature. This replaces 
$(ep) with the number. More about automatic numbering in the main window wiki article

### $(playlist)
If $(playlist) is used in a preset description and the preset has a 
playlist specified then $(playlist) will be replaced by a link to that playlist.
if no playlist is selected for the preset then $(playlist) will be replaced with 
a empty string like it never existed in the description.

### $(rawname)
Added in version 1.1.1

If $(rawname) is used in a preset title, the videos using this preset will have it 
replaced by the name of the file. (Excluding the file extension.)