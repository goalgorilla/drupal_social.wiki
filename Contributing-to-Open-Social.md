## About Open Social
Open Social is a Drupal 8 distribution for building social communities, intranets, portals and any other social project you can dream of.
Do you want to join us in this effort? We are welcoming your feedback, (development) time and/or financial support. For feedback we will use [D.O issue queue](https://www.drupal.org/project/issues/social) for other questions or suggestions please contact taco@goalgorilla.com.

## Install the project
Development of the platform will take place on [GitHub](https://github.com/goalgorilla/open_social). To get you started quickly we have a this [repository](https://github.com/goalgorilla/drupal_social) with some Docker-compose files to install our [Docker image](https://hub.docker.com/r/goalgorilla/drupal_social/builds/).

Installation instructions can be found in the [Wiki](https://github.com/goalgorilla/drupal_social/wiki/Installing-and-updating). Developers may also want to install the packaged ``social_devel`` helper module which ensures most of the necessary development modules are installed.

Once you setup the project and verified everything works properly by you're ready to go!

## Choose an issue
While the coding is done on GitHub, the issue queue is still taken care of on drupal.org. You can take a look at the [open issues](https://www.drupal.org/project/issues/search/social?assigned=&submitted=&project_issue_followers=&status%5B0%5D=Open&version%5B0%5D=8.x&issue_tags_op=%3D&issue_tags=&text=&&&&order=field_issue_priority&sort=desc), pick one you like and **assign it to you**.

Or go directly to the list of [feature requests](https://www.drupal.org/project/issues/social?text=&status=Open&priorities=All&categories=3&version=All&component=All) which show you all the features the community wants to see in Open Social, it would be great if you can help out. 

If you still need help choosing an issue or working on one, join the Social [community hours](https://github.com/goalgorilla/drupal_social/wiki/Support#community-hours). 
They are held every wednesday and friday on the ``#opensocial`` [IRC channel](https://www.drupal.org/irc).

Tip: You can also view the issue queue as a [Kanban board](https://contribkanban.com/board/social).

## Prepare your fork

**Note**: You will need a GitHub account for contributing.

Visit the Open Social [repository on GitHub](https://github.com/goalgorilla/open_social) and click the **fork** button. That will create a copy of the repository on your GitHub account.

Now navigate to the your open social folder and add your fork:
```
# If you use our development workflow, this is where you will find the open_social folder
cd ~/Sites/drupal_social/html/profiles/contrib/social
git remote add fork git@github.com:YOUR_USER/open_social.git
```

Replace YOUR_USER with your username (the full url is shown on your fork's GitHub page).
You will now be able to push new branches to your fork and create [pull requests](https://help.github.com/articles/using-pull-requests) against the main repository.

## Create pull request
Remember to create a branch before start developing! It's name should contain the issue id and a slug to tell what the thing you're working on is about, for example: **feature/2747585-group-comments**.

Once you're done with development, push your commits to your fork:

```
git commit -a -m "Issue 2747585 by <drupal.org username>: Fix open group content permissions"
git push fork feature/2747585-group-comments
```

You can now go to your fork's GitHub page and create a pull request. 

Your pull request should link to the drupal.org issue, and vice-versa.

When you are going to create Pull Request it would be nice to have Steps For Review within your Pull Requests summary for helping others to understand how to test your feature or bug fix.

After your code has been reviewed, you might be asked to perform some changes and then have them reviewed again. Updating the branch will automatically update the related pull request.

![](images/github_pr_example.png)

## Keep your branch up to date

Your forked repository and the original one (called origin) will eventually get out of sync. 
Periodically update your fork by doing:

```
# Update your local branch.
git checkout master
git pull origin/master
# Push the update to your GitHub fork.
git push fork master
```

Your pull request might also need rebasing, to re-apply your changes on top of the latest code. 
Once you've updated the master branch (8.x-2.x), rebase your branch:

```
git checkout feature/2747585-group-comments
git rebase master
git push -f fork feature/2747585-group-comments
```

## Keep the conventions in mind
* Always create or pick an issue in the [drupal.org issue queue](http://drupal.org/project/issues/social) for every pull request you are working on.
* When you create new issue please follow [Issue Summary Template standards](https://www.drupal.org/issue-summaries).
* Always cross-reference the Issue in the Pull Request and the Pull Request in the Issue.
* Always create a new branch for every pull request: its name should contain a brief summary of the ticket and its issue id, ``e.g feature/2747585-group-comments``.
* Don’t forget about [Drupal coding standards](https://www.drupal.org/coding-standards) and our [Open Social development standards](https://github.com/goalgorilla/drupal_social/wiki/Development-Standards.md). 

We would appreciate your help! Happy contributing :)
