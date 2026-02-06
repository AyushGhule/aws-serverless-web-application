\# AWS Serverless Web Application



A fully serverless web application deployed on AWS to demonstrate scalable and cost-efficient application hosting using managed cloud services.



The application allows users to add and retrieve student records through a web interface powered by serverless backend services.



---



\## 🚀 Architecture Overview



This project uses AWS serverless services:



\- \*\*Amazon S3\*\* – Hosts the static frontend website

\- \*\*AWS Lambda\*\* – Executes backend logic

\- \*\*Amazon API Gateway\*\* – Exposes RESTful APIs

\- \*\*Amazon DynamoDB\*\* – Stores student records

\- \*\*IAM Roles \& Policies\*\* – Secure service interactions



The frontend communicates with Lambda functions via API Gateway, and Lambda functions store and retrieve data from DynamoDB.



---



\## 📂 Repository Structure



aws-serverless-web-application/

│

├── frontend/

│ ├── index.html

│ ├── add\_student.html

│ ├── fetch\_all\_student.html

│ └── script.js

│

├── lambda-functions/

│ ├── insertStudentData.py

│ └── getstudents.py

│

├── configurations/

│ ├── bucket-policy.txt

│ └── s3-cors-policy.txt

│

├── screenshots/

│

└── README.md

---



\## ⚙️ Features



\- Fully serverless architecture

\- Static frontend hosting on Amazon S3

\- REST APIs using Amazon API Gateway

\- Backend processing using AWS Lambda

\- Data storage using Amazon DynamoDB

\- Scalable and cost-efficient deployment

\- Student record insertion and retrieval



---



\## 🛠️ Deployment Steps (Summary)



1\. Create DynamoDB table for storing student data.

2\. Create Lambda functions for inserting and retrieving data.

3\. Configure API Gateway endpoints.

4\. Create an S3 bucket and enable static website hosting.

5\. Upload frontend files.

6\. Configure bucket policy and CORS settings.

7\. Connect frontend with API Gateway endpoints.

