This utility assists to code review with TFS pull requests.

First, you need to open solution from git controller folder. Current TFS will be taken from .git/config file (remote "origin").

# Author mode
There are active pull requests in TFS:

![Pull request](https://github.com/Yustos/PullRequestExt/blob/master/doc/PRComment.png)

You see PR list in Visual Studio:

![Pull request list](https://github.com/Yustos/PullRequestExt/blob/master/doc/PRList.png)

Now you can double click on it and see threads list:

![Pull request list](https://github.com/Yustos/PullRequestExt/blob/master/doc/PRThreads.png)

Columns are:
* Thread comments count
* Thread status
* Is deleted thread
* Title
* Author

Double click will navigate source editor to thread place.
Thread context menu give capabilities to set thread status, reply on it, etc:

![Thread menu](https://github.com/Yustos/PullRequestExt/blob/master/doc/PRThreadMenu.png)

