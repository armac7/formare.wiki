**!! This process can be followed to either deploy Formare or make a new Node.JS GCP server.**

## Table of Contents
- [Setting Up The Server](#setting-up-the-server)
  - [GCP](#gcp)
    - [Adding SSH to your server](#adding-ssh-to-your-server)
    - [Setting up Nginx](#setting-up-nginx)
  - [GitHub Repo](#github-repo)
    - [Deploying Formare](#deploying-formare)
    - [Deploying a new app](#deploying-a-new-app)
  - [Web App (Local)](#web-app-local)
    - [NPM](#npm)
    - [NodeJS](#nodejs)
    - [API Call](#api-call)
    - [Clone to GCP](#back-to-gcp)
    - [PM2](#pm2)
  - [Explanation of PM2 and Nginx](#explanation-of-pm2-and-nginx)


***


# **Setting Up The Server**

## **GCP**
- [Create your VM (e2-medium)](https://github.com/barrycumbie/fantastic-barnacle-devops/wiki/create-gcp-compute-engine-vm-instance)
- Give the server your public SSH key
- Set the server to accept HTTP and HTTPs on the firewall
- Set up PM2
- Set up Nginx and reverse proxy

### Adding SSH to your server
1. Go to your terminal and grab your .pub key. 

```
cd ./ssh
ls
```
If you don't already have a key, or want one specifically for GCP, do the following:
```
ssh-keygen -t ed25519 -f ~/.ssh/my-key
```
2. Add your key 
- First, do `cat my-key.pub`.
- Copy the whole line
- Go to your VM, click edit.
- Scroll to SSH section and add your key.

### Setting up Nginx
1. Install Nginx
- ```sudo apt install nginx```
2. Start and enable Nginx
```
sudo systemctl start nginx
sudo systemctl enable nginx
```
3. Delete and unlink the default Nginx config file
```
sudo unlink /etc/nginx/sites-enabled/default
sudo rm /etc/nginx/sites-enabled/default
```
4. Add the new config file to Nginx
- First, create the new file with vim: 
```sudo vim /etc/nginx/sites-available/reverse-proxy```
- Copy this config into the file:
```
server {
  listen 80;
  server_name _;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```
Then save and exit with `:qa`
5. Add the following symbolic link: ```sudo ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/```
6. Restart Nginx
```
sudo nginx -t # tests the syntax
sudo systemctl reload nginx
```

## GitHub Repo
Here is where the guide runs into a fork. The following section is for setting up Formare on your GCP server, anything after that is for a unique GCP application.

### Deploying Formare
1. Clone the Formare GitHub repo to the GCP server.
2. Run `sudo apt install -y node` to download node and npm.
3. `cd` into the repo folder and then `cd` into `/client`.
4. In `/client`, do `npm i` and let npm install the necessary packages.
5. Still in `/client`, run `npm run build` to build the React app.
6. `cd` out of `/client` and into `/server`
7. Create the `.env` file with the following structure:
```
MONGO_URI=<your-mongodb-connection-key>
SESSION_SECRET=<your-session-secret>
OPENAI_API_KEY=<your-open-api-key>
```
8. Run `npm i` again in `/server` and let the necessary packages be installed.
9. From here, you should be able to use `node app.js` to run Formare, or you can use PM2 following the [PM2 portion](#pm2) of the guide.

**NOTES:**
- **You will have to set up a [MongoDB account](https://www.mongodb.com/) and follow the connection guide for your cluster.**
- **If you want OpenAI to also work, you'll need to pay for an OpenAI API key.**
- **Step 5 will have to be repeated anytime anything in `/client` is changed unless you change the routes to utilize `npm run build` and a secondary localhost server instead for development.**

### Deploying a new app
This part is really simple, and is ran through by GitHub itself. However, there is something necessary. On the `.gitignore`, instead of none, click the drop down and use `node`.

## Web App (Local)
Follow the steps when setting up the GitHub repo to initialize the repo on your devbox.

Overview:
- Initialize NPM (install first `sudo apt install -y node`)
- Install necessary NPM (Node Package Manager) dependencies
- Set up a basic NodeJS server
- Serve static files from backend to user

### NPM
1. Use the following command to initialize NPM:
```npm init -y```
This will say yes to all the thousands of prompts it gives you automatically and configure `package.json`.
2. Install the dependencies. For this project we will be using `express, dotenv, mongoose, nodemon, express-session`.
```
npm install express dotenv mongoose
npm install --save-dev nodemon
```
3. Go to `package.json` and either add or edit `scripts` to include the following:
```
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "node app.js"
  }
```

### NodeJS

1. Create your app.js file.
2. Add the following code:
```app.js
import 'dotenv/config'; 
import express from 'express';
import { fileURLToPath } from 'url';
import { dirname, join } from 'path';

import { connectDB } from './config/db.js';

// to get __dirname in ES6
const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
console.log('Current directory:', __dirname)
console.log('Current file:', __filename)

const app = express()

connectDB();

app.use(express.static(join(__dirname, 'public')));
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.get('/', (req, res) => {
  res.sendFile(join(__dirname, 'public', 'index.html'));
})

app.listen(3000, () => {
  console.log('Server is running on http://localhost:3000')
});
```
3. Create the folder `public`.
4. Create the file `index.html` inside of `/public` and add the following code:
``` 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exam Work</title>
</head>
<body>
<h1>Hello, There!</h1>
<p id="apiContent>API Failure</p>
</body>
</html>
```
You will edit this as you need.
<br>
5. Create folder `config` and create the file `db.js` inside of it.
<br>
6. Add the following code to `db.js`:
```
import mongoose from 'mongoose';

export async function connectDB() {
    try {
        await mongoose.connect(process.env.MONGO_URI, { dbName: '<name-of-database>' });

        console.log('Connected to MongoDB');
        console.log("Database: ", mongoose.connection.name);
    } catch (err) {
        console.error('MongoDB connection error:', err);
        process.exit(1); // Exit the process with an error code
    }
}
```
7. Go to MongoDB Atlas, create your cluster, and grab the Mongo connect key to that cluster.
8. Create the file `.env` in your project and add your MongoDB key to it:
```
MONGO_URI=<mongo-key>
```

9. Whitelist your current IP on MongoDB `(Security & Networking -> IP Whitelist)`
And, your project should now serve a basic index.html and be connected to your MongoDB.

### API Call
Now lets set up your API call to your database.
1. Create a collection `messages` in your database.
2. Create a document with the following: `{ "title": "my-message", "content", "100% on this exam for sure" }`
3. Create folder `routes` and `config` in your project.
4. Create file `dbRoutes.js` in `routes` with the following code inside:
```
import express from 'express';
import { getMessage } from '../controllers/dbControllers.js';

const router = express.Router();

router.get('/api/message', getMessage);

export default router;
```

5. Create file `dbControllers.js` in `controllers` with the following code inside:
```
import mongoose from "mongoose";
import { Message } from '../models/message.js'

export async function getMessage(req, res) {
     try {
         const message = await Message.findOne({ title: "my-message" });

        if (message) {
            console.log(message);
        }  else {
           console.log("Message not found");
        }
     } catch (err) {
        console.error('Error getting message:', err);
        res.status(500).json({ message: 'Error getting message' });
     }
}
```
6. Create folder `models` and file `Message.js`:
```
import mongoose from 'mongoose';

const messageSchema = new mongoose.Schema({
    title: { type: String, required: true, unique: true },
    content: { type: String, required: true }
});

export const Message = mongoose.model('Message', messageSchema);
```
7. Inside `public`, create folder `api` and file inside it named `getMessage.js` with the following:
```
document.addEventListener("DOMContentLoaded", async function() {
    const message = document.getElementById("apiMessage");

    if (message) {
        try {
            const response = await fetch("/api/message");
            if (!response.ok) throw new Error("Failed to fetch API message");

            const data = await response.json();
            message.textContent = data.message;
        } catch (err) {
            console.error(err);
            message.textContent = "Error fetching API message.";
        }
    }
});
```
Presuming we did this all correctly, you should now have an API call.

### Back to GCP
1. Go back to your GCP server and clone your repo (might need to install git, `sudo apt install git`)
2. Install node `sudo apt install -y node`
3. Run `npm i` to download dependencies.
4. Create the `.env` file and copy the contents of your local `.env` file to it.
5. Test `node app.js` and fix problems that might flag.
6. Now, you can set up PM2.

### PM2 
1. Install PM2 through npm with `sudo npm install pm2`
2. Start the application by using the command `pm2 start app.js` in the directory with the Node.JS `app.js` file.
3. Use `pm2 startup` to generate a command for PM2 to run on server startup and save it with `pm2 save`
4. Now, PM2 should be reliably set up.

## Explanation of PM2 and Nginx

**PM2** <br>
_"PM2 is a process manager for Node.js applications that helps manage and scale Node.js processes across multiple cores. PM2 provides built-in load balancing capabilities for Node.js applications, which means it can distribute client requests across multiple instances of the application to optimize performance and maintain high availability. PM2 is primarily designed for managing Node.js applications and runs on various platforms like Linux, Mac, and Windows."_ [(stackshare.io)](https://stackshare.io/stackups/nginx-vs-pm2)

**Nginx** <br>
_"nginx is a full-featured web server that supports various protocols like HTTP, HTTPS, WebSocket, and more. It can also serve static files, handle SSL/TLS encryption, and perform advanced configurations like URL rewriting and caching. nginx can act as a reverse proxy, meaning it can receive client requests and forward them to backend servers based on various rules, such as load balancing algorithms or specific URLs. This allows nginx to serve as a gateway between clients and backend applications, offering additional security and flexibility."_ [(stackshare.io)](https://stackshare.io/stackups/nginx-vs-pm2)
