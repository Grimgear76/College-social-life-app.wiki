# Setting up College Social App 

## Local Setup
### how to setup the college social app localhost
For this project, you need to set up a mongodb account. <br>
It is recommended to do this on your local machine and not through github codespace!

After Cloning the repo, use the command "npm install" in the **client** directory as well as the **backend** directory to download all packages needed for the website. 
Next, add your own **.env** file in the **backend** that has:  
<img width="836" height="167" alt="trash" src="https://github.com/user-attachments/assets/65b75a2c-855b-4ffa-af52-fa4b3138d6f7" />


Lastly, run **two** terminals, one using the command "npm start" in the **backend** directory, and the other using the command "npm run dev" in the **client** directory.

Now, when you type **localhost:3001** in your browser, you should see the website appear!

***
## Online Setup
### how to setup the college social app publicly  
How we did it using a CloudFlare Tunnel to host a private web server publicly, bypassing NAT restrictions.
