# 🚀 AWS Cloud Cost Optimization – Stale EBS Snapshots  

## 📌 Overview  
This project automates the cleanup of **stale EBS snapshots** using an **AWS Lambda function** to reduce storage costs.  
Snapshots not linked to any active EC2 instance are identified and deleted, ensuring efficient cost management.  

---

## ⚙️ Workflow  
1. Lambda is triggered (manually or via **CloudWatch/EventBridge**).  
2. Fetches all account-owned EBS snapshots.  
3. Retrieves active EC2 instances (running & stopped).  
4. Compares snapshots with active volumes.  
5. Deletes unused (stale) snapshots automatically.  

---

## 🏗️ Architecture  
- **AWS Lambda** → Runs the cleanup logic  
- **Amazon EC2** → Source of snapshots/volumes  
- **CloudWatch/EventBridge** → (Optional) Schedule automation  

---

## ✅ Benefits  
- Save AWS costs 💰 by removing unused snapshots  
- Fully automated & serverless  
- Simple example of **Cloud Cost Optimization in DevOps**  

---

## 🚀 Deployment  
1. Create Lambda (Python 3.x).  
2. Attach IAM Role with:  
   - `ec2:DescribeInstances`  
   - `ec2:DescribeSnapshots`  
   - `ec2:DeleteSnapshot`  
3. Deploy script & (optional) schedule with CloudWatch.  

---

## 👨‍💻 Author  
**Meet Dangar** – Aspiring DevOps Engineer | AWS Enthusiast  
