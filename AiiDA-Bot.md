# About

The AiiDA bot is a GitHub app web application that is deployed on [heroku](https://heroku.com/) to assist with the orchestration of more complex workflows on the [aiida-core repository](github.com/aiidateam/aiida-core).

# Status

2020-04-27: The app is currently not deployed in the light the revision of the 'update-dependency' flow (https://github.com/aiidateam/aiida-core/pull/3957).

# Source code

The aiida-bot-app source code is maintained on GitHub: https://github.com/aiidateam/aiida-bot-app

# GitHub app

The aiida-bot-app is configured and maintained by @csadorf.

https://github.com/settings/installations/7271972

# Deployment

The aiida-bot-app is deployed on heroku on the account owned by @csadorf.

# Secrets

The aiida-bot-app uses a personal access token (PAT) by the [aiida-bot](https://github.com/aiida-bot) account to be able to trigger [repository_dispatch](https://help.github.com/en/actions/reference/events-that-trigger-workflows#external-events-repository_dispatch) events for the `aiidateam/aiida-core` repository.