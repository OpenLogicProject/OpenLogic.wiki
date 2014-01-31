We use the "fork & pull" model of contribution.  This makes it easy for the editors to maintain the integrity and quality of project, but also for contributors to add,change, and test content or code, and then nominate it for inclusion in the official repository of the Open Logic text.

### Fork the Repository

If you're logged in to Github and looking at the main [[OLP repository page| https://github.com/OpenLogicProject/OpenLogic]], you'll see a "Fork" button in the top right corner of the page.  If you click this, github will create a complete copy of the OLP git repository in your own account. You will have complete control over that, including "push" access, i.e., you can push changes on your local copy to github.

### Clone your Fork

The repository view of your clone of OLP has a form field containing the clone URL of your fork. Copy this URL (it'll be something like https://github.com/yourgitubid/OpenLogic.git).  Using this URL, you can clone your forked repository on your home machine with the command

    git clone https://github.com/yourgitubid/OpenLogic.git

You should also tell your local git repository where you forked from. Do this with the command

    git remote add upstream https://github.com/OpenLogicProject/OpenLogic

### Work on Your Contribution

Suppose you want to add a section or chapter to OLP.  You should do this in a "feature branch" that identifies the contribution you're making.  E.g.,

    git checkout -b FancyLogic

You could now add sections on fancy logic to your fork of OLP. You can commit your changes to your local repository with 

    git commit -a

To keep your repository up-to-date with changes made in the original OLP repository, you can merge these changes into your own forked copy with

    git pull upstream master

You should do this before issuing a pull request at the latest to make sure the differences between your forked copy and the official repository consists just in your additions or changes and not in additions or changes made to the official repository not yet included in your forked copy. 

You should of course also push changes to your forked copy of OLP to your forked copy of OLP on github with

    git push

### Pull Request

When you're happy with your contribution and you want the OLP editors to have a look, and perhaps include some or all of your changes in the official OLP repository, you can click on the "compare" button on github's repository viewer. It will display a summary of differences between the official repository and your forked copy. Enter a title and leave a comment describing your changes and press "Send pull request". 

### See also

* https://www.atlassian.com/git/workflows#!workflow-forking
* https://help.github.com/articles/using-pull-requests