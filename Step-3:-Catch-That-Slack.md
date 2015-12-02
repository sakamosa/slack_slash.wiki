When our custom slack command is entered in our channel, Slack sends data in x-www-form-urlencoded message to the URL we specified in the configurations. 
 

We need a way to work with that data, so we will add another module: jsuri to help us parse it.

You can install it through npm and we’ll add it to our program with “require” again.

`var Uri = require('jsuri');`

Let’s look at how we “catch” this data in our code.


    req.on('data', function(data){
    
    var uri = new Uri(); //make a new Uri object
    uri.setQuery(data);//take the data that we caught from slack and parse it
    //save the parts we are interested in
    var input = {token: uri.getQueryParamValue('token'),
                text: uri.getQueryParamValue('text')
                              };
    //authenticate the message and response with error if invalid
    if(input.token !== config.slack_token) {
    	    	res.writeHead(500, {'Content-Type': 'text/plain'});
  	    	res.end('incorrect token');
    }
    	
    //send our response to Slack
    var gh_response = "We didn’t do anything!";
    res.writeHead(200, {"Content-Type": "application/json"});
    var reply = {response_type : "in_channel", text : gh_response};
    var json = JSON.stringify(reply);
    res.end(json);
    });



Note this line: `var reply = {response_type : "in_channel", text : gh_response};`

Setting response_type to “in_channel” is what makes your message and response appear in your slack channel for all to see. If you want it to only appear to you, you can remove the response_type in your reply and it will default to a “ghost response”.

So now we have caught our slack data, but we haven’t done anything with it! 

[NEXT](https://github.com/sakamosa/slack_slash/wiki/Step-4:-Send-The-Data-To-GitHub)