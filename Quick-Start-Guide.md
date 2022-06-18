This is a Quick Start Guide to get you up and running with either the Embedded App setup, or the Standalone App approach.

This assumes you are starting with a local instance running for development.  For production deployment and configuration please see the full documentation.


# Embedded App Quick Start

## Create Shopify App in your Shopify Partner Account
1) Create a Shopify Partner account (if you haven't already) - https://www.shopify.com/partners

2) Create a new App (Custom or Public) in your Shopify Partner Admin
[![Shopify App Creation Video Thumbnail](https://i.imgur.com/NRBTvlo.jpg)](https://www.youtube.com/watch?v=rtjbjELMRIo&list=PLE3G9YGfyhtgdMuYpM3UGhmgPm5U9PxLP "Shopify App Creation")

3) Copy down the Shopify App API Key and API Secret Key shown at the end.

## Setup ngrok tunnel
Since you'll be running the application locally, and Shopify needs to be able to talk to the application's API, you need to make the application publicly accessible.  The easiest way to do that is with a free utility called [grok](https://ngrok.com). It creates a secure network tunnel from a public facing hostname and IP address, back to your computer.  It is free, although a paid account means you won't have to keep reconfiguring your application every time your ngrok hostname changes or have any limits on how long you can leave the tunnel up.  Personally I use ngrok all the time and have found the Pro license to be well worth it.  However, you can easily use the free version for this too.

1) [Sign up](https://dashboard.ngrok.com/signup) for your ngrok account

2) Download and install the ngrok client. The instructions for install and connecting to your account are under Getting Started.

3) Test ngrok.  If you're using a free account, you will get a random hostname every time you create the tunnel, and can launch it like this: `ngrok http 8080`

## Get this project building locally


## Configure your local application




0) Create a Shopify Partner account, and create a new App.  You can pick Custom or Public, and give it a name and URL.  Don't worry too much about the URL or Redirection URLs yet, as we will set these up later.  You can even just use `https://test.com` for each.
1) Clone, fork, or download this project.
2) Make sure you can build it, by going into the project directory and running `grade build -xtest`.  If that doesn't complete successfully, figure out why and get it working.  
3) Go to src/main/resources, and copy application-local-example.yml to application-local.yml
4) Update this file with the API key, and API secret key from the Shopify App you created in step 0 (as apiKey and apiSecret properties).
5) Generate an AES encryption key. You can do this easily here - https://www.digitalsanctuary.com/aes-key-generator-free
6) Put that key into the application-local.yml file under tokenEncryptionKey.
7) 