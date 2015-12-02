Get your program up and running at your specified URL, then go to your Slack account and try out your new command! 

If you run into problems, here are a few more things to keep in mind:

* If you are using this code as-is, you need to be sure to have the config.json file updated with your information and saved in the same directory as slash_slack.js.

* If your slack command results in a page-long response of code, it couldn’t find your server, so double check that it is up and running and you have the correct URL (including the port) entered.

* Make sure the port variable is set to the port you are using.

There are a number of ways you can expand on your new Slash Command. One great way is to add a more sophisticated parsing function so you can handle posting to different repositories, add labels or assign a user to the issue. 

Another area ripe for the picking is improving on your response to Slack. Add the title or URL of the new issue.

The GitHub api has great documentation and the further you dig into it, the more opportunities you will discover for expanding on this app.

Additionally, the steps we took here can be applied to interfacing with any third-party api through Slack. 

I hope you enjoyed this how-to. Thanks for reading!