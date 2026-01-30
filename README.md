# Tic-Tac-Toe Game - AWS Deployment Guide

## Overview
This is a simple, single-file Tic-Tac-Toe game that can be deployed to AWS S3 as a static website.

## Deployment Options

### Option 1: AWS S3 Static Website Hosting (Recommended - Simplest)

1. **Create an S3 Bucket**
   - Go to AWS S3 Console
   - Click "Create bucket"
   - Choose a unique bucket name (e.g., `my-tictactoe-game`)
   - Select your preferred region
   - Uncheck "Block all public access" (we need this for website hosting)
   - Click "Create bucket"

2. **Upload the Game File**
   - Open your bucket
   - Click "Upload"
   - Upload the `index.html` file
   - Click "Upload"

3. **Enable Static Website Hosting**
   - Go to bucket Properties tab
   - Scroll to "Static website hosting"
   - Click "Edit"
   - Select "Enable"
   - Index document: `index.html`
   - Click "Save changes"
   - Note the bucket website endpoint URL

4. **Set Bucket Policy for Public Access**
   - Go to Permissions tab
   - Scroll to "Bucket policy"
   - Click "Edit"
   - Paste this policy (replace YOUR-BUCKET-NAME):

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

5. **Access Your Game**
   - Your game will be available at: `http://YOUR-BUCKET-NAME.s3-website-REGION.amazonaws.com`

### Option 2: AWS Amplify

1. **Initialize Git Repository**
   ```bash
   git init
   git add index.html
   git commit -m "Initial commit"
   ```

2. **Push to GitHub/GitLab/Bitbucket**

3. **Deploy with Amplify**
   - Go to AWS Amplify Console
   - Click "New app" → "Host web app"
   - Connect your repository
   - Amplify will auto-detect settings
   - Click "Save and deploy"

### Option 3: CloudFront + S3 (For HTTPS and Better Performance)

1. Follow S3 setup steps above
2. Create CloudFront distribution:
   - Go to CloudFront Console
   - Click "Create distribution"
   - Origin domain: Select your S3 bucket website endpoint
   - Default root object: `index.html`
   - Click "Create distribution"
3. Access via CloudFront URL (supports HTTPS)

## Cost Estimate
- **S3 Static Hosting**: Virtually free for low traffic (<$1/month)
- **Amplify**: Free tier includes 1000 build minutes/month
- **CloudFront**: Free tier includes 1TB data transfer for 12 months

## Features
- ✅ Two-player game (X and O)
- ✅ Win detection
- ✅ Draw detection
- ✅ Reset/New game button
- ✅ Responsive design
- ✅ No dependencies or external libraries
- ✅ Works on all modern browsers
- ✅ Mobile-friendly

## Technical Details
- Single HTML file with embedded CSS and JavaScript
- No build process required
- No server-side code needed
- 100% client-side rendering
