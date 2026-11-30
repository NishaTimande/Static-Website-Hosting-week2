# AWS S3 Static Website Hosting 

## 1. Project Overview
In this project, I have successfully hosted a Static Website on AWS S3 using S3 Static Website Hosting feature.
The website is publicly accessible through the S3 Website Endpoint URL and can handle multiple users without crashing because of AWS Cloud infrastructure.

**Website Type:** Static Portfolio / Business Website
**Hosting Service:** AWS S3 
**Region:** ap-southeast-2 

## 2. Project Output
Website is live and working successfully on S3 Endpoint URL.

**Live Website URL:** http://nisha-static-website-123.s3-website-ap-southeast-2.amazonaws.com


## 3. Implementation Steps Performed

### Step 1: Open AWS S3 Console and Create a New Bucket with a Globally Unique Name
- Opened AWS Console > S3 > Create Bucket
- Bucket Name: nisha-static-website-123
- Region: ap-southeast-2 
- Clicked Create Bucket

![Step 1 - Create Bucket](./screenshots/Screenshot (34).png)
![Step 1 - Create Bucket](Screenshot%20(34).png)

### Step 2: Uncheck Block All Public Access for the Bucket
- Went to Bucket > Permissions Tab
- Unchecked Block all public access
- Saved Changes to allow public access for website hosting

![Step 2 - Block Public Access](./screenshots/step2-block-public-access.png)

### Step 3: Enable Static Website Hosting in the Properties Tab
- Went to Bucket > Properties Tab
- Scrolled to Static Website Hosting > Clicked Edit
- Selected Enable

![Step 3 - Enable Hosting](./screenshots/step3-enable-hosting.png)

### Step 4: Set index.html as the Index Document and error.html as Error Document
- Index Document: index.html
- Error Document: error.html
- Saved Changes

![Step 4 - Index and Error Document](./screenshots/step4-index-error.png)

### Step 5: Upload All Website Files to the Bucket
Uploaded following files to the S3 Bucket:
- index.html
- error.html
- style.css
- script.js / Images

![Step 5 - Upload Files](./screenshots/step5-upload-files.png)

### Step 6: Add a Bucket Policy to Allow Public GetObject Access
Went to Permissions > Bucket Policy and added below policy:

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

![Step 6 - Bucket Policy](./screenshots/step6-bucket-policy.png)

### Step 7: Copy the S3 Website Endpoint URL
- Went to Properties > Static Website Hosting
- Copied the Bucket Website Endpoint URL

![Step 7 - Endpoint URL](./screenshots/step7-endpoint-url.png)

### Step 8: Visit the Endpoint in a Browser to Verify the Site Loads
- Pasted Endpoint URL in Browser
- Website loaded successfully - Verified

![Step 8 - Website Live](./screenshots/step8-website-live.png)

### Step 9: Optional - Create a CloudFront Distribution Pointing to the S3 Endpoint
- Created CloudFront Distribution with S3 Endpoint as Origin
- This makes website faster and handles multiple users easily

![Step 9 - CloudFront](./screenshots/step9-cloudfront.png)

### Step 10: Optional - Configure a Custom Domain Using Route 53
- Created Hosted Zone in Route 53
- Added A Record pointing to CloudFront Distribution

![Step 10 - Route 53](./screenshots/step10-route53.png)

### Step 11: Document All Steps with Screenshots
All steps are documented in this README with screenshots as proof of successful implementation.

## 4. Project Structure

    my-website/
    ├── index.html
    ├── error.html
    ├── style.css
    ├── screenshots/
    │   ├── step1-create-bucket.png
    │   ├── step2-block-public-access.png
    │   ├── step3-enable-hosting.png
    │   ├── step4-index-error.png
    │   ├── step5-upload-files.png
    │   ├── step6-bucket-policy.png
    │   ├── step7-endpoint-url.png
    │   ├── step8-website-live.png
    │   ├── step9-cloudfront.png
    │   └── step10-route53.png
    └── README.md

## 5. Conclusion
This project was successfully performed. The static website is hosted on AWS S3 and is publicly accessible.
S3 provides high availability, durability and scalability, so even if multiple users visit at the same time, the website will not crash.

## 6. Author
**Name:** Nisha Parsade
**Subject:** Cloud Computing Practical
