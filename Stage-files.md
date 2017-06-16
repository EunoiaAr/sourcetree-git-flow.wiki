Once you create the first file you'll see this in Sourcetree

![After adding the first file](images/newReadmeFile.png)

The first file appears in the **Unstaged files** pane. It appears with a purple question mark icon, which means Git doesn't know about that file. We haven't added any content to it, just created the file, so the file is still empty.

We're going to tell Git that the file, in the state it is now, needs to be included in the next commit.
That operation is called **Stage a file**. To do that, we're going to select the file clicking it and then clicking the **Stage Selected** button at the right side of the **Unstaged files** pane.

![Staged Readme file](images/stagedReadmeFile.png)

This will move the readme file into the **Staged files** pane and turn that purple question mark icon into a green plus sign icon, meaning the file is new to Git and it's about to be added to the repository, when the commit is done.

Now we can continue working with our repository, changing the files, for example adding some test to **readme.txt**. When we save the file we will see this

![Modified readme](images/modifiedReadme.png)

Now we have a new icon, a yellow minus one. This means the file was modified, and, to see what changed, we can click the file name and on the right pane we'll see the differences, where light red lines mean dropped lines and light green lines mean added lines. 
Modified lines will appear as two lines,one light red and another light green.

![Readme differences](images/readmeDifferences.png)

We can again click **Stage selected**. this way we will update the newly added file in the staged files area, that now will have some lines and that will make the readme.txt file in the lower pane disappear.

This way we can create our file making sure it is what we want. Otherwise, we can discard changes in the lower pane before staging them, going back and forth in the typing.

[<< Create a new repository](Create-a-new-repository) | [Commit >>](Commit)