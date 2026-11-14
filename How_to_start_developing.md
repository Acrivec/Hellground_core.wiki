# How to start developing

## Contents

- [Joining the team](#Joining_the_team)
- [Creating the Bitbucket account](#Creating_the_Bitbucket_account)
- [Downloading the repository](#Downloading_the_repository)
- [Commiting](#Commiting)
- [What to do next?](#What_to_do_next.3F)

[![Jh9Lnin.png](images/Jh9Lnin.png)](images/Jh9Lnin.png)

## <span id="Joining_the_team"> Joining the team </span>

You don't really need to have any special experience or skills to join us, good will and little intelligence should be enough. To join us you need to apply for it, you can find details about applying on projects forum [CLICK](http://forum.hellground.net/topic/44520-recruitment-gamemaster-and-developer//). At first you won't get full privileges, your skills will be checked on "application repository". You will get access to code from few months before, and by working on this code you can prove if you're suitable for project, and then you will get access to main repository. Details of "testing process" will be given when your application succeded.

## <span id="Creating_the_Bitbucket_account"> Creating the Bitbucket account </span>

If your application was accepted then to begin work you have to create an account on [Bitbucket](https://bitbucket.org/account/signup/).

[![MMuAmaZ.png](images/MMuAmaZ.png)](images/MMuAmaZ.png)

## <span id="Downloading_the_repository"> Downloading the repository </span>

Now you should clone repository to your computer.

[![OzbpcQS.png](images/OzbpcQS.png)](images/OzbpcQS.png)

Copy this link, open your TortoiseHG and press: <span class="kbd">Ctrl + Shift + N</span> (Clone Repository).

[![N1HyTgB.png](images/N1HyTgB.png)](images/N1HyTgB.png)

Same goes with DB repository.

[![0c8gy3Z.png](images/0c8gy3Z.png)](images/0c8gy3Z.png)

- 1: Pull (download) changes to your local machine
- 2: Push (upload) changes to repository
- 3: Commit - here you will be able to post your commits (click Refresh after changing files)
- 4: Refresh
- 5: Check all (you have to check your changed files to commit changes in them)

## <span id="Commiting"> Commiting </span>

After some modification of source files, save your work as a single **commit.** Use descriptive commit names, which will clearly describe their content. You may prepend your commit text with category labels, for instance:

    Paladin: Fix Righteous Defense spell
    Loot system: Check player presence in instance
    EscortAI: Update delay timer only for NEXT_POINT case

**Please remember: one commit stands for one thing.**

Changes may be in a lot of files, but one 'thing' equals one commit. For example — you can change 5 files for one boss, post this as one commit, but if you are changing 2 files for 2 separate bosses — do it in 2 separate commits.

The database repository goes a little bit differently, you don't modify files. You will be creating new files, naming them within the instruction given in the repository readme file. The difference is that you have to right-click your file in the commit list and choose **Add**.

## <span id="What_to_do_next.3F"> What to do next? </span>

That was the basics of how technicaly developing works. If you have successfully gone through this introduction, have a look at the [core overview](Core_overview "Core overview") and check how to launch server on your local machine ([Getting started](Getting_started "Getting started")).
