# To Watch:
GitHub Actions Step by Step DEMO for Beginners:
> https://youtu.be/ylEy4eLdhFs

GitHub Actions Tutorial | From Zero to Hero in 90 minutes:
> https://youtu.be/TLB5MY9BBa4

# To Read:
Quickstart for GitHub Actions:
> https://docs.github.com/en/actions/quickstart

GitHub Actions Workflows: Basics, Examples, and a Quick Tutorial:
> https://codefresh.io/learn/github-actions/github-actions-workflows-basics-examples-and-a-quick-tutorial/

***

# Quick Summary:
* GitHub Actions is a tool provided by GitHub that automates various workflows in software development projects.
* It allows for the creation of custom workflows using YAML syntax.
* The workflows in question being a step or series of steps that should be executed in response to events such as: code pushes, pull requests, or issue creation.
* In addition to this, GitHub Actions provides a library of pre-built actions that developers can use, and it also supports creating custom actions for specific project needs.

***

# Template

```
Name: Starter Workflow Demo

on:
  push:
    branches: [ $default-branch ]
  pull_request:
    branches: [ $default-branch ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: demo workflow job
        run: echo This is a demo start workflow
```

The above can be broken down into the following:
* After 'on' is 'push' and 'pull_request'.
* These are the events that the workflow is listening for.
* After 'jobs' are the actions it will take once it is triggered.

The below is taken from the From Zero to Hero video:

![Untitled](https://github.com/wrongwright/western-autonomous/assets/64674344/57392cbd-0233-4257-afa0-a7f7891528c0)
