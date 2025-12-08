# Setting up College Social App 

## Local Setup
### how to setup the college social app localhost
For this project, you need to set up a mongodb account.


After Cloning the repo, use the command "npm install" in the **client** directory as well as the **backend** directory to download all packages needed for the website. 
Next, add your own **.env** file in the **backend** that has: 

PORT = 3001;
MONGO_URL = "<input mongodb url>"
JWT_SECRET = "<input your own secret phrase>"

Lastly, run **two** terminals, one using the command "npm start" in the **backend** directory, and the other using the command "npm run dev" in the **client** directory.

Now, when you type **localhost:3001** in your browser, you should see the website appear!

***
## Online Setup
### how to setup the college social app publicly  
How we did it using a CloudFlare Tunnel to host a private web server publicly, bypassing NAT restrictions.
