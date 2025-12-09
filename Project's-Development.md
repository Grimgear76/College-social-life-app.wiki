This is our development journey!


## User Stories 
<img width="772" height="531" alt="user stories" src="https://github.com/user-attachments/assets/717c88ca-4c7f-459e-9ceb-651a6ffdf2ac" />


## Validation Sketch

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0c1b9ee9-4f8a-412c-bed0-4396725ef034" width="400" /><br>
      <strong>Login Page</strong>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d2138268-34b5-4008-b6c3-ce4413c30fda" width="400" /><br>
      <strong>Home Page</strong>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/18559950-8422-47f8-8b10-15d30dc7498a" width="400" /><br>
      <strong>Profile Page</strong>
    </td>
  </tr>
</table>


## Website FlowChart
<img width="962" height="723" alt="Website Flowchart" src="https://github.com/user-attachments/assets/35f13f94-21cd-4e3a-a20c-05cac76db38f" />



UML diagrams (use case, class, sequence)


---

## **System Architecture**

### **MERN Stack: MongoDB, Express, React, Node.js**

<img width="629" height="476" alt="image" src="https://github.com/user-attachments/assets/a3bbc31b-8dea-4e9b-8a68-595540bed3ac" />
<br>

The MERN stack provides a full JavaScript environment across the frontend, backend, and database. This makes development faster, more consistent, and easier to maintain.

---

## **Why MERN for This Project**

### **1. One Language Everywhere**

MERN uses JavaScript throughout the entire system. This means:

* Faster development
* Easier debugging
* Smooth data flow (JSON → JSON → JSON)

### **2. Asynchronous, Real-Time Friendly**

Node.js is asynchronous and non-blocking, which makes it perfect for:

* Live updates
* Messaging
* Notifications
* Frequent API requests

This matches how a social app behaves.

### **3. Flexible & Scalable**

MongoDB allows flexible document structures, which is ideal for evolving social data like posts, comments, and user profiles.

Both Node.js and MongoDB scale horizontally, meaning the app can grow with more users.

### **4. Strong UI Performance**

React is optimized for dynamic interfaces, fast rendering, and smooth page interactions—key features for a social feed.

---

## **Advantages**

* One language (JavaScript) across the full stack
* Great for real-time features (Socket.io, updates, notifications)
* Flexible data storage with MongoDB
* Easy scaling for future growth
* Large ecosystem and community support

---

## **Disadvantages**

* MongoDB isn’t ideal for heavy relational or financial data
* React and state management can be complex
* Node.js struggles with CPU-heavy tasks
* Schema flexibility in MongoDB can lead to inconsistent data if not structured well

---

## **Why MERN Fits This Project**

The MERN stack aligns well with the goals of the College Social App:

* **Fast development**
* **Interactive, real-time interface**
* **Evolving user-generated content**
* **Easy scalability for more users**
* **Smooth integration between frontend and backend**

It provides a modern, efficient, and future-proof foundation for a social web application.

---

## WebSockets
<img width="800" height="480" alt="675876d2c1b4c2e19199ea4d_63fe488452cc63cf1cb0ae45_148 2" src="https://github.com/user-attachments/assets/1f89a908-629e-4019-a091-df35949e26b1" />


### how websockets communicate: 
<img width="932" height="676" alt="websocketComms" src="https://github.com/user-attachments/assets/445ab37a-2495-4fa2-a6a4-3bfe480f523b" />

---
## Redux Store and States
<img width="800" height="596" alt="image" src="https://github.com/user-attachments/assets/a8ab88d3-da2e-4f9b-9404-2dbd8e9dba18" />
<br>

---
## API Calls
<img width="831" height="617" alt="API CALL explain" src="https://github.com/user-attachments/assets/b2ef9a5f-744a-4a49-baec-f35a3f50c2fa" />
<br>
<br>
An API call is a way for two computers or programs to communicate using a shared set of rules. These rules define what data is sent, how it’s formatted, and how each side should respond. In this example, our rule is that posts should be formatted to include a post id, user id, amount of likes, an array of comments, a picture path, and the description in that order. When the client sends a request, the server responds using this agreed-upon structure so the client knows how to interpret the data. If the data is missing required fields or formatted incorrectly, the API request will fail or return errors.

---
# Problems

In the early versions of the project, the frontend communicated with the backend using traditional API calls (HTTP requests). This worked well for simple interactions (logging in, creating posts, fetching data), but it fell short when we introduced a **live and dynamic feed** feature.

## **Why Standard API Calls Weren’t Enough**

Standard API calls follow a strict **request–response** cycle:

1. The frontend sends a request
2. The backend sends a response
3. The connection closes

This works for a single user, but as soon as multiple users are active, it fails to behave like a real-time feed. The response only goes to the user that made the request, because **they are the only one connected to the server during that transaction**.

This creates a version mismatch:

* User 1 (who sent the request) receives the newest data
* User 2 receives nothing and remains one version behind until *they* manually send their own request

This makes the feed feel outdated and prevents true live updates.

---

## **How WebSockets Fix the Problem**

WebSockets solve this issue by creating a **persistent, two-way communication channel** for each user between the frontend and backend.

Because the connection stays open:

* The backend can push updates to **all connected clients**, not just the one who triggered an action
* Every user receives the latest data instantly
* The feed becomes truly live without constant polling or refreshes

This persistent connection is the core of how most real-time systems—live feeds, chats, notifications, dashboards—remain efficient and instantly responsive.