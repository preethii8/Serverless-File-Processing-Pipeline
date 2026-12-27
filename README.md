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
## Project Screenshots

### Screenshot 1
![Screenshot 1](Screenshot%202026-12-27%20181108.png)

### Screenshot 2
![Screenshot 2](Screenshot%202026-12-27%20184914.png)

### Screenshot 3
![Screenshot 3](Screenshot%202026-12-27%20185013.png)

### Screenshot 4
![Screenshot 4](Screenshot%202026-12-27%20185043.png)

### Screenshot 5
![Screenshot 5](Screenshot%202026-12-27%20190756.png)

### Screenshot 6
![Screenshot 6](Screenshot%202026-12-27%20201506.png)

### Screenshot 7
![Screenshot 7](Screenshot%202026-12-27%20203306.png)

### Screenshot 8
![Screenshot 8](Screenshot%202026-12-27%20203603.png)

## AWS Architecture Diagram

The following diagram illustrates the complete serverless file processing workflow using AWS services.

![AWS Architecture](Serverless%20File%20Processing%20Pipeline.png)


## Project Status
Successfully tested the end-to-end workflow for CSV and TXT file uploads, automatic GZIP compression, S3 storage, and DynamoDB metadata tracking.
