Once we have the content we want in the upper pane (**Staged files**) we can commit our changes to our repository. To do that we simply type a text in the commit message and click commit.

After committing these changes, you can click the new master branch and you'll see this 

![Committed readme](images/committedReadme.png)

Now you continue working and create two more files and update the first one, let's do that.

![Changed Readme and add two more files](images/changedReadmePlusTwoMore.png)

Now we can see two more known purple icons, and one known yellow one, but no green one... That's because we know readme, but is changed, and there are two new files Git still don't know about, and one it does.

When clicking on the changed readme file we now see the following

![Changed Readme text](images/changedReadmeText.png)

This means I modified the first line (red followed by green), then only green lines, so added lines.
There are many ways to see this through but the internal viewer has only this one.

Now, suppose you want to commit only the changed line, but not the added ones and only the readme.txt file. For that you will click red then shift+click the following green line. That would select both lines, the removed and the added, then you will click **Stage lines** button

[<< Stage files](Stage-files) | [Ignore files >>](Ignore-files)