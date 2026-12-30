# Sunny Rajbhar — Cloud Computing & DevOps Portfolio

A responsive single-page portfolio built with HTML and CSS, deployed for:
- **Task 1:** Host a Static Portfolio on AWS S3 + Serve via CloudFront (HTTPS)
- **Task 2:** Containerization Using Docker (Nginx) and Deployment on an AWS EC2 Virtual Machine

## Live Links & Resources
- **Task 1 — Live CloudFront URL (HTTPS):** https://d33lgnz6dpjcv5.cloudfront.net
- **Task 1 — S3 Bucket Name:** `sunny-rajbhar-portfolio-2026-01` (`ap-southeast-2`)
- **Task 1 — S3 Website Endpoint (HTTP):** http://sunny-rajbhar-portfolio-2026-01.s3-website-ap-southeast-2.amazonaws.com
- **Task 1 — CloudFront Distribution ID:** `E3D9PXUZRH9ILU`
- **Task 2 — Live EC2 Public IP URL:** `http://<EC2_PUBLIC_IP>` *(update after EC2 launch)*
- **GitHub Repository:** https://github.com/chmcs2026sunnyrajbhar-del/sunny-cloud-portfolio

## Files
- `index.html` — portfolio structure and content (Hero with CTA, About, 3 project cards, Skills, Contact, and footer using Google Fonts & Font Awesome)
- `styles.css` — responsive dark theme and layout
- `Dockerfile` — Nginx Alpine container configuration for Task 2
- `.dockerignore` — excludes Git metadata and docs from the container image
- `README.md` — project overview, deployment steps, commands, and live links
- `DEPLOYMENT_GUIDE.md` — step-by-step S3 + CloudFront walkthrough for Task 1

---

## Task 1: AWS S3 + CloudFront Deployment

### 1. Local build & verification
```powershell
python -m http.server 8000
```

### 2. Version control & GitHub
```powershell
git init -b main
git add .
git commit -m "Create cloud portfolio"
git remote add origin https://github.com/chmcs2026sunnyrajbhar-del/sunny-cloud-portfolio.git
```

### 3. AWS S3 Static Website Hosting
1. Created a general-purpose S3 bucket `sunny-rajbhar-portfolio-2026-01` in `ap-southeast-2`.
2. Uploaded `index.html`, `styles.css`, and `README.md` to the bucket root.
3. Enabled **Static website hosting** with **Index document** set to `index.html`.
4. Turned off **Block all public access** and applied a public-read (`s3:GetObject`) bucket policy for `arn:aws:s3:::sunny-rajbhar-portfolio-2026-01/*`.
5. Verified the S3 website endpoint loads (`http://sunny-rajbhar-portfolio-2026-01.s3-website-ap-southeast-2.amazonaws.com`).

### 4. AWS CloudFront CDN (HTTPS)
1. Created CloudFront distribution `E3D9PXUZRH9ILU` (`sunny-cloud-portfolio`) using a custom origin pointing to `sunny-rajbhar-portfolio-2026-01.s3-website-ap-southeast-2.amazonaws.com`.
2. Configured origin protocol to **HTTP only** (required for S3 website endpoints).
3. Set **Viewer protocol policy** to **Redirect HTTP to HTTPS** and **Default root object** to `index.html`.
4. Verified HTTPS delivery at `https://d33lgnz6dpjcv5.cloudfront.net`.

**Security note:** The Task 1 assignment path uses S3 static website hosting with a public-read bucket policy (`s3:GetObject`) and a CloudFront custom origin. Keep only public website files in this bucket. For production workloads, AWS recommends keeping the bucket private with Block Public Access enabled and using Origin Access Control (OAC) with the S3 REST origin.

---

## Task 2: Docker Containerization & AWS EC2 Deployment

### Dockerfile
```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80
```

### Build & Run Locally (with Docker Desktop / Linux Docker)
```bash
docker build -t portfolio-website .
docker images
docker run -d -p 8080:80 portfolio-website
docker ps
# Open http://localhost:8080
```

### Deploy on AWS EC2 (Ubuntu VM)
1. **Launch EC2 instance:** Ubuntu Server LTS, Free Tier eligible (`t2.micro` or `t3.micro`), create/download a `.pem` key pair, and allow inbound **SSH (port 22)** + **HTTP (port 80)** in the Security Group.
2. **Connect to the VM via SSH:**
   ```bash
   ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
   ```
3. **Install & start Docker on Ubuntu:**
   ```bash
   sudo apt update
   sudo apt install docker.io -y
   sudo systemctl start docker
   sudo systemctl enable docker
   sudo usermod -aG docker ubuntu
   # Log out and SSH back in (or run: newgrp docker)
   docker --version
   ```
4. **Clone repo, build image, and run container on port 80:**
   ```bash
   git clone https://github.com/chmcs2026sunnyrajbhar-del/sunny-cloud-portfolio.git
   cd sunny-cloud-portfolio
   docker build -t portfolio-website .
   docker run -d -p 80:80 portfolio-website
   docker ps
   ```
5. **Verify live website:** Open `http://<EC2_PUBLIC_IP>` in a browser.

---

## Submission Checklists

### Task 1 Checklist
- [x] GitHub repository URL (`https://github.com/chmcs2026sunnyrajbhar-del/sunny-cloud-portfolio`)
- [x] Live CloudFront HTTPS URL (`https://d33lgnz6dpjcv5.cloudfront.net`)
- [x] Screenshot of the S3 bucket policy
- [x] Screenshot of the deployed CloudFront distribution
- [x] README and source files (`index.html`, `styles.css`, `README.md`)
- [ ] Optional 60–90 second screen recording

### Task 2 Checklist
- [x] `Dockerfile` created (`FROM nginx:alpine`, `COPY . /usr/share/nginx/html`, `EXPOSE 80`)
- [ ] `Dockerfile` & updated `README.md` uploaded to GitHub repository
- [ ] Ubuntu EC2 instance launched with port 80 open
- [ ] Docker container built & running on EC2 (`docker ps` screenshot)
- [ ] Live website verified at `http://<EC2_PUBLIC_IP>`
- [ ] `README.md` updated with real EC2 Public IP URL
