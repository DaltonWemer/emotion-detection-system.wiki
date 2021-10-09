Subject: P5 Git Policies
Sunday, October 3

# Git Structure

![Git](https://i.imgur.com/I6Yd8LU.jpg)

## Introduction

There are two branches that we as a group need to intuitively understand:

Main: This branch represents the most stable and clean version of our project. Any pull request submitted to main must represent code that could be demoed tomorrow. We will have a minimum of two people run integration testing on the development branch before any code will be merged into the main. All pull requests to main must be from the development branch.

Development: This branch represents the cutting edge of our product. All feature branches merged into development must need to be complete (development is not the branch to create new features). It will be used primarily for quality assurance and testing with all other experimental features. Once two members have thoroughly tested the development branch they can submit a pull request to master. Development is the branch that all future feature branches will be branched from.


## Policy

1. The only way to merge into master is to submit a pull request. GitHub will now deny your request to submit a change directly to main. Pull requests must be reviewed and approved by at least one other team member before being merged.
2. If two developers are collaborating on a feature branch together, you should always pull the latest changes before pushing. If there are any merge conflicts that result from this action the two developers must work together to merge changes before pushing the code to development.
3. Feature Branches should follow the naming scheme hyphenated-feature-name-developerFirstName

	Ex: new-record-button-dalton
