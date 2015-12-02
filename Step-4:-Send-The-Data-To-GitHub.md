We will be using the “request” module to send our POST to GitHub.
You know the drill: [Request NPM](https://www.npmjs.com/package/request)
`var request = require(‘request’)`	

I’m not going to go into the details of the request function, which are much better explained in the module documentation. I’ll just point the parts specific to our request to the GitHub api:

**url:** The URL is https://api.github.com/repos/your_user_name/repository_name/issues
I have saved the values for user and repo in the config file.

**headers:** You need to send your oauth token for github and a “User-Agent” id. The “User-Agent” can be anything you choose, but GitHub prefers it be your user or application name.

**body:** GitHub expects a JSON string so we use JSON.stringify on our text from Slack before we send it off.
We can send a value for every part of an issue as outlined here: [Issue API](https://developer.github.com/v3/issues/#create-an-issue). To keep things simple, we are just sending a Title (which is required) and a body.

**Error checking:** If GitHub returns anything other than a 201 status of “created”, the status code and message is sent in the response to slack for easier debugging. 

“Bad credentials” likely means a problem with your authorization token for GitHub.
“Not Found” likely means a problem with your repo name.

Here’s the new code:

var gh_response = "We didn’t do anything!";
	request({
	"url":"https://api.github.com/repos/" + config.gh_user + "/" + config.gh_repo + "/issues",
	"method":"POST",
  	"headers": {"Authorization": "token " + config.gh_token, "User-Agent": config.gh_user},
	"body": JSON.stringify({title: input.text})
	}, function(err, response, body) {
		if (err){
		       	console.log(err);
		}
		else if (response == undefined){
			gh_response = "Error: Please check the format of your request";
		}
		else if(response.statusCode !== 201){
			gh_response = "Issue not created: " + response.statusCode + ": " + body;
		}
		else{
			gh_response = "New issue successfully created";
		}
res.writeHead(200, {"Content-Type": "application/json"});
var reply = {response_type : "in_channel", text : gh_response};
 var json = JSON.stringify(reply);
 res.end(json);
	});