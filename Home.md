# Slack - GitHub - Waffle.io
### Create a new card in Waffle through Slack via the GitHub api using JavaScript and Node.js

This project started from a desire to create new Waffle.io cards directly from Slack. The Waffle.io api is not publicly available (for now), but no problem! A Waffle card is really just a GitHub issue in disguise so this how-to will outline a basic implementation to create a new issue in GitHub directly from Slack.

**We’ll Need:**
* [Slack](https://slack.com/) account (free is fine)
* [GitHub](https://github.com) account and a repository you can post issues to freely for testing.
You will need an access token to create a new issue. [Create a Token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/). Hold on to this, it will go in the config.json file.

* [Waffle.io](https://waffle.io/) account [optional] 

* Somewhere to host your code. I used a free EC2 instance from AWS  [Amazon Web Services](https://aws.amazon.com/)

* A text editor to write your code.

* [Node.js](https://nodejs.org/en/)
If you haven’t used Node.js before, I highly recommend using npm to manage any additional Node modules you might need (and you will need them). Here is a great tutorial on getting started with Node and using [Beginners Guide to NPM](http://www.sitepoint.com/beginners-guide-node-package-manager/). 

* [JSON](http://json.org/) (you can install via npm)

* The Code 

**config.json** is our dumping ground for all our personal information. You will need to update it with your own GitHub username, repository and tokens.

The line `var config = require('./config.json'); `in slack_slash.js links this file to the rest of our program. If you rename it, be sure to change the name here as well.

**slash_slack.js** is where all the heavy lifting is done. I will go through each part of the code in detail, but it is good to have an idea of how it all fits together before we start looking at the individual pieces.  


[NEXT](https://github.com/sakamosa/slack_slash/wiki/Step-1:-Create-Our-Slack-Slash-Command)
