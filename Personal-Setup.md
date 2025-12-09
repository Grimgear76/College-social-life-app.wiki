Got you — here is **one single clean Markdown file**, with **zero extra commentary**, ready to **copy-paste directly** into a README.md.

---

# Setting up the College Social App

## Local Setup

### How to Run the College Social App on Localhost

It is recommended to complete setup **on your local machine** rather than GitHub Codespaces.
We used **Visual Studio Code** as our IDE, but you may use any IDE you prefer.

You will need:

* A **free MongoDB Atlas** account + cluster
* **Node.js** installed on your machine

<img width="1499" height="795" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/3308a64e-c494-49a8-bb2f-e30542b05f54" />

---

### 1. Install Dependencies

After cloning the repo, open it in VS Code.

#### Backend dependencies

Navigate to the `backend` directory and run:

```
npm install
```

<img width="1920" height="1080" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/298e9b5f-afa2-4086-8c32-4fa75812017b" />

#### Frontend dependencies

Navigate to the `frontend` directory and run:

```
npm install
```

---

### 2. Create Your `.env` File (Backend)

Inside the **backend** folder, create a file named `.env`.

<img width="1039" height="755" alt="addingtheENVFile" src="https://github.com/user-attachments/assets/5a97be55-6b48-4bce-8728-f512f7b45d71" />

If you don’t see it, make sure **"Show Hidden Files"** is enabled.

Your `.env` file will contain:

<img width="836" height="167" alt="env" src="https://github.com/user-attachments/assets/65b75a2c-855b-4ffa-af52-fa4b3138d6f7" />

---

### 3. Set Up Your MongoDB Cluster

Go to **[MongoDB Atlas](https://account.mongodb.com/account/login?nds=true)** and create an account.

You will see this screen:

<img width="1143" height="925" alt="mongdbselectclusterprice" src="https://github.com/user-attachments/assets/29d615fe-bcad-47a0-9e35-18f217d03bba" />

Choose:

* **Free Cluster**
* Cloud provider of your choice
* Nearest region
* Cluster name

Click **Create Deployment**.

---

### 4. Create a Database User

You will be prompted to create a new DB user:

<img width="786" height="629" alt="mongodbCreatedClusterNowConnect" src="https://github.com/user-attachments/assets/0e72aada-8114-4ebd-a168-55fce5290018" />

Enter a username and password.
Save them — you will need these for the connection string.
Click **Create Database User**.

Close the popup and continue.

<img width="781" height="503" alt="mongodbChooseaConnectionMethod" src="https://github.com/user-attachments/assets/4db64945-7dd1-4fea-aa27-31fd5ec14c12" />

Click **Get Connection String**:

<img width="1114" height="642" alt="mongodbGetConnectionString" src="https://github.com/user-attachments/assets/5dcc1acc-fcee-45b5-b568-d5de94cd0f31" />

Copy the connection string into your `.env` file, and replace:

```
<db_password>
```

with your actual password.

<img width="772" height="932" alt="mongodbConnectionStringDisplay" src="https://github.com/user-attachments/assets/f4bf7829-712d-4d80-93ab-6aa68dfa438b" />

---

### 5. Add Your IP Address (Required by MongoDB)

Go to **Network Access**:

<img width="1885" height="738" alt="mongodbNetworkAccess" src="https://github.com/user-attachments/assets/7749bd06-f14d-42af-a75b-01617577d048" />

Then open **IP Access List**:

<img width="1895" height="545" alt="mongodbIpAccessList" src="https://github.com/user-attachments/assets/bc178b7f-b97b-4794-a2fd-a14083069614" />

Ensure it says:

> Includes your current IP address

If not, add your IP:

<img width="1902" height="680" alt="mongodbIPadde" src="https://github.com/user-attachments/assets/e5dacdb0-302a-42d6-bd36-598d138c91a7" />

---

### 6. Start the App Locally

Open **two terminals** in VS Code.

#### Backend terminal:

```
npm start
```

#### Frontend terminal:

```
npm run dev
```

Now open:

```
http://localhost:3001
```

The website should appear.

---



- registered domain through cloudflare for $4.18
- in cloudflare zero trust, clicked networks and then Connectors to create a tunnel
- tunnel type is cloudflared, gave it a name and clicked to save tunnel
- for installation, i clicked docker as my environment for easy deployment, copied the command and ran it in my terminal
- after connection, I added the domain as the website I registered and for service made it http on localhost 3000. I chose http since cloudflare handles the https part

---

# **Online Setup Guide**

## **Hosting the College Social App Publicly**

To make the College Social App accessible from the internet, you can use a **Cloudflare Tunnel**. This allows you to host a website on your local machine **without** port forwarding, router configuration, or exposing your home network. All traffic is securely routed through Cloudflare.

Before starting, make sure you have completed the Local Setup steps and have:

* A Cloudflare account
* A registered domain
* Docker installed

---

# **Steps to Put the App Online Using Cloudflare Tunnel**

---

## **1. Register a Domain (This can be done through Cloudflare)**

<img width="1646" height="890" alt="registerDomainCloudflare" src="https://github.com/user-attachments/assets/8982b31f-efe0-44bf-81ef-e7cea1288c23" />
<br>

If the domain is purchased through Cloudflare, it automatically appears under your Cloudflare dashboard.

<img width="1646" height="890" alt="registeredDomainCloudflare" src="https://github.com/user-attachments/assets/41f998d8-5f84-4b5b-89b4-50c54cbce911" />
<br>

---

## **2. Create a Tunnel**

Navigate to:

**Cloudflare Zero Trust → Networks → Connectors**

<img width="942" height="636" alt="zeroTrustButtonCloudflare" src="https://github.com/user-attachments/assets/8d1d6e8b-ee40-43be-912a-dfca32bae9ba" />
<br>

<img width="1312" height="736" alt="connectorsCloudflareButton" src="https://github.com/user-attachments/assets/1de08f84-a2ec-41d3-98d4-dcd8dfef1d94" />
<br>

Click **Create a Tunnel**:

<img width="1401" height="721" alt="makeConnectorCloudflare" src="https://github.com/user-attachments/assets/54c6c122-a654-4ceb-b7de-56c7ca5d3ef2" />
<br>

Choose **cloudflared**:

<img width="1147" height="721" alt="selectTypeTunnelCloudflare" src="https://github.com/user-attachments/assets/af790aa1-44c3-4f03-b04d-536411bc6b03" />
<br>

Give the tunnel a name and click **Save Tunnel**:

<img width="1871" height="803" alt="nameTunnelCloudflare" src="https://github.com/user-attachments/assets/92932c24-8079-496a-9b64-2ebec18b1109" />
<br>

---

## **3. Install the Cloudflare Connector (cloudflared)**

When prompted for the installation method, select **Docker**:

<img width="1869" height="807" alt="environmentChooseClouflareTunnel" src="https://github.com/user-attachments/assets/b0dab5a2-0fb2-48bf-b6f6-bc8ddef4973b" />
<br>

Cloudflare provides a Docker command:

```
docker run cloudflare/cloudflared:latest tunnel --no-autoupdate run --token <token>
```

Modify it to use the host network:

```
docker run --network host cloudflare/cloudflared:latest tunnel --no-autoupdate run --token <token>
```

Run this in the terminal of your machine.
<br>
When your machine is connected to the tunnel, under connectors, you should see that cloudflare sees the connection
---

## **4. Configure the Public URL**

Once the tunnel is active, click **Add Route**:

<img width="1890" height="763" alt="addRouteToTunnelCloudflare" src="https://github.com/user-attachments/assets/9d82fc12-24e6-4ccf-a6f7-383f11951d47" />
<br>

Add your registered domain and set:

* **Type:** HTTP
* **URL:**

  ```
  http://localhost:<PORT>
  ```

You select **HTTP** because Cloudflare handles all HTTPS security at the edge and forwards the request through the encrypted tunnel to your server.

---

## **5. Adding the API URL**

When your frontend is loaded in a client’s browser, using API Calls to `localhost` will break — because it points to *their* computer.

To fix this, use the Cloudflare domain in your API URL.

Create a `.env` file in your frontend:

```
API_URL="https://your-cloudflare-domain"
```

<img width="793" height="441" alt="frontendENVFile" src="https://github.com/user-attachments/assets/6f733775-fae2-4a60-9f8b-3b53abd69a41" />
<br>

Replace all instances of `localhost:3001` with:

```
${API_URL}
```

Example:

```
Socket.io = `${API_URL}`;
```

<br>

Ensure your **vite.config.js** looks correct:

<img width="903" height="524" alt="viteconfigmakesure" src="https://github.com/user-attachments/assets/6b88887f-46f8-4783-a56e-a79274e800ef" />
<br>

In your **backend server**, disable Helmet’s CSP:

<img width="914" height="608" alt="contentsecuritypolicy" src="https://github.com/user-attachments/assets/a4cd7f25-078d-4432-b175-1ed6cf32ad6e" />
<br>

---

## **6. Finish & Test**

* Save all settings
* Your Cloudflare Tunnel is now active
* Visit your domain
 ## Even though your website is hosted through Cloudflare, it is not secure from threats visit the security page to learn more:
https://github.com/Grimgear76/College-social-life-app/wiki/Project's-Security
<br>
Your locally running app should now load securely over HTTPS.

---

# **Troubleshooting**

If issues appear, visit Cloudflare’s official guide:

[https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/troubleshoot-tunnels/common-errors/](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/troubleshoot-tunnels/common-errors/)
