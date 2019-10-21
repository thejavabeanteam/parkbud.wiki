A major part of software engineering is establishing a developer “flow”. This is a series of steps you’ll take whenever working on code for a specific project or feature. Here’s a comprehensive look at the ParkBud developer flow!

# Creating a Feature Branch
We’ll be creating a feature branch for each issue we work on throughout development. 
> “The basic idea of a feature branch is that when you start work on a feature (or UserStory if you prefer that term) you take a branch of the repository to work on that feature.” - Martin Fowler

How do you create a feature branch with WebStorm? The key is the bottom-right corner of the screen. You should see `Git: master`. This means that we’re connected to Git and we’re in the master branch. 

The master branch is where all of the finished code goes. When working on a feature, we don’t want our code to be deployed (aka available to users at parkbud.herokuapp.com) until we’re done writing and testing it. That’s where the feature branch comes in! Before you start writing your code, create a feature branch for it. You can name it after the feature/issue you’re working on (ex: homescreen) or you can name it after yourself (ex: mora). 

To create your branch, click on the `Git: master` button and select ` + New Branch`. This will create a new local branch. Make sure `Checkout branch` is selected! This way WebStorm automatically switches you to the new feature branch you just created.

> Remote branches are the ones that are saved in Git--they can be viewed by the team on GitHub, whereas local branches are the versions of remote branches you have saved on your laptop. Local branches “track” (aka are based on/are associated with) remote branches, but the changes you make to your code will only appear in the local branch. We’ll learn how to upload our changes to the remote branch a little later.

# Coding With Changelists
Once you’re in your feature branch, you’re ready to start working on the code for your feature! 
> It’s always important to make sure you’re in the correct branch. We’ll never directly modify the code in the master branch! 

When working on a feature, all of the changes you make are kept in the `Default Changelist`. 

> If you want, you can expand on this and use custom changelists to keep track of what you’re doing. This is completely optional, but it’s helpful to break up your code into smaller parts. Changelists allow you to split up your code into smaller categories based on the file. You can create custom changelists by clicking on the changelists icon and selecting `+ New Changelist…`

Now, when you make changes, they’ll automatically go to the Default Changelist. You can reorganize the files into specific changelists by dragging them or by right-clicking them!

# Committing Your Changes
Every once in a while, it’s a good idea to commit your changes. Commiting a change is like hitting the save button on Microsoft Word while you’re writing an essay (that was back in the day lol now everything autosaves). 

So once you feel like you’ve made a good amount of progress, you can commit your changelist by selecting it (you can select multiple changelists by Ctr-Clicking them) and then clicking the green commit button.

The `Commit Changes` dialog will come up. You should go ahead and add a quick description of the changes you made in this changelist. Then click `Commit`. If some dialog pops up asking you to check the warnings, just ignore it.

Once you commit your change, it’ll disappear from your changelists. Don’t worry, your change has been registered! It’s just waiting to be pushed to the remote branch! Remember, the changes you make in the local branch won’t get shared on GitHub until you push them! We’ll learn how to do that right now!

# Pushing Your Changes
Before pushing your changes, sync with the remote version of your local branch in order to make sure your branch up-to-date. Click the blue arrow in the top-right corner. If you encounter any errors/conflicts, this means that two people are working on the same line of code. After your local branch has been synced with the remote, you’re ready to push your committed changes. Here’s how you do it:

Take a look at the `Push Commits` dialog.

The text `homepage → origin : homepage New` means that you’re pushing the local branch homepage to the origin (aka remote) branch homepage. The `New` tag means that this is a new branch that doesn’t exist on GitHub yet. In the future when you push updates, this `New` tag will go away. If the remote branch has the wrong name for some reason, then you can click on the name and fix it. Then, click “Push” and you’re good to go! Your code is now live on GitHub!
> Once again, make sure that you aren’t pushing to the master branch! We won’t be directly modifying the code in the master branch.

# Publishing Your Code via Pull Request
Although your code is all uploaded to your feature branch on GitHub, your code is not deployed (aka available to users at parkbud.herokuapp.com). In order to start the deployment process, you’ll need to create a pull request for your branch. A pull request is another way of saying “I would like to merge (aka upload) the code from my feature branch to another branch.”

## The Deployment Pipeline
All code has to go through the following three-step process:
1. Create a pull request from your feature branch to the dev branch.
2. Once the code in the pull request has been validated and everyone has approved it, accept the pull request and merge the code.
3. Create a pull request from the dev branch to the master branch. The code has now been deployed to production!

Another word for this three-step process is the pipeline. Pipelines are a key part of a software engineering methodology called “Continuous Integration”. 
>Continuous Integration, or CI, requires that code be merged into a shared repository several times a day. Each pull request is then verified by an automated build.

## Creating a Pull Request
Follow the GitHub instructions for creating a Pull Request. Make sure to choose the correct base branch. This is the branch you want to merge your code to. When you open your pull request, make sure to write a descriptive title and description. Also, make sure to add everyone as a reviewer. Then click `Create pull request`.

