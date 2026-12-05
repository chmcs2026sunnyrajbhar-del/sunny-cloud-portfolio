# Sunny Rajbhar — Cloud Computing & DevOps Task 1

A responsive single-page portfolio created for the assignment:
**Host a Static Portfolio on AWS S3 + Serve via CloudFront (HTTPS).**

## Live Links & Resources
- **Live CloudFront URL (HTTPS):** https://d33lgnz6dpjcv5.cloudfront.net
- **GitHub Repository:** https://github.com/chmcs2026sunnyrajbhar-del/sunny-cloud-portfolio
- **S3 Bucket Name:** `sunny-rajbhar-portfolio-2026-01` (`ap-southeast-2`)
- **S3 Website Endpoint (HTTP):** http://sunny-rajbhar-portfolio-2026-01.s3-website-ap-southeast-2.amazonaws.com
- **CloudFront Distribution ID:** `E3D9PXUZRH9ILU`

## Files
- `index.html` — portfolio structure and content (Hero with CTA, About, 3 project cards, Skills, Contact, and footer using Google Fonts & Font Awesome)
- `styles.css` — responsive dark theme and layout
- `README.md` — project overview, deployment steps, commands, and live links
- `DEPLOYMENT_GUIDE.md` — step-by-step S3 + CloudFront walkthrough

## Steps Taken

### 1. Local build & verification
Tested the static site locally in a browser using Python's built-in HTTP server:
```powershell
python -m http.server 8000
```

### 2. Version control & GitHub
Initialized the repository locally and uploaded the project files to GitHub:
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

**Security note:** This assignment path uses S3 static website hosting with a public-read bucket policy (`s3:GetObject`) and a CloudFront custom origin. Keep only public website files in this bucket. For production workloads, AWS recommends keeping the bucket private with Block Public Access enabled and using Origin Access Control (OAC) with the S3 REST origin.

## Submission Checklist
- [x] GitHub repository URL (`https://github.com/chmcs2026sunnyrajbhar-del/sunny-cloud-portfolio`)
- [x] Live CloudFront HTTPS URL (`https://d33lgnz6dpjcv5.cloudfront.net`)
- [x] Screenshot of the S3 bucket policy
- [x] Screenshot of the deployed CloudFront distribution
- [x] README and source files (`index.html`, `styles.css`, `README.md`)
- [ ] Optional 60–90 second screen recording
