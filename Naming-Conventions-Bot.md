# Naming Convetions Bot

[Naming Conventions Bot](https://panel.conventionsbot.io/) is a GitHub App that runs on your repository and checks your pull requests for naming conventions.

## Installation
It is already installed on the repository. You can find it under the "Checks" tab of your pull request.

For new repositories, you can install it from the [GitHub Marketplace](https://github.com/marketplace/naming-conventions-bot)

## Usage
Currently, the bot will check your pull request for naming conventions. It will check the following:
- Branch name

## Configuration
You can configure the bot in the [Bot Configuration](https://panel.conventionsbot.io/installations/34247726) panel. You can configure the following:
- Branch name
- Pull request title
- Commit message

Currently, the configuration for branch names is the next one:

```regex
(^((development|main)(?!-.*)))|((release|feature|bugfix|test)(\/\.*))
```

This configuration will check that the branch name starts with `development`, `main`, `release`, `feature`, `bugfix` or `test`. If the branch name starts with `development` or `main`, it will check that the branch name does not contain a dash (`-`) followed by any character. If the branch name starts with `release`, `feature`, `bugfix` or `test`, it will check that the branch name contains a slash (`/`) followed by any character.

All the configuration is done using regular expressions. You can find more information about regular expressions [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions).

To configure the bot, you need to be an owner the repository.