## Cloudflare Tunnel setup
user manual how to setup your own website using this github:  
https://github.com/Grimgear76/College-social-life-app/wiki/Step-up  
<br>
### Connection overview between a user and our personal server using Cloudflare Tunnel
<img width="1024" height="768" alt="Your paragraph text" src="https://github.com/user-attachments/assets/4c8866a9-4597-4376-b9ec-10499302573f" />

<br>

## Cloudflare's Tunnel Diagram
![handshake eh3a-Ml1_1IcAgC](https://github.com/user-attachments/assets/c3aa68a0-6817-4740-bae6-13aa58c46f01)


## localhost Network setup
<img width="931" height="663" alt="localhost network diagram" src="https://github.com/user-attachments/assets/e5d40f28-4f93-4264-a529-5f2fd2f65793" />

## Problems  
Since we used the Docker Cloudflare Tunnel, the initial connection was unable to access the host’s internal network because Docker is configured to look at its own network instead of the host’s network. By switching Docker to use the host network with a simple command, the container gained full visibility of the host’s network and services running on the host network. The Cloudflare Tunnel was then configured to forward all incoming traffic from the domain to localhost:3001, where the website is being hosted. <br> 
<img width="1001" height="402" alt="dockerexplained" src="https://github.com/user-attachments/assets/daa86d49-129e-4763-9366-6f55702fade7" />


