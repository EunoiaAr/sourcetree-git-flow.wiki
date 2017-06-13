Create a new repository
=======================

To create a new repository with Sourcetree we simply need to click the plus sign icon (Create), within the Local Repositories view, 

![Create Repository Button](images/clickCreate.png)

You will be prompted for a repository path and a name

![Create Repository Dialog](images/createRepository.png)

I will use Test for the repository name and folder, and will create the Test folder in my Documents folder, you may choose something else for both of these values, just remember them.
There's also a combo box with Git or Mercurial options, and a check box to Create repository on Account. Let's leave these by default (Git and cleared) and click Create.

As I created the folder before creating the repository, Sourcetree complains because it wanted to create it by itself 

![Problem with destination directory](images/createProblemWithDestinationFolder.png)

We can reply yes to this box, and continue.
As this is our first repository on this machine we're prompted for a user name and email to use for commits. 

![User Details](images/UserDetails.png)

I'm going to leave the use these details for all repositories so this is not requested again.
Now we have a new repository and Soucetree will show something similar to this.

![New Test repository](images/NewTestRepository.png)

As you can see, there's nothing in any of the left hand lists (File Status, Branches, Tags, Remotes, Stages). Well, File Status has Working Copy underneath but there's nothing beneath that.
This means there's no content yet in our repository and there's no way to create it from here.

What we can do is to click the **Open in Explorer** button to open explorer in the project folder, and then start working on it.

For example we can create a text file now, name it readme.txt and go back to Sourcetree to see what we got.

[<< Glossary](Glossary) | [Stage files >>](Stage-files)