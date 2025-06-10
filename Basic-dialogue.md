First, there's the dialogue option. This is the text shown to the player.

Next, there's the random possible options list. You can add text to this list, and if the "Random" box is checked it will pick a line from this list instead of checking the dialogue field.

Most importantly, there is the options list. These are the dialogue options the player can take.

Next, there's Graph To. If the to other graph box is checked, it will go to the dialogue graph referenced in the graphTo field.

Next, there's skip and root. If the skip box is checked it will skip the dialogue and automatically go to the dialogue box referenced in "option one". 

Additionally, the root box is checked on the first dialogue box of the graph, and it tells the system where to start the dialogue.

In the setting dropdown you will see the dropdown fields "Name Options", "Audio Options", "Graphic Options", "Conditions", and "If Skip One Conditions". Since we are only focusing on basic dialogue, we will skip the conditions and if skip one conditions tabs.

In the name options field, you can set the name tags for the Character Portraits 1-3, as well as if the name tag is shown.

In the audio options field, you can set the background music played during the dialogue as well as the sound effect played upon coming to that dialogue box.

Finally, in the graphic options you can set the character portrait images from an enum. By default the enum has no portraits in it, so you will need to add some.
## Adding character portraits
To add character portraits, you will open the frame.cs file and scroll down to find the characterImages enum. Then, add the name of the portrait you want to add. Then, go to the image enum manager script in the Game object and click plus to add the key value pair with the tag you added to the enum and drag the sprite you want for the portrait next to the name. You do the same for background images, just that you backgroundImages part of Frame.cs and ImageEnumManager.
