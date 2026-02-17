# 🚀 Dockerized Application Deployment with Nginx Reverse Proxy

## 📌 Project Overview

This project demonstrates how to deploy a Dockerized application behind an Nginx reverse proxy on a Linux (Ubuntu) server.

The goal of this project is to understand:

- Docker container deployment
- Port mapping (Host → Container)
- Nginx reverse proxy configuration
- Production-style debugging
- Traffic flow architecture

This setup mimics real-world DevOps production deployments.

---

## 🏗 Architecture

```
        User (Browser)
              │
              ▼
      Nginx (Port 80 - Host)
              │
              ▼
   Docker Container (Port 3000)
              │
              ▼
        Application (Nginx)
```

### Traffic Flow

1. User sends request to server IP (Port 80)
2. Host Nginx receives request
3. Nginx forwards request to Docker container (Port 3000)
4. Container processes request and sends response back

---

## 🛠 Technologies Used

- Ubuntu Linux
- Docker
- Nginx
- Git
- Linux Networking
- Reverse Proxy Concepts

---

# ⚙️ Implementation Steps

---

## ✅ Step 1: Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
```

Verify installation:

```bash
docker --version
sudo systemctl status docker
```

---

## ✅ Step 2: Run Docker Application

Run Nginx container:

```bash
sudo docker run -d -p 3000:80 --name myapp nginx
```

Explanation:

- `-d` → Run in background
- `-p 3000:80` → Map host port 3000 to container port 80
- `--name myapp` → Container name
- `nginx` → Docker image

Verify:

```bash
docker ps
```

Test direct access:

```
http://server-ip:3000
```

---

## ✅ Step 3: Install Nginx on Host

```bash
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

Verify:

```bash
sudo systemctl status nginx
```

---

## ✅ Step 4: Configure Nginx Reverse Proxy

Create configuration file:

```bash
sudo nano /etc/nginx/sites-available/dockerapp
```

Add the following configuration:

```nginx
server {
    listen 80 default_server;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Enable configuration:

```bash
sudo ln -s /etc/nginx/sites-available/dockerapp /etc/nginx/sites-enabled/
```

Test configuration:

```bash
sudo nginx -t
```

Restart Nginx:

```bash
sudo systemctl restart nginx
```

---

## ✅ Final Testing

Direct container access:

```
http://server-ip:3000
```

Reverse proxy access:

```
http://server-ip
```

Both should display the same content.

---

# 🔍 Debugging & Troubleshooting Performed

During implementation, the following checks were performed:

### 1️⃣ Verified Docker Container Running

```bash
docker ps
```

### 2️⃣ Tested Backend Service Directly

```bash
curl http://localhost:3000
```

### 3️⃣ Verified Active Nginx Configuration

```bash
sudo nginx -T
```

### 4️⃣ Checked Port Usage

```bash
sudo lsof -i :80
```

### 5️⃣ Removed Conflicting Default Configurations (if present)

```bash
sudo rm /etc/nginx/sites-enabled/default
```

---

# 🧠 Key Concepts Learned

- Docker container networking
- Port mapping (Host to Container)
- Reverse proxy architecture
- Nginx configuration structure
- Debugging production deployment issues
- Traffic routing and request forwarding
- Server-level troubleshooting

---

# 🎯 Interview Explanation

If asked:

**"Have you deployed any application using Docker and Nginx?"**

You can answer:

> Yes. I deployed a containerized application using Docker and configured Nginx as a reverse proxy. The user traffic hits Nginx on port 80, which forwards requests to the Docker container running on port 3000. I verified traffic flow using curl and debugged configuration conflicts using nginx -T and port inspection tools.

---

# 🚀 Future Enhancements

- Add SSL using Certbot (HTTPS)
- Use Dockerfile for custom application
- Implement Docker Compose
- Deploy on AWS EC2
- Add Load Balancer
- Integrate CI/CD pipeline
- Add monitoring (Prometheus + Grafana)

---

# 📁 Project Structure

```
docker-nginx-reverse-proxy-deployment/
│
├── README.md
└── screenshots/ (optional)
```

---

# 👨‍💻 Author

Shrish Pattewar  
DevOps & Cloud Enthusiast  
B.Tech CSE | Linux | Docker | AWS | Kubernetes  

---

# 📌 Conclusion

This project demonstrates a foundational DevOps deployment model used in production environments. It showcases understanding of containerization, reverse proxy configuration, and real-world debugging skills.
