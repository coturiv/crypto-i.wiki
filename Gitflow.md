## Gitflow

Gitflow is a SCM (Source Control Management) branching strategy that provides real benefits to development teams.  It is a process and not a specific technology or application.

Please see the links provided below for the “why” of gitflow, this document is entirely focused on the “how”.


2 Major Branches to begin:

1. `master`- Always stable, last production build

2. `develop`- Branch from which developers cut feature branches and to which development work is merged for QA and build branching.

## Process

* New development (new features, non-emergency bug fixes) are built in feature branches

* Feature branches are branched from the develop branch, and finished features and fixes are merged back into the develop branch when they’re ready for release

> Jira - Please use the Jira task number in the name of the branch for example feature/FMS-1234-Shiny-Thing. This provides transparency into all the code changes made for particular features, as well as connecting the new code to the feature requirements and history provided by Jira.

* When it is time to make a release, a release branch is created from develop

* The code in the release branch is deployed onto a suitable test environment, tested, and any problems are fixed directly in the release branch. This deploy -> test -> fix -> redeploy -> retest cycle continues until you’re happy that the release is good enough to release to customers

* When the release is finished, the release branch is merged into both master and develop, to make sure that any changes made in the release branch aren’t accidentally lost by new development

* The master branch tracks released code only. The only commits to master are merges from release branches and hot-fix branches

* Hot-fix branches are used to create emergency fixes (for production)

* Hot-fixes branch directly from a tagged release in the master branch, and when finished are merged back into both master and develop to make sure that the hot-fix isn’t accidentally lost when the next regular release occurs

## Sources

The bullet points above were extracted from the following site:

https://datasift.github.io/gitflow/IntroducingGitFlow.html

That link provides diagrams to go with the bullets, and the following link is the original article with both diagrams and detailed explanations for each bullet point.

https://nvie.com/posts/a-successful-git-branching-model/

Another more detailed read with specific instructions for Windows and GitKraken:

https://blog.axosoft.com/gitflow/