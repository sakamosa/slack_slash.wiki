The slack api has a number of ways to connect with third-party services, all well documented here: [Slack: Getting Started](https://api.slack.com/getting-started). 

We will make use of the custom slash commands which let you interface with a third party through a simple command in your slack channel. [Slash Commands](https://api.slack.com/slash-commands)

Log-in to your slack channel. Click on your user name in the upper left hand corner and navigate to “Configure Integrations”. Scroll all the way to the bottom of the page and choose “Slash Commands”. Enter your chosen keyword and add it, it can be anything that makes sense to you.


Before you go any further, take a minute to expand the information about what it is that slack actually sends when you enter a slash command. It will help to have an understanding of this before we look at the code.


Now we’re ready to configure our command.

**URL:** The URL where you will host your program. This can be edited later, so it’s OK if you don’t know it now. If you are using an AWS EC2, this will be your public DNS. 
*This must start with http 

**Method:** We are accepting a POST request.

**Token:** We will use this token to verify that our POST came from our channel.

**Customize Name:** This is the name that the response will post as in Slack.

**Customize Icon:** This is the icon for any response in Slack.

**Autocomplete Help Text:** Displays the keyword for your slash command in the list of options and instructions on use. This program uses the format "title: issue body".

Save and let’s move on!

[NEXT](https://github.com/sakamosa/slack_slash/wiki/Step-2:-Whip-Up-A-Server)
