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

## Online Setup

### Hosting the College Social App Publicly

The app can be hosted publicly using a **Cloudflare Tunnel**, which allows a local machine to be safely accessed from the internet without port forwarding or exposing your home network.

- registered domain through cloudflare for $4.18
- in cloudflare zero trust, clicked networks and then Connectors to create a tunnel
- tunnel type is cloudflared, gave it a name and clicked to save tunnel
- for installation, i clicked docker as my environment for easy deployment, copied the command and ran it in my terminal
- after connection, I added the domain as the website I registered and for service made it http on localhost 3000. I chose http since cloudflare handles the https part