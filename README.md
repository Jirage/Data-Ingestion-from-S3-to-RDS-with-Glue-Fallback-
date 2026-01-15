# Data Ingestion from S3 to RDS with Glue Fallback  
### Dockerized Python Application

---

##  Project Overview

This project demonstrates a **cloud-based data ingestion pipeline** built using **AWS services and Docker**.  
The application reads data from an **Amazon S3 bucket**, processes it using **Python (pandas)**, and attempts to insert it into an **Amazon RDS (MySQL)** database.

If the RDS database is **unavailable or the insertion fails**, the application automatically **falls back to AWS Glue** by creating a Glue Data Catalog table and registering the dataset stored in S3.

The entire application is **containerized using Docker**, making it portable, scalable, and easy to deploy.

---

##  Objective

- Read CSV data from Amazon S3
- Insert data into Amazon RDS (MySQL)
- Automatically switch to AWS Glue if RDS is unavailable
- Package the application using Docker
- Use environment variables for secure configuration

---

---

##  Technologies Used

| Technology | Purpose |
|---------|--------|
| Python 3.11 | Application logic |
| Pandas | CSV data processing |
| Boto3 | AWS SDK for Python |
| SQLAlchemy | Database ORM |
| PyMySQL | MySQL connector |
| Docker | Containerization |
| Amazon S3 | Source data storage |
| Amazon RDS | MySQL database |
| AWS Glue | Fallback metadata catalog |
| Amazon EC2 | Docker execution environment |

---

##  Project Structure

RDS_glue_project/
│
├── app.py
├── Dockerfile
├── requirements.txt
├── README.md


---

##  Application Workflow

1. Python application starts inside Docker container
2. Reads CSV file from Amazon S3
3. Parses data using pandas
4. Attempts to insert records into Amazon RDS
5. If RDS connection fails:
   - Automatically triggers fallback logic
   - Creates a table in AWS Glue Data Catalog
   - Registers S3 dataset location
6. Logs success or fallback messages

---

##  Environment Variables

The application uses environment variables for configuration:

| Variable | Description |
|-------|------------|
| AWS_ACCESS_KEY_ID | AWS access key |
| AWS_SECRET_ACCESS_KEY | AWS secret key |
| AWS_DEFAULT_REGION | AWS region |
| S3_BUCKET | S3 bucket name |
| S3_KEY | CSV file path in S3 |
| RDS_ENDPOINT | RDS endpoint |
| RDS_USER | RDS username |
| RDS_PASSWORD | RDS password |
| RDS_DB | RDS database name |
| RDS_TABLE | RDS table name |
| GLUE_DB | Glue database name |
| GLUE_TABLE | Glue table name |
| GLUE_S3_LOCATION | S3 dataset location |

---

### ```data.csv```
| ID | Name      | Age | City      |
|----|-----------|-----|-----------|
| 1  | Abhishek  | 24  | Pune      |
| 2  | Rahul     | 22  | Mumbai   |
| 3  | Om        | 21  | Bengluru |
| 4  | Anita     | 21  | Kolkata  |

---

### Uplaod file to S3
* Create S3 bucket
* Upload data.csv file to S3 Bucket
![](./images/Screenshot%20(230).png)

### Create RDS
name: ```data-ingestion-db```
![](./images/Screenshot%20(228).png)

### 🐳 Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

CMD ["python", "app.py"]
```
---
### requirement.txt
```
boto3
pandas
sqlalchemy
pymysql
```
---
### Build Docker Image

Run the following command inside the project directory:
```
docker build -t s3-to-rds-glue .
```
---
### Run Docker Container
```bash
docker run \
-e AWS_ACCESS_KEY_ID=YOUR_KEY \
-e AWS_SECRET_ACCESS_KEY=YOUR_SECRET \
-e AWS_DEFAULT_REGION=us-east-1 \
-e S3_BUCKET=my-data-ingestion-bucket \
-e S3_KEY=data.csv \
-e RDS_ENDPOINT=your-db.rds.amazonaws.com \
-e RDS_USER=admin \
-e RDS_PASSWORD=password \
-e RDS_DB=ingestiondb \
-e RDS_TABLE=users \
-e GLUE_DB=fallback_glue_db \
-e GLUE_TABLE=users_fallback \
-e GLUE_S3_LOCATION=s3://my-data-ingestion-bucket/ s3-to-rds-glue
```
---
### Sample Output
Successful RDS Insert
```
Data successfully inserted into RDS
```
![](./images/Screenshot%20(225).png)

---
RDS Failure with Glue Fallback
```
RDS failed, switching to Glue
Fallback to Glue successful
```
![](./images/Screenshot%20(227).png)

### Verification
Verify Data in RDS
```sql
SELECT * FROM users;
```
![](./images/Screenshot%20(226).png)
Verify Glue Table

AWS Console → AWS Glue → Databases → Tables
![](./images/Screenshot%20(229).png)
![](./images/Screenshot%20(231).png)

---