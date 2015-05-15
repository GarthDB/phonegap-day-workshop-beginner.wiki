# Exercise: Verify the Dependencies

## Overview

Alright! We've installed _Git_, _Node.js_, and opened our _Terminal_. It's now the moment of truth: have we done it correctly?

## Verify Git

We need to verify that _Git_ is both installed and available in the Terminal:

1. Open your _Terminal_ (_Node.js for Command Prompt_ on Windows)
1. Type: `git --version`
1. Verify that your received a version back:

<img src="http://static.michaelbrooks.ca/phonegap-workshop/terminal-git-version.png" height="350px" />

## Verify Node.js

We need to verify that _Node.js_ is both installed and available in the Terminal:

1. Open your _Terminal_ (_Node.js for Command Prompt_ on Windows)
1. Type: `node --version`
1. Verify that your received a version back.
  - It should be `0.10.x` or higher.

<img src="http://static.michaelbrooks.ca/phonegap-workshop/terminal-node-version.png" height="350px" />

## Verify npm

The _Node Package Manager_ (npm) is bundled with the _Node.js_ install. However, it's version independently and I want to ensure that you have an up-to-date version:

1. Open your _Terminal_ (_Node.js for Command Prompt_ on Windows)
1. Type: `npm --version`
1. Verify that your received a version back.
  - It should be `2.0.0` or higher.

<img src="http://static.michaelbrooks.ca/phonegap-workshop/terminal-npm-version.png" height="350px" />

If it is too low, then you can upgrade it with:

```bash
npm update -g npm
```

_Note: You may need to add `sudo` in front of the command._