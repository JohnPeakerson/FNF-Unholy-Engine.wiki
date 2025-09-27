## Adding a week currently isn't supported the typical way of using editors, however, that doesn't mean you cannot make weeks.

# Locate your weeks folder
First off, you need to understand where weeks are saved to.
Weeks are saved at /assets/data/weeks/[weekname].json - With this info, we can start to learn how to make custom weeks!

# Make a new week
Now, we actually need to make a week. Since there are no editors or anything of that type yet, we'll have to make do with a *template*. Luckily, Unholy Engine comes with tons of weeks you can use as a template. We'll be using test.json for this.

Make sure to copy the JSON for the week, and remake it to whatever you want -- Remember, the name of the file will be the name of the image asset for your week name if you do create one. Add it to /assets/images/story_mode/weeks.

# Modify your newly created week
Now that we made our week, we want to add our own stuff to it.
<img width="482" height="412" alt="image" src="https://github.com/user-attachments/assets/b5203529-aff9-41aa-bad2-fec96fb8f60f" />

To add whatever we want, we just need to edit the information in this file. If you don't know how to modify files like these I'd suggest learning so if you haven't by now. For this example, I'll make an Eddsworld themed week, but you can make your week about anything.

"But, what do these things do??!"

songs - A list of arrays of song names for your week, followed by the icon and colors for freeplay (?). Uses the names from the /assets/songs/ folder. For this example, I'll put "Norski", the name of a song I put in my game and I'll leave the rest changed. You can also add more songs by ending your array with a "," and in a new line making a new array of a song.

weekCharacters - Currently unused, the characters that should appear in the week preview thing. I'll keep this at the default since it does not affect anything ingame yet.

## The rest is optional. You can add and not add whatever you want from here.

weekBackground - The image file name of the background for the week preview. Currently also unused.

difficulties - An array of difficulties for your week. If you load a difficulty which song doesn't have a chart for will simply load an empty chart. You do NOT need difficulty art due to the fact that the game will display text in a default font if no image is there.

storyName - The title of your week that appears in the top right corner. I'll replace this with "Unexpect-EDD Visit".

weekBefore - The week that comes before this. I'll remove this for now.

weekName - Possibly backend/freeplay related.

startUnlocked - A boolean (true or false) checking if the week should come unlocked or if you must beat the weekBefore to play the week.

## And two final required parameters:

hideStory - If the week should be hidden from Story Mode

hideFreeplay - If the week should be hidden from Freeplay


# Result

Now that we configured everything to our liking, it's time to test ingame.

<img width="1265" height="713" alt="image" src="https://github.com/user-attachments/assets/9a32da57-7712-45db-9850-6f8b8e586b76" />
<img width="1276" height="649" alt="image" src="https://github.com/user-attachments/assets/7c615a32-8473-4246-aa51-195ce0664ca5" />

<img width="519" height="373" alt="image" src="https://github.com/user-attachments/assets/26327ed9-1c3d-45d8-94ba-c0bcfa10c5fb" />

Wow, it worked perfectly! Playtesting ingame, it also works fine enough as expected.