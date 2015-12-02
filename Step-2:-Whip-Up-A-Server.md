We are going to use the http module of Node.js to make ourselves a server. 

First, you will need to install the http module. If you are unsure how to do that, refer to the npm documentation on the HOME page. 

In our code, we are telling the program that we will be using the http module with this line:

   ` var http = require('http');`

The other relevant code for our server is here:

    http.createServer(function (req, res) { 
    req.setEncoding('utf8');
    req.on('data', function(data){
    
    /*
    req.on is telling the program to run in response to an event, in this case it is waiting for data to be sent.
    
    This is where we will put the function we want it to run when it does get data
    
    */ 
    
    });
    }).listen(port); 
    console.log('Listening in on port ' + port);


Now that we have our server listening for data, we need to send it something. 

[NEXT](https://github.com/sakamosa/slack_slash/wiki/Step-2:-Catch-That-Slack)