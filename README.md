# Sunny Rajbhar — Cloud Computing & DevOps Task 1

A responsive single-page portfolio created for the assignment:
**Host a Static Portfolio on AWS S3 + Serve via CloudFront (HTTPS).**

## Files
- `index.html` — portfolio structure and content
- `styles.css` — responsive dark theme and layout
- `README.md` — project overview and GitHub instructions
- `DEPLOYMENT_GUIDE.md` — beginner-friendly S3 + CloudFront walkthrough

The page includes a hero section with a CTA, About, three project cards, Skills, Contact, and a footer. It uses Google Fonts and Font Awesome.

## Before publishing
1. Replace `your-email@example.com` in `index.html` with your real email.
2. Review the two GitHub project links in `index.html`.
3. Update project descriptions/skills to reflect what you want to show.
4. This page loads Google Fonts and Font Awesome from CDNs, so those assets need an internet connection.

## Run locally
Open `index.html` in Chrome, Edge, or Firefox. No build tool is required.

## Push to GitHub
Create an empty GitHub repository first, then run these commands from this project folder. Replace the URL with your repository's URL.

```bash
git init
git add .
git commit -m "Create cloud portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/sunny-cloud-portfolio.git
git push -u origin main
```

## AWS deployment
Follow `DEPLOYMENT_GUIDE.md` for the console steps.

**Assignment path used in the guide:** S3 static website hosting + public-read website objects + CloudFront custom origin pointing to the S3 website endpoint. CloudFront redirects visitors from HTTP to HTTPS.

**Security note:** This assignment path makes the portfolio objects publicly readable from the S3 website endpoint. Keep only public website files in this bucket. AWS recommends the more secure private S3 bucket + CloudFront Origin Access Control (OAC) pattern for production. That pattern uses the S3 REST origin, not the S3 website endpoint, and is explained as an alternative in the guide.

## Submission checklist
- [ ] GitHub repository URL
- [ ] Live CloudFront HTTPS URL
- [ ] Screenshot of the CloudFront distribution
- [ ] Screenshot of the S3 bucket policy
- [ ] README and source files
- [ ] Optional 60–90 second screen recording

**Deployment status:** The source code is prepared. It has not been uploaded to your AWS account, published to CloudFront, or pushed to GitHub. Those steps require you to use your own accounts. Add your real GitHub and CloudFront URLs after publishing.
