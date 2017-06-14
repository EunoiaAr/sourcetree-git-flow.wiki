Once we have the content we want in the upper pane (**Staged files**) we can commit our changes to our repository. To do that we simply type a text in the commit message and click commit.

After committing these changes, you can click the new master branch and you'll see this 

![Committed readme](images/committedReadme.png)

Now you continue working and create two more files and update the first one, let's do that.

![Changed Readme and add two more files](images/changedReadmePlusTwoMore.png)

Now we can see two more known purple icons, and one known yellow one, but no green one... That's because we know readme, but is changed, and there are two new files Git still don't know about, and one it does.

When clicking on the changed readme file we now see the following

![Changed Readme text](images/changedReadmeText.png)

This means I modified the first line (red followed by green), then only a green line, so an added line.
There are several ways to see this but the internal viewer has only this one.

Now, suppose you want to commit only the changed line, but not the added ones and only the readme.txt file.
For that you will click red then shift+click the following green line.
That would select both lines, the removed (light red) and the added (light green), then you will click the **Stage lines** button.

![Committed first line](images/committedFirstLine.png)

You have staged only the changed line, and that was what you wanted so you can commit only that. Add a comment and click commit. The rest of the files that were modified were not included in this commit, only the line you wanted was, that's a good granularity right?

[<< Stage files](Stage-files) | [Create a repository from an existing Visual Studio solution >>](Create-a-repository-from-an-existing-visual-studio-sulution)