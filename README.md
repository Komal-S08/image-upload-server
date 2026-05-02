# Scalable Image Upload Server (No Database)

## 🚀 Overview

This project implements a scalable backend system for uploading images to AWS S3 using:

* Multiple backend servers
* NGINX load balancing
* GitHub Actions CI pipeline

---

## 🛠️ Tech Stack

* Node.js (Express)
* AWS S3 (Storage)
* NGINX (Load Balancer)
* GitHub Actions (CI)

---

## 📂 Project Structure

```
image-upload-server/
├── .github/workflows/ci.yml
├── server.js
├── package.json
├── nginx.conf
```

---

## ⚙️ Setup Steps

### 1. Install dependencies

```
npm install
```

### 2. Create `.env` file

```
AWS_ACCESS_KEY=your_key
AWS_SECRET_KEY=your_secret
AWS_REGION=us-west-2
S3_BUCKET=image-upload-komal-123
PORT=3001
```

---

## ▶️ Run Multiple Instances

### Terminal 1

```
node server.js
```

### Terminal 2

```
$env:PORT=3002
node server.js
```

---

## 🌐 NGINX Configuration

```
events {}

http {
    upstream backend {
        server localhost:3001;
        server localhost:3002;
    }

    server {
        listen 80;

        location /upload {
            proxy_pass http://backend/upload;
        }
    }
}
```

### Start NGINX

```
nginx.exe
```

---

## 🔁 Load Balancing

NGINX distributes requests across multiple backend servers using round-robin.

---

## ☁️ S3 Upload

Images are uploaded to AWS S3 with unique filenames.

Response format:

```
{
  "url": "https://bucket-name.s3.amazonaws.com/image.jpg"
}
```

---

## 🔄 GitHub Actions (CI)

* Triggered on:

  * push
  * pull_request

* Steps:

  * Install dependencies
  * Run server

* Ensures project builds successfully

---

## 🧪 Sample API Request

POST /upload

Form-data:

* Key: image
* Type: File

Example:

```
POST http://localhost/upload
```

---

## 📥 Sample Response

```
{
  "url": "https://image-upload-komal-123.s3.us-west-2.amazonaws.com/xyz.jpg"
}
```

---

## 🎯 Features

✔ Image validation (JPG/PNG, max 2MB)
✔ Scalable backend (multiple instances)
✔ Load balancing with NGINX
✔ CI pipeline with GitHub Actions
✔ No database

---
