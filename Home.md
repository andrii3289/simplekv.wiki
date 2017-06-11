Welcome to the simplekv wiki!

This project is a simple key-value storage based on flask rest api. <br>
Requirements: flask, python2.7.<br>
By default it will listen on `localhost:8080`.<br>
After launching with python server.py you should obtain token at `localhost:8080/token`.<br>
After that you can use your personal storage.<br>
To add namespace you need to launch:<br>
`curl -H "token:<your_token>" -X POST localhost:8080/<namespace>/<key>/<value>`.<br>
To delete certain key you need to launch:<br>
`curl -H "token:<your_token>" -X DELETE localhost:8080/<namespace>/<key>`.<br>
To delete whole namespace you need to launch:<br>
`curl -H "token:<your_token>" -X DELETE localhost:8080/<namespace>`.<br>
For obtain certain value you need to launch:<br>
`curl -H "token:<your_token>" localhost:8080/<namespace>/<key>`.<br>
And for request your full namespace you need to launch:<br>
`curl -H "token:<your_token>" localhost:8080/<namespace>"`.<br>
This script will also create `tokens_base` file with working tokens and directory for each token under your working directory.