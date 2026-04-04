# ☁️ Cloud Engineering Capstone: Static Web Application Deployment

This repository contains the documentation and assets for my final capstone project completed as part of the **ST@40 Digital Skills Training Initiative**, facilitated by **Schull Technologies** in partnership with **Seyi Tinubu**.

---

## 🎓 Program Overview

- **Participant:** Rev. Kefas Etiku Francis  
- **Track:** Cloud Engineering  
- **Duration:** November 2025 – February 2026  
- **Certification ID:** ST-1096  

---

## 🚀 Capstone Project: Static Web Hosting on AWS

The objective of this project was to deploy a **highly available, secure, and globally accessible static website** using **Amazon S3** for storage and **Amazon CloudFront** as a Content Delivery Network (CDN).

---

## 🛠️ Technical Implementation Steps

### 1️⃣ S3 Bucket Configuration
- Created a uniquely named Amazon S3 bucket.
- Configured **Static Website Hosting** in the bucket properties.
- Enabled public access for static website object retrieval.

### 2️⃣ Security & Permissions
- Implemented a **Bucket Policy** to allow `s3:GetObject` access.
- Ensured secure public read permissions for hosted website assets.

### 3️⃣ Content Deployment
- Uploaded static website files (**HTML, CSS, JavaScript**) to the root of the S3 bucket.
- Verified successful deployment using the **S3 Website Endpoint**.

### 4️⃣ Global Content Delivery with CloudFront
- Created a **CloudFront Distribution** with the S3 bucket as the origin.
- Integrated CDN caching to improve performance and reduce latency globally.
- Added an extra layer of reliability and security through CloudFront.
- Validated the final deployment using the **CloudFront Distribution Domain Name**.

---

## 📸 Project Evidence

The screenshots below document the successful completion of the deployment phases:

| Task | Description | Link |
|---|---|---|
| **S3 Deployment** | Website live via S3 Website Endpoint 
| **CDN Verification** | Website live via CloudFront Domain 
| **Asset Management** | Successful file upload to S3 

---

## 🧹 Cleanup & Cost Optimization

To align with AWS cost optimization best practices, all resources used during this project—including the **S3 bucket** and **CloudFront distribution**—were properly deleted after successful verification.

---

## 📜 Certificate of Completion

This capstone project was completed successfully under the **ST@40 Digital Skills Training Initiative**, with certification issued by **Venny Oseni, CEO of Schull Technologies**.
