# Beginner deployment guide — AWS S3 + CloudFront

This guide follows the S3 static-website-endpoint method described in the assignment. Do each step in order.

## A. Prepare and test the website

1. Extract `Sunny_Rajbhar_Cloud_DevOps_Task1.zip`.
2. Open the `sunny-cloud-portfolio` folder.
3. Open `index.html` in a browser.
4. Check that the page looks correct on desktop and mobile.
5. In `index.html`, replace `your-email@example.com` with your own email address. Save the file.

The website is static: it contains HTML and CSS and does not need a database or backend.

## B. Push the code to GitHub

1. Sign in to GitHub and create a new empty repository named `sunny-cloud-portfolio`.
2. Open PowerShell in the extracted `sunny-cloud-portfolio` folder.
3. Run the commands below. Replace the GitHub URL with your own repository URL.

```powershell
git init
git add .
git commit -m "Create cloud portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/sunny-cloud-portfolio.git
git push -u origin main
```

If Git asks for your identity, configure your name and email with `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`, then retry the commit.

## C. Create an S3 bucket

1. Sign in to the AWS Management Console.
2. Search for **S3** and open the S3 service.
3. Select **Create bucket**.
4. Enter a globally unique lowercase bucket name, for example `sunny-rajbhar-portfolio-2026-abc123`. Bucket names are globally unique, so change the example if AWS says it is taken.
5. Choose a region close to your users. For a learner in India, Mumbai (`ap-south-1`) is a reasonable choice.
6. For this assignment's public website-endpoint method, keep in mind that you will need to adjust the bucket's Block Public Access settings in the next section.
7. Create the bucket.

## D. Enable static website hosting

1. Open your bucket.
2. Select the **Properties** tab.
3. Scroll to **Static website hosting** and select **Edit**.
4. Choose **Enable** / **Use this bucket to host a website**.
5. Set **Index document** to exactly `index.html` (case-sensitive).
6. Save changes.
7. Copy the **Bucket website endpoint** shown in this section. Keep it for the CloudFront origin step.

## E. Upload the website files

1. Open the bucket's **Objects** tab.
2. Choose **Upload**.
3. Add `index.html`, `styles.css`, and `README.md` from the project folder. You can also upload `DEPLOYMENT_GUIDE.md`, though it is not required by the website.
4. Upload the files to the bucket root (not inside another folder).
5. Confirm that `index.html` and `styles.css` appear in the object list.

## F. Configure the S3 bucket policy for this assignment method

**Important:** The next steps make the objects in this bucket publicly readable. Use this bucket only for public portfolio files. Do not upload private documents, passwords, access keys, or personal records.

1. Open the bucket's **Permissions** tab.
2. Under **Block public access (bucket settings)**, choose **Edit**.
3. Clear **Block all public access** and save. Confirm the warning. If an account-level public-access block still overrides this bucket setting, the policy may be rejected; do not change account-wide controls unless you understand the impact and have permission.
4. Under **Bucket policy**, choose **Edit**.
5. Paste the policy below, replacing `YOUR-BUCKET-NAME` with your exact bucket name:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

6. Save changes. This policy grants read access to objects only. It does not grant upload, delete, or bucket-list permissions.
7. Take a screenshot of the saved bucket policy for your assignment.

## G. Test the S3 website endpoint

1. Return to **Properties** → **Static website hosting**.
2. Open the bucket website endpoint.
3. Check that the portfolio loads.
4. If it shows `403` or `404`, check that:
   - `index.html` is in the bucket root;
   - the index document is spelled exactly `index.html`;
   - the bucket policy contains the exact bucket name;
   - public-access settings are not blocking the policy;
   - the files uploaded successfully.

The S3 website endpoint itself uses HTTP. It does not provide HTTPS. CloudFront will provide HTTPS to visitors.

## H. Create a CloudFront distribution

For the assignment's website-endpoint setup, CloudFront must use the **S3 static website endpoint as a custom origin**.

1. Open the **CloudFront** service in AWS.
2. Choose **Create distribution**.
3. In **Origin domain**, enter/select the S3 **website endpoint hostname** copied from S3. It looks similar to `YOUR-BUCKET-NAME.s3-website-ap-south-1.amazonaws.com`. Do not paste `http://` and do not select the normal S3 REST bucket origin by mistake.
4. Set the origin protocol to **HTTP only** if the console shows the origin protocol option. This is necessary because S3 website endpoints do not support HTTPS from CloudFront to the origin.
5. For the default cache behavior, set **Viewer protocol policy** to **Redirect HTTP to HTTPS**.
6. Set **Default root object** to `index.html` in the distribution's general settings if the field is shown during creation; otherwise edit the distribution after creation and set it there.
7. Keep the default settings for the other options unless the assignment instructor gives different values.
8. Create the distribution.
9. Wait until the distribution status changes to **Deployed**.
10. Copy the distribution's domain name, which looks like `dxxxxxxxxxxxx.cloudfront.net`.
11. Open `https://YOUR-CLOUDFRONT-DOMAIN.cloudfront.net` in a browser. Confirm that the site loads and the address starts with `https://`.
12. Take a screenshot showing the distribution, its status as Deployed, and its domain name.

## I. Update your README and submit

Add these real values to the README or your submission document:

- GitHub repository: `https://github.com/YOUR-GITHUB-USERNAME/sunny-cloud-portfolio`
- S3 bucket name: `YOUR-BUCKET-NAME`
- CloudFront URL: `https://YOUR-CLOUDFRONT-DOMAIN.cloudfront.net`

Submit:
1. `index.html`
2. `styles.css`
3. Any assets used (this version does not require local image files)
4. GitHub repository link
5. Live CloudFront HTTPS URL
6. Screenshot of CloudFront distribution
7. Screenshot of S3 bucket policy
8. README

Optional: record a 60–90 second screen recording showing the live website.

## J. Cost and cleanup

AWS services can incur charges depending on usage, region, account eligibility, and current pricing. Check AWS pricing before creating resources. When finished with the assignment, remove resources you no longer need. To delete an S3 bucket, first delete its objects; then delete the bucket. Disable/delete the CloudFront distribution first (CloudFront may require it to be disabled before deletion), then remove the S3 bucket. Check current AWS instructions and any billing dashboard usage before closing the task.

## Important: website endpoint method vs private bucket + OAC

This guide follows the assignment's explicit **S3 static website hosting + bucket policy + CloudFront website-endpoint origin** workflow. It makes portfolio objects publicly readable.

AWS also recommends a more secure architecture for production: keep S3 Block Public Access enabled, use the bucket's normal S3 REST endpoint as the CloudFront origin, configure Origin Access Control (OAC), and allow CloudFront to read the bucket through a bucket policy. In that architecture, CloudFront sets the default root object to `index.html`; it is not the same as using the S3 website endpoint as a custom origin. Do not mix the two origin methods:
- **Assignment website-endpoint path:** public-read bucket policy; CloudFront custom origin; origin uses HTTP; CloudFront viewer uses HTTPS.
- **Private OAC path:** private bucket; S3 REST origin; OAC; CloudFront viewer uses HTTPS.

Official AWS documentation:
- S3 static website setup: https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html
- Enable website hosting: https://docs.aws.amazon.com/AmazonS3/latest/userguide/EnableWebsiteHosting.html
- S3 website endpoints: https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html
- CloudFront viewer HTTPS: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-viewers-to-cloudfront.html
- CloudFront and S3 origin HTTPS behavior: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-cloudfront-to-s3-origin.html
- S3 public access guidance: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
