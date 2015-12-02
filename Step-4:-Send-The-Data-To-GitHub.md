We will be using the “request” module to send our POST to GitHub.

You know the drill: [Request NPM](https://www.npmjs.com/package/request)
`var request = require(‘request’)`	

I’m not going to go into the details of the request function, which are much better explained in the module documentation. 

I’ll just point out the parts specific to our request to the GitHub api:

**url:** The URL is https://api.github.com/repos/your_user_name/repository_name/issues

We are using the values stored in config.json for the user name and repository so our URL string looks like this:

`"https://api.github.com/repos/" + config.gh_user + "/" + config.gh_repo + "/issues"`

**headers:** You need to send your token for github and a “User-Agent” id. 

The “User-Agent” can be anything you choose, but GitHub prefers it be your user or application name. 

The token should also be saved in config.json so we can access it with `config.gh_token`

**body:** In the body we can send a value for every part of an issue as outlined here: [Issue API](https://developer.github.com/v3/issues/#create-an-issue). 

To keep things simple, we are just sending a Title (which is required) and a body for the issue. 

My slash command instructs the user to format their message as _/gh title: issue body _

So we'll take the text portion of this message which is saved in input.text and parse it using ":" as our deliminator. `var reply = (input.text + ": ").split(":");`

string.split returns an array of strings. Since we aren't requiring our user to enter a body for the issue, adding the extra ": " at the end of our input string ensures we will always have at least two elements in our array.

Next we create an object, assigning our first array element to title and the second element to the body. GitHub expects a JSON string  so we wrap it all up with JSON.stringify.

`"body": JSON.stringify({title: reply[0], body: reply[1]})`


**Error checking:** If GitHub returns anything other than a 201 status of “created”, the status code and message is sent in the response to slack for easier debugging. 

* “Bad credentials” likely means a problem with your authorization token for GitHub.
* “Not Found” likely means a problem with your repository name.

All of this is sandwiched in our callback function for Slack. After we have parsed and sent the data to GitHub and received their response, we send our reply back to Slack in the gh_response string variable.

Ready to check it out?

[NEXT](https://github.com/sakamosa/slack_slash/wiki/Step-5:-Unleash-The-Magic)  