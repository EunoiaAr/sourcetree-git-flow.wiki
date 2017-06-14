As with every new tool, when working with Git, there's a vocabulary commonly used we need to understand. I am writing a little bit about it as follows.

A **repository** is the database where you store the history of your files.

There are two location for repositories, local and remote. Because of that, remote repositories are named just **remotes**.

There's one remote name that's treated specially, that's **origin**. That name is usually given to the default repository where you will **Push** your commits, we'll explain what's **Push** later.

A repository may contain one or more lines in time of the work you're keeping. Each of these lines in time is named **branch**.

The first branch is first named **master**. Yo can rename it but most of the time is named that way.
In this branch is usually kept the timeline of *production* files, the one that's in use.

There are other branches, following git-flow, there's another known one named **develop**, that's the one keeping the timeline of *in development* files.

[<< Download Sourcetree](Download-Sourcetree) | [Create a new repository >>](Create-a-new-repository)
