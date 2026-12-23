# 🚀 AWS Web Application Hosting with EC2, Application Load Balancer & CloudFront

<p align="center">
  <b>End-to-end AWS deployment project</b><br/>
  Hosting a website on Amazon EC2, distributing traffic through an Application Load Balancer, and accelerating delivery with Amazon CloudFront.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Compute-EC2-orange?logo=amazonec2&logoColor=white" alt="EC2" />
  <img src="https://img.shields.io/badge/Load%20Balancing-ALB-blue" alt="ALB" />
  <img src="https://img.shields.io/badge/CDN-CloudFront-8A2BE2?logo=amazoncloudfront&logoColor=white" alt="CloudFront" />
  <img src="https://img.shields.io/badge/Access-PuTTY-green" alt="PuTTY" />
  <img src="https://img.shields.io/badge/Source-GitHub-black?logo=github&logoColor=white" alt="GitHub" />
</p>

## 📌 Project overview

In this hands-on project, I deployed a website on an **Amazon EC2 instance**, connected to the Linux server remotely using **PuTTY**, and published the application source/artifacts to GitHub. I then configured an **Application Load Balancer (ALB)** in front of the EC2-hosted website and used **Amazon CloudFront** as the CDN layer.

I also practised CloudFront cache management through **invalidation requests** and restricted content delivery using a **geo restriction denylist for India** (viewers located in India are blocked).

## 🏗️ Architecture

### AWS deployment architecture diagram

<img width="2352" height="2400" alt="architecture" src="https://github.com/user-attachments/assets/c747de58-b032-4456-b6d9-59d16aa85601" />


### Request flow

1. A visitor requests the website through the CloudFront distribution.
2. CloudFront applies its viewer-access configuration, including the India geo restriction, and checks its edge cache.
3. If the requested content is not available in cache, CloudFront forwards the request to the configured origin (the Application Load Balancer).
4. The ALB listener receives the request and forwards it to a healthy registered target in its target group.
5. The EC2 instance hosts and serves the website.
6. When website content changes, a CloudFront invalidation can be submitted so that cached objects are refreshed from the origin.

> **Architecture note:** This diagram represents the flow described for this project. It does not assume Route 53, an Auto Scaling group, multiple EC2 instances, an HTTPS certificate, or a database unless those are separately configured.

## 🧰 AWS services and tools used

| Service / tool | How it was used |
|---|---|
| **Amazon EC2** | Provisioned a virtual server and hosted the website. |
| **PuTTY** | Connected remotely to the EC2 Linux instance to perform server-side deployment and configuration. |
| **Application Load Balancer** | Provided an HTTP/HTTPS entry point and forwarded requests through a target group to the EC2-hosted application. |
| **Amazon CloudFront** | Configured a CDN distribution in front of the load balancer to cache and deliver website content closer to viewers. |
| **CloudFront invalidations** | Requested removal of selected cached objects so updated content could be fetched from the origin. |
| **CloudFront geo restriction** | Configured a blocklist for India, denying viewers located in India. |
| **GitHub / GitHub Packages** | Used GitHub to store/publish the project source or deployment artifacts. |

## ⚙️ Implementation workflow

### 1. Launch and prepare the EC2 instance

- Launched an EC2 instance with the required operating system and instance configuration.
- Configured the instance security group to allow the required web traffic and administrative SSH access from the appropriate source IP.
- Connected to the instance remotely using PuTTY and the EC2 key pair.
- Prepared the server environment and deployed the website files.

### 2. Publish the project to GitHub

- Uploaded/published the project source or deployment artifact to GitHub / GitHub Packages.
- Kept the application source under version control for project tracking and future updates.

### 3. Configure the Application Load Balancer

- Created an Application Load Balancer.
- Configured a listener and a target group for the EC2 web server.
- Registered the EC2 instance as a target and checked its health status.
- Used the ALB endpoint as the application origin for the CDN layer.

### 4. Configure CloudFront CDN

- Created a CloudFront distribution.
- Configured the Application Load Balancer as the origin.
- Set the relevant cache behavior and origin communication settings.
- Tested website access through the CloudFront distribution domain name.

### 5. Create a CloudFront invalidation

- Submitted an invalidation request for updated website content.
- Used invalidation to make CloudFront fetch changed objects from the origin instead of continuing to serve stale cached copies.

Example invalidation path (illustrative):

```text
/index.html
/assets/*
```

### 6. Configure geo restriction to block India

- Configured CloudFront geographic restriction as a **denylist** with **India** selected.
- Viewers whose location is identified as India are blocked from accessing content through the distribution.
- Viewers from countries not included in the denylist remain eligible for access, subject to the other distribution and origin controls.
- Tested the distribution after applying the geographic restriction.

## 🖼️ Project screenshots

The screenshots below are embedded in the same order they were supplied. They document the project configuration and deployment walkthrough.

<details open>
<summary><b>Screenshot gallery (10 images)</b></summary>

### Access web site using CloudFront DNS
![Project screenshot 01](https://github.com/user-attachments/assets/da5e012c-ac88-4c34-be04-f27bd13f6eac)

### Access web site using Loadbalancer DNS
![Project screenshot 02](https://github.com/user-attachments/assets/2f1da840-d1c7-4840-bb64-86bb19e3685a)

### Access web site using EC2 Public IP
![Project screenshot 03](https://github.com/user-attachments/assets/362a5087-6fe8-4812-9208-067db332fb1c)

### CloudFront Configration
![Project screenshot 05](https://github.com/user-attachments/assets/7937b583-c610-4eb5-b399-524579800f55)

### Load Balancer Configration
![Project screenshot 06](https://github.com/user-attachments/assets/a73ea825-4edd-41b5-8d5e-34c2ad4e1877)

### Ec2 Configration
![Project screenshot 07](https://github.com/user-attachments/assets/0008e3b6-1edd-43b1-b066-e54a76c03085)

### CloudFront GeoGraphic Restriction
![Project screenshot 08](https://github.com/user-attachments/assets/513e1da2-db01-4efa-8f6d-b92811b500c8)

![Project screenshot 09](https://github.com/user-attachments/assets/9e91b50e-39b3-4e11-9a7d-717855791717)

### Requests InValidation
![Project screenshot 10](https://github.com/user-attachments/assets/a86d0e3f-bbe3-40d0-9a62-77df0f93f1c4)

</details>

## 🔐 Security and operational considerations

- Restrict SSH access to a trusted IP address rather than opening it to the entire internet.
- Allow inbound web traffic only on the ports required by the application.
- Ensure the ALB security group can reach the EC2 instance on the application port; avoid exposing the instance web port broadly when the ALB is the intended entry point.
- Use HTTPS with an appropriate TLS certificate for production deployments.
- Keep credentials, private keys, and access tokens out of GitHub repositories and package artifacts.
- Remember that CloudFront geo restriction is a geographic access control, not a substitute for authentication or application-level authorization.

## 🎯 What I learned

- Launching and preparing an EC2 instance for website hosting.
- Remote Linux server access and deployment using PuTTY.
- Publishing source code or deployment artifacts through GitHub.
- Configuring an Application Load Balancer, listener, and target group.
- Integrating CloudFront with an ALB origin.
- Managing CDN cache using invalidation requests.
- Applying CloudFront geographic restrictions to block viewers located in India.
- Understanding the request path from a CDN edge location through a load balancer to an EC2 origin.

## 📂 Suggested repository structure

```text
aws-ec2-alb-cloudfront-project/
├── README.md
├── website/                 # Website source files (if stored in this repository)
└── screenshots/             # Optional: keep local copies of project screenshots here
```

## 👨‍💻 Author

**Onkar Borse**  
AWS | DevOps | Cloud Infrastructure

---
<p align="center"><i>Built as a hands-on AWS cloud deployment project.</i></p>
