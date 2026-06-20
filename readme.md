# Weight Lifting Tracker – Full‑Stack Serverless App

This project is a full‑stack rewrite of my original weight‑lifting rep tracker (React + C# API + Cosmos DB).  
The new version uses a modern, fully serverless AWS architecture and is organised as a single repository containing:

- **Angular frontend** (static site)
- **Nest.js backend** deployed as an AWS Lambda function
- **DynamoDB** as the database
- **Migration scripts** (Cosmos DB → DynamoDB)
- **Optional infrastructure templates**

The goal is to keep the entire system extremely cheap to run (near £0/month), simple to deploy, and easy to maintain.

---

## 📁 Repository Structure

```
/rep-recorder-aws
│
├── frontend/              # Angular application
│   ├── src/
│   ├── angular.json
│   └── package.json
│
├── backend/               # Nest.js API (Lambda-ready)
│   ├── src/
│   ├── package.json
│   ├── tsconfig.json
│   └── lambda.ts          # Lambda handler entrypoint
│
├── infrastructure/        # Optional IaC (CDK/SAM/CloudFormation)
│   ├── dynamodb-table.yml
│   ├── lambda-deploy.yml
│   └── cloudfront-s3.yml
│
├── Data/            	   # Cosmos DB data
│   ├── DynamoDbSetupNotes.txt
│   └── RepRecorderCosmosDdFullDataOutput.json
│
├── .gitignore
└── readme.md
```

---

## 🚀 Deployment Overview

### **Frontend (Angular)**

You can deploy the Angular app in two ways:

#### **Option A — GitHub Pages (free)**
- Build Angular  
- Deploy using `angular-cli-ghpages`  
- No AWS cost  

#### **Option B — AWS S3 + CloudFront**
- Upload build output to S3  
- Invalidate CloudFront cache  
- Supports custom domains + HTTPS  

---

### **Backend (Nest.js on AWS Lambda)**

The backend is packaged as a Lambda function behind API Gateway (HTTP API).

Deployment steps:
1. Build Nest.js  
2. Bundle into a Lambda zip  
3. Deploy using AWS CLI, SAM, or CDK  
4. API Gateway exposes the endpoints  
5. Swagger is available for testing  

---

### **Database (DynamoDB)**

A single DynamoDB table stores all exercise/rep records.

Data migration from Cosmos DB is handled via:

```
scripts/cosmos-to-dynamo.js
```

---

## 🧪 Local Development

### Frontend

```
cd frontend
npm install
ng serve
```

### Backend

```
cd backend
npm install
npm run start:dev
```

---

## 🔄 Data Migration (Cosmos → DynamoDB)

1. Export Cosmos DB documents as JSON  
2. Run the migration script:

```
node scripts/cosmos-to-dynamo.js
```

3. Data is written into DynamoDB using the AWS SDK  

---

## 📦 Build Commands

### Angular

```
cd frontend
ng build --configuration production
```

### Nest.js (Lambda bundle)

```
cd backend
npm run build
npm run package
```

---

## 📜 License

This project is for personal and educational use.
