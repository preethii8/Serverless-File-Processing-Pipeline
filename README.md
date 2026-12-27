# Serverless-File-Processing-Pipeline

## Project Overview
A serverless application that allows users to upload CSV and TXT files through a web interface. AWS automatically processes and compresses uploaded files and stores their metadata.

## AWS Services Used
- **Amazon S3** – Stores original and compressed files.
- **AWS Lambda** – Processes and compresses files using Python.
- **Amazon API Gateway** – Provides REST API endpoints.
- **Amazon DynamoDB** – Stores file metadata.

## Technologies
- Python
- HTML
- CSS
- JavaScript
- AWS

## Project Workflow
1. User uploads a CSV or TXT file through the website.
2. API Gateway requests a secure presigned upload URL.
3. The file is uploaded to the original S3 bucket.
4. S3 triggers the Lambda processing function.
5. Lambda compresses the file using GZIP.
6. The compressed file is stored in the processed S3 bucket.
7. File details are saved in DynamoDB.
8. The website retrieves and displays file information.


## Project Status
Successfully tested the end-to-end upload, compression, and metadata storage workflow.
