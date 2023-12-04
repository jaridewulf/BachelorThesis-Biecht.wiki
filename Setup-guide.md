# Project Setup Guide

This guide will help you set up and run the project on your local machine. Follow the steps below to get started.

## Prerequisites

Make sure you have the following software installed on your machine:

- [Terraform](https://www.terraform.io/)
- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [Docker](https://www.docker.com/)

## AWS Account Setup

1. Create an [AWS account](https://aws.amazon.com/) if you don't have one.
2. Obtain your AWS access keys: `aws_access_key= "AWS_ACCESS_KEY"` and `aws_secret_access_key = "AWS_SECRET_ACCESS_KEY"`.

## Project Initialization

1. Clone this repository to your local machine:

    ```bash
    git clone https://github.com/jaridewulf/BachelorThesis-Biecht
    cd BachelorThesis-Biecht
    ```

2. Run Terraform to set up S3 buckets:
    Make sure the correct variables are set in `*.tfvars`.

    ```bash
    aws_access_key = "YOUR_AWS_ACCESS_KEY"
    aws_secret_access_key = "YOUR_AWS_SECRET_ACCESS_KEY"
    ```
    ```bash
    cd terraform
    terraform init
    terraform apply
    ```
## Running Docker

To run Docker, navigate to the project root folder and execute the following command:

```bash
docker compose up
```

## Running backend locally
1. Navigate to the backend folder:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Run the backend in development mode:
```bash
npm run dev
```
4. PgAdmin

Go to [http://localhost:5433/](http://localhost:5433/) and log in using the details seen in [docker-compose.yml](https://github.com/jaridewulf/BachelorThesis-Biecht/blob/main/docker-compose.yml).


5. For initial data
```bash
npx prisma db seed
```

[more info](https://github.com/jaridewulf/BachelorThesis-Biecht/blob/main/backend/readme.md)

## Running Projection Locally
1. Navigate to the frontend/opinions-projector folder:
```bash 
cd frontend/opinions-projector
```

2. Install dependencies:
```bash
npm install
```

3. Start the projection
```bash
npm start
```

## Accessing Data Locally
* To view all data, go to [http://localhost:5173/display](http://localhost:5173/display).
* To view data from a specific department, go to [http://localhost:5173/display/{departmentId}](http://localhost:5173/display/1).

That's it! You have successfully set up and run the project locally.


