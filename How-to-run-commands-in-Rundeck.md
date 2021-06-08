### Introduction

To use spl-token commands we are using RunDeck.

RunDeck is a tool to run scripts and provide an easy-to-use API.  https://docs.rundeck.com/docs/api/rundeck-api.html

### Create Token

To create a token you need to run `spl-token create-token`

We have created this job on Rundeck (https://rundeck.oniabsis.com/project/SUPToken/job/show/e99129cc-3c25-4248-b925-28eddc2bae56).

Now you run this job by using the webhook there:



![image](http://solana-artoken.com/images/image_1.png)

So we need to do a POST Request to 

https://rundeck.oniabsis.com/api/38/webhook/Ez24hCP5a3pi1ANWramvLtm3XSIO3jgm#SOL_create_token

This will execute the command and create a token.

We then use the API to take the output of this command and read the Token unique id. For this purpose we have to use the Execution Output endpoint https://docs.rundeck.com/docs/api/rundeck-api.html#execution-output.

Example output:

![image](http://solana-artoken.com/images/image_2.png)