## About Drupal Social
Drupal Social is a Drupal 8 distribution for building social communities and intranets.

Do you want to join us in this effort? We are welcoming your [feedback](https://www.drupal.org/node/2581127), (development) time and/or financial support. For feedback we will use [D.O issue queue](https://www.drupal.org/project/issues/social) for other questions or suggestions please contact taco@goalgorilla.com.

## Contribute code
Development of the platform will take place on [Github](https://github.com/goalgorilla/drupal_social). To get you started quickly we have a [Docker image](https://hub.docker.com/r/goalgorilla/drupal_social/builds/) you can use to install the platform on your development machine.

There are a few things you need to know when you are going to start developing. 

### Installation
Installation instructions can be found in the [Readme.md](https://github.com/goalgorilla/drupal_social/blob/master/readme.md) or you could install the distribution like any other installation profile in Drupal. Developers may also want to install the packaged social_devel helper module which ensures most of the necessary development modules are installed.

### Development Standards

Since this is a Drupal distribution the [Drupal best practices](https://www.drupal.org/developing/best-practices) should be followed. 

**Where do I find what?**

You can find the install profile in: /profiles/social. The install profile includes all of the packaged:

- config
- modules
- unit tests

The module directory has the following structure:

- contrib
- development
- custom
- features

The feature folder contains all the custom code and configuration necessary for a given functionality.

**Coding standards**

All of the code should comply to the coding standards defined on [drupal.org/coding-standards](https://www.drupal.org/coding-standards).

**Automated testing**

1. Functional tests: [Simpletest](https://www.drupal.org/simpletest) or [Behat](http://docs.behat.org/en/v3.0/) (Drupal Social tests are located in [/behat](https://github.com/goalgorilla/drupal_social/tree/master/behat))
2. Unit tests: [Phpunit](https://www.drupal.org/phpunit)
3. Upgrade tests: [Testing](https://www.drupal.org/node/1429136)

**GIT flow**

The master branch should always be in a stable state. When working on specific bugs, features or improvements you should always work in a separate branch (preferably prefixed with feature/) which can eventually be merged into master.

#### Definition of done

##### We consider the work of the **developer** done when:
- Functionality passes the acceptance criteria
- Manual test is provided, modified if needed and passing
- Automated test is provided if needed and passing
- Code complies to Drupal coding standards
- A pull request is created, assigned to a reviewer and How-To-Test are provided
- CI build is passing
- If issue type is bug, a short description of the solution is provided
- The issue has been set to a reviewer with the correct status

##### We consider the work of the **reviewer** done when:
- The code looks good
- The How-To-Test steps can be executed
- The manual test is executed successfully
- The pull request is merged into the correct branch
- The issue has been completed

### Commit messages guidelines ###
[Jira](https://goalgorilla.cloudshards.net/secure/Dashboard.jspa) is used for the issue queue. In order to link the commits to profiles at drupal.org when we release the distribution use the following [template](https://www.drupal.org/node/52287):

```
[DS-#Issue] by [comma-separated usernames]: [Summary of the change]
```
For example:
```
DS-123 by nielsvandermolen, ronaldtebrake: Login with email and custom validation constraint on create account username field.
```

## Creating issues

Issue summaries: https://www.drupal.org/issue-summaries